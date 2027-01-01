— a hot key is a single cache entry hit by disproportionate traffic; thundering herd is a surge of concurrent requests all missing cache at the same moment.
# Two distinct problems

|Problem|Trigger|Effect|
|---|---|---|
|**Hot Key**|One key gets majority of reads|Single cache node overwhelmed|
|**Thundering Herd**|Popular key expires / cache restarts|All requests stampede to DB simultaneously|
They often combine — a hot key expires → thundering herd hits DB.
# Hot Key — Deep Dive
## How it happens
```
1000 requests/sec to Redis cluster (10 nodes)
Normal distribution → 100 req/sec per node ✅

Key "homepage_banner" → 800 req/sec to node-3 alone ❌
```
- Redis is single-threaded per shard → one hot key saturates one node
- Everything else on that node slows down
## Solutions
### 1. Key Replication (Local Copy per Instance)
```java
// Each JVM holds its own copy — no Redis call for hot key
Cache<String, Product> localCache = Caffeine.newBuilder()
    .expireAfterWrite(30, TimeUnit.SECONDS)
    .build();

Product getHomepageBanner() {
    return localCache.get("homepage_banner", 
        key -> redis.get(key));   // only misses go to Redis
}
```

```
Before: 1000 req → Redis node-3
After:  1000 req → L1 (local) → Redis gets ~0 req
```
### 2. Key Splitting (Sharding the hot key)
```java
// Instead of one key, spread across N replicas
int replica = ThreadLocalRandom.current().nextInt(10);
String key = "homepage_banner#" + replica;   // banner#0 … banner#9

Product p = redis.get(key);
```
- Write to all replicas on update
- Read from random replica → load spread across 10 Redis slots
### 3. Read Replicas (Redis)
```
Writes → Redis Primary
Reads  → Redis Replica-1, Replica-2, Replica-3  (round-robin)
```
# Thundering Herd — Deep Dive
## How it happens
```
Key "flash_sale_data" TTL = 5 min
At t=0 → key expires
1000 concurrent requests → all get MISS → all query DB → DB dies
```
## Solutions
### 1. Mutex / Distributed Lock (only one thread rebuilds)
```java
Product getWithLock(String key) {
    Product p = redis.get(key);
    if (p != null) return p;

    String lockKey = "lock:" + key;
    boolean locked = redis.setnx(lockKey, "1", 10, SECONDS);

    if (locked) {
        try {
            p = db.findById(key);       // only this thread hits DB
            redis.set(key, p, 5, MINUTES);
        } finally {
            redis.delete(lockKey);
        }
    } else {
        Thread.sleep(50);               // others wait and retry
        return getWithLock(key);        // retry — will likely hit cache now
    }
    return p;
}
```

- Risk: lock holder crashes → others starve until lock TTL expires
### 2. Probabilistic Early Expiry (PER) — best for read-heavy
Don't wait for expiry. Randomly refresh **before** TTL hits.
```java
Product get(String key) {
    CacheEntry entry = redis.getWithTTL(key);
    if (entry == null) return loadFromDB(key);

    double beta = 1.0;
    double rand = -Math.log(Math.random()) * beta;

    // refresh early if close to expiry
    if (rand >= entry.remainingTTL()) {
        asyncRefresh(key);   // background refresh, no blocking
    }
    return entry.value();
}
```
- No lock needed
- Each instance independently decides to refresh with increasing probability as TTL approaches zero
- Popularised by Redis documentation as "XFetch"
### 3. Staggered TTL (jitter)
```java
// Without jitter — all keys set at same time expire together
redis.set(key, value, 300, SECONDS);   // ❌ mass expiry at t+300

// With jitter — expiry spread across a window
int jitter = ThreadLocalRandom.current().nextInt(60);  // 0–60 sec
redis.set(key, value, 300 + jitter, SECONDS);          // ✅
```
- Cheap fix, prevents coordinated expiry spikes
- Always add jitter to TTL in [[Distributed Systems|distributed systems]]
### 4. Background Refresh (Async Pre-warming)
```java
// Scheduled job refreshes hot keys before expiry
@Scheduled(fixedRate = 240_000)  // every 4 min, TTL is 5 min
void refreshHotKeys() {
    hotKeyRegistry.getAll().forEach(key -> {
        Product p = db.findById(key);
        redis.set(key, p, 5, MINUTES);
    });
}
```
- Works when hot keys are known in advance (homepage, config, [[Feature flags|feature flags]])
# Combined Architecture for both problems
```
[Clients: 10k req/sec]
        ↓
[L1: Caffeine per JVM]      ← kills hot key load
        ↓ (miss)
[Redis Cluster]
        ↓ (miss + lock)     ← mutex prevents stampede
[DB]
        ↑
[Background refresh job]    ← pre-warms before expiry
```
# Decision Map
```
Hot key saturating one Redis node?
  → L1 local cache first
  → If cross-instance needed → key splitting

Cache miss storm on expiry?
  → Add TTL jitter (always)
  → Known hot keys → background refresh
  → Unknown / dynamic keys → PER or mutex lock
```
# Quick Reference

| Technique                  | Solves          | Cost                     |
| -------------------------- | --------------- | ------------------------ |
| L1 local cache             | Hot key         | Stale risk per instance  |
| Key splitting              | Hot key         | Write fan-out complexity |
| TTL jitter                 | Thundering herd | Near zero                |
| Mutex lock                 | Thundering herd | Latency on contention    |
| Probabilistic early expiry | Thundering herd | Slightly complex         |
| Background refresh         | Both            | Needs hot key registry   |
> **Interview takeaway:** Always add TTL jitter as a baseline; for hot keys use L1 local cache; for thundering herd on dynamic keys use probabilistic early expiry or mutex — never let all instances hit DB simultaneously.
