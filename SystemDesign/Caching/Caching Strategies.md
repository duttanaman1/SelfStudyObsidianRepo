— patterns that define _when_ and _how_ data enters, stays in, and leaves a cache.
# 1. Cache-Aside (Lazy Loading)
App owns all cache interaction. Cache is never written directly on write path.
```java
Product get(String id) {
    Product p = cache.get(id);
    if (p == null) {
        p = db.findById(id);
        cache.put(id, p);       // populate on miss
    }
    return p;
}

void update(Product p) {
    db.save(p);
    cache.evict(p.getId());     // evict on write
}
```

```
Read:  App → Cache (MISS) → DB → Cache (populate) → return
Write: App → DB → Cache (evict)
```

| ✅                              | ❌                                       |
| ------------------------------ | --------------------------------------- |
| Only caches what's needed      | Cold start → all misses                 |
| DB failure doesn't break cache | Stale window between write and eviction |
| Most widely used               | App code handles cache logic            |
# 2. Write-Through
Every write goes to cache **and** DB together, synchronously.
```java
void save(Product p) {
    db.save(p);           // write DB first
    cache.put(p.getId(), p);  // then cache
}
```

```
Write: App → DB + Cache (sync)
Read:  App → Cache (always HIT after first write)
```

|✅|❌|
|---|---|
|Cache always fresh|Writes are slower (two ops)|
|No stale reads|Caches data that may never be read|
# 3. Write-Behind (Write-Back)
Write to cache immediately, flush to DB **asynchronously**.
```
Write: App → Cache (immediate) → [async worker] → DB
Read:  App → Cache (HIT)
```

java

```java
void save(Product p) {
    cache.put(p.getId(), p);
    writeQueue.offer(p);        // async flush to DB
}
```

| ✅                                  | ❌                                       |
| ---------------------------------- | --------------------------------------- |
| Very low write latency             | Data loss if cache crashes before flush |
| DB gets batched writes (efficient) | Complex to implement correctly          |
| Good for write-heavy workloads     | Consistency risk                        |
|                                    |                                         |
# 4. Read-Through
Cache sits **in front of DB** and loads data itself on miss. App only talks to cache.
```
Read: App → Cache → (on MISS) Cache fetches from DB → returns to App
```
- App never calls DB directly
- Cache provider handles miss logic (e.g. Redis with a read-through plugin, or frameworks like **NCache**, **Ehcache with CacheLoader**)
```java
// Spring with CacheLoader concept
@Cacheable(value = "products", key = "#id")
public Product getProduct(String id) {
    return db.findById(id);  // Spring handles miss + populate
}
```

|✅|❌|
|---|---|
|App logic clean|First read always slow (miss)|
|Cache manages its own population|Cache must support read-through natively|
# 5. Refresh-Ahead (Predictive)
Cache **pre-fetches** entries before they expire, based on access patterns.
```
TTL = 10 min
Refresh threshold = 80% of TTL (8 min)

At 8 min → async refresh from DB, even if not requested yet
At 10 min → fresh data already in cache
```

|✅|❌|
|---|---|
|No latency spike on expiry|May refresh data that won't be accessed|
|Good for predictable hot data|Adds background complexity|
# Strategy Comparison

|Strategy|Read path|Write path|Consistency|Complexity|
|---|---|---|---|---|
|Cache-Aside|App → Cache → DB|App → DB → evict|Eventual|Low|
|Write-Through|App → Cache|App → DB + Cache|Strong|Low-Med|
|Write-Behind|App → Cache|Cache → DB (async)|Eventual|High|
|Read-Through|App → Cache (auto-loads)|App → DB|Eventual|Med|
|Refresh-Ahead|Pre-loaded|Any|Near-strong|High|
# Where the cache sits (topology)
```
[Client]
   ↓
[In-Process Cache]   ← L1: Caffeine, Guava (per JVM instance)
   ↓
[Distributed Cache]  ← L2: Redis, Memcached (shared across instances)
   ↓
[Database]
```
- L1 hit → nanoseconds
- L2 hit → sub-millisecond
- DB hit → milliseconds+
# Multi-level (L1 + L2) in Java
```java
Product get(String id) {
    // L1
    Product p = localCache.getIfPresent(id);
    if (p != null) return p;

    // L2
    p = redis.get(id);
    if (p != null) {
        localCache.put(id, p);
        return p;
    }

    // DB
    p = db.findById(id);
    redis.set(id, p, 5, MINUTES);
    localCache.put(id, p);
    return p;
}
```
# Choosing a strategy

```
Write-heavy + can tolerate some loss?     → Write-Behind
Read-heavy + writes infrequent?           → Cache-Aside or Read-Through
Need strong consistency?                  → Write-Through
Hot keys with predictable access?         → Refresh-Ahead
Multiple app instances sharing state?     → Distributed cache (Redis)
```

> **Interview takeaway:** Cache-Aside is the default — it's simple and safe; switch to Write-Through when consistency matters, Write-Behind when write throughput matters, and always layer L1 + L2 for high-scale reads.
