---
tags:
  - linker-exclude
---
# 1. What data structures does Redis provide and when should you use each?

Redis is a data-structure server; choosing the right structure defines performance and simplicity.

String:

- Simple key-value, counters, flags

Hash:

- Object-like storage (user profiles)

List:

- Ordered collection, queues (FIFO/LIFO)

Set:

- Unique elements, membership checks

ZSet (Sorted Set):

- Sorted by score, ranking/leaderboards

Stream:

- Append-only log for event streaming

SET key value  
HSET user:1 name "A"  
ZADD leaderboard 100 user1

Senior insight:  
Pick structure based on access pattern—don’t force everything into String.

# 2. How does Sorted Set (ZSet) work internally?

Backed by:

- Hash table (fast lookup)
- Skip list (sorted order)

Operations:

- Insert → O(log n)
- Range queries efficient

Senior insight:  
ZSet is ideal for ranking + time-based ordering.

# 3. When should you use Redis Streams?

Use for:

- Event sourcing
- Message queues
- Real-time pipelines

XADD mystream * key value

Senior insight:  
Streams support consumer groups → reliable processing.

# 4. What are Redis eviction policies?

Define what happens when memory limit is reached.

Common:

- LRU (Least Recently Used)
- LFU (Least Frequently Used)
- volatile-ttl
- noeviction

Senior insight:  
Eviction strategy must align with data importance.

# 5. How does LRU eviction work?

Removes least recently accessed keys.

Approximate LRU:

- Uses sampling, not exact tracking

Senior insight:  
Good default for general caching workloads.

# 6. How does LFU differ from LRU?

LFU:

- Removes least frequently used keys

Better when:

- Frequently accessed keys must stay longer

Senior insight:  
LFU adapts better for long-term popularity patterns.

# 7. What is volatile-ttl eviction?

Evicts keys with shortest TTL first.

Only applies to keys with expiry.

Senior insight:  
Useful when TTL defines data importance.

# 8. What does noeviction policy do?

- Rejects writes when memory is full

Senior insight:  
Dangerous for caching—can break application if not handled.

# 9. What is Redis persistence and why is it needed?

Allows data durability across restarts.

Two methods:

- RDB (snapshot)
- AOF (append log)

Senior insight:  
Redis is in-memory, persistence makes it reliable.

# 10. What is RDB persistence?

Snapshot of dataset at intervals.

SAVE

Pros:

- Fast recovery
- Compact files

Cons:

- Possible data loss between snapshots

Senior insight:  
Good for backups, not for strict durability.

# 11. What is AOF persistence?

Logs every write operation.

appendonly yes

Pros:

- Better durability

Cons:

- Larger files
- Slower writes

Senior insight:  
AOF ensures minimal data loss but adds overhead.

# 12. When should you use RDB vs AOF?

RDB:

- Backup-focused
- Less critical data

AOF:

- High durability needed

Often:

- Use both together

Senior insight:  
Hybrid approach balances performance and safety.

# 13. What is cache-aside pattern?

Application manages cache manually.

Flow:

1. Check cache
2. If miss → fetch DB
3. Populate cache

if (cache.get(k) == null) {  
    data = db.get(k);  
    cache.put(k, data);  
}

Senior insight:  
Most common pattern but requires careful invalidation.

# 14. What is write-through caching?

Writes go to cache and DB synchronously.

Pros:

- Cache always consistent

Cons:

- Higher write latency

Senior insight:  
Simplifies consistency but reduces performance.

# 15. What is write-behind (write-back)?

Writes go to cache first, DB updated asynchronously.

Pros:

- Fast writes

Cons:

- Risk of data loss

Senior insight:  
Use when eventual consistency is acceptable.

# 16. What is a distributed lock in Redis?

Ensures only one client accesses a resource at a time.

Basic implementation:

SET lock_key value NX PX 30000

Senior insight:  
Needs expiry to avoid deadlocks.

# 17. What is Redlock algorithm?

Distributed locking across multiple Redis nodes.

Steps:

1. Acquire lock on majority of nodes
2. Use timestamp for validity
3. Release safely

Senior insight:  
Improves fault tolerance but is debated for strict correctness.

# 18. What are pitfalls of Redis-based locks?

- Clock drift
- Network partitions
- Expiry timing issues

Senior insight:  
Distributed locks are hard—use only when necessary.

# 19. What is Redis Sentinel?

Provides:

- High availability
- Failover for master-slave setup

Features:

- Monitors nodes
- Promotes replica on failure

Senior insight:  
Sentinel handles failover but not sharding.

# 20. What is Redis Cluster?

Provides:

- Data sharding
- High availability

Uses:

- Hash slots (0–16383)

Senior insight:  
Cluster = scalability + HA; Sentinel = HA only.

# 21. What is difference between Redis Cluster and Sentinel?

Cluster:

- Sharding + HA

Sentinel:

- Only failover

Senior insight:  
Choose Cluster for scaling, Sentinel for simple HA setups.

# 22. What are common Redis anti-patterns?

- Storing large objects
- No TTL on cache keys
- Using KEYS in production
- Blocking operations

Senior insight:  
Redis is fast but can become bottleneck if misused.

# 23. What are best practices for Redis usage?

- Use appropriate data structures
- Set TTL for cache keys
- Monitor memory usage
- Choose correct eviction policy
- Use connection pooling

Senior insight:  
Redis performance depends more on usage patterns than hardware.