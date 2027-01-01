---
tags:
  - linker-exclude
---
— deciding when cached data is stale and must be removed or refreshed.
# Core Problem
Cache holds a copy of data. Source-of-truth changes → cache becomes stale → readers get wrong data. Invalidation is the mechanism to fix this.

## Strategies

| Strategy                      | How it works                                 | Trade-off                                 |
| ----------------------------- | -------------------------------------------- | ----------------------------------------- |
| **TTL (Time-To-Live)**        | Entry expires after fixed duration           | Simple, but stale window exists           |
| **Write-Through**             | Write to cache + DB together                 | Always fresh, higher write latency        |
| **Write-Behind (Write-Back)** | Write to cache first, async flush to DB      | Low write latency, risk of data loss      |
| **Cache-Aside (Lazy)**        | App loads cache on miss from DB              | Stale until next miss, most common        |
| **Event-Driven**              | DB change event triggers cache delete/update | Near real-time, needs infra (Kafka, CDC)  |
| **Explicit Invalidation**     | App explicitly deletes key on write          | Precise, but invalidation logic scattered |
### TTL — the baseline
```java
// Caffeine (in-process)
Cache<String, Product> cache = Caffeine.newBuilder()
    .expireAfterWrite(5, TimeUnit.MINUTES)
    .maximumSize(1000)
    .build();
```

- Too short → high miss rate, DB pressure
- Too long → stale data served
### Cache-Aside Pattern (most common in prod)
```java
Product getProduct(String id) {
    Product p = cache.getIfPresent(id);
    if (p == null) {
        p = db.findById(id);   // cache miss → hit DB
        cache.put(id, p);
    }
    return p;
}

void updateProduct(Product p) {
    db.save(p);
    cache.invalidate(p.getId());  // explicit delete on write
}
```
> On next read → fresh load from DB.

### Write-Through
```java
void updateProduct(Product p) {
    db.save(p);
    cache.put(p.getId(), p);  // update cache immediately
}
```

- No stale window, but doubles write cost.
### Event-Driven Invalidation (distributed systems)
```
[Service A] → writes to DB
     ↓
[Debezium CDC] → publishes change event to Kafka
     ↓
[Cache Consumer] → evicts/refreshes Redis key
```

- Use when multiple services share the same cache.
- Debezium captures DB binlog → Kafka topic → consumer invalidates Redis.
### Distributed Cache (Redis) — key patterns
```java
// Spring Cache + Redis
@CacheEvict(value = "products", key = "#product.id")
public void updateProduct(Product product) {
    repo.save(product);
}

@Cacheable(value = "products", key = "#id")
public Product getProduct(String id) {
    return repo.findById(id).orElseThrow();
}
```

### Common Failure Modes

|Problem|Cause|Fix|
|---|---|---|
|**Cache Stampede**|Many threads miss simultaneously, hammer DB|Probabilistic early expiry / locking|
|**Stale reads post-write**|Invalidation delayed or missed|Lower TTL or event-driven invalidation|
|**Over-invalidation**|Deleting too much on every write|Use fine-grained keys|
|**Under-invalidation**|Missed invalidation paths|Centralise invalidation logic|
### Architectural Diagram

```
Write Path:
  Client → App → DB (save)
                → Cache (evict/update)

Read Path:
  Client → App → Cache (HIT) → return
                → Cache (MISS) → DB → Cache (populate) → return
```

> **Interview takeaway:** Cache invalidation is hard because writes and cache updates are never atomic — design for eventual consistency, prefer explicit eviction on write + TTL as a safety net.
