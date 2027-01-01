Hot partition → disproportionate traffic or data concentrated on a single partition/shard → bottleneck + cascading failures.

# Why Hotspots Happen
- **Skewed keys** → few keys dominate access (`userId=1`, `country=US`)
- **Time-based keys** → all writes hit “latest” partition (timestamps, dates)
- **Popularity bias** → viral users/items, trending topics
- **Poor hash choice** → non-uniform distribution
- **Static sharding** → no adaptive rebalancing

# Impact (Why it matters)
- Uneven CPU / memory / IO usage
- Increased latency (p99 explodes first)
- Throughput capped by hottest partition
- Failures propagate (leader overload, replica lag)

# System-wise Manifestation
## Kafka
- Hot partition → single broker overloaded
- Consumer lag increases only for one partition
- Ordering constraint blocks parallelism
## Cassandra / Dynamo-style DBs
- Hot partition key → single node dominates
- Read/write latency spikes
- Tombstone amplification
## Sharded SQL
- One shard becomes primary bottleneck
- Connection pool exhaustion
- Cross-shard fan-out worsens latency
## Caches (Redis / Memcached)
- Hot key → single-threaded bottleneck
- Cache stampede risk
- Eviction thrash

# Detection Signals (How to identify)
- Uneven QPS[^1] per partition/shard
- p99 latency skew across nodes
- Consumer lag concentrated on few partitions
- CPU pegged on one node, others idle
- Cache hit ratio drops for hot keys

# Core Mitigation Strategies (How)
## Key Design
- **Add entropy** → `key + random suffix`
- **Bucketing** → split hot key into N logical keys
- **Hash prefixing** → pre-hash before partitioning
📌 Links → [[Sharding Strategies]]

## Time-based Data
- **Time-window bucketing** → hour/day + hash
- **Out-of-order writes buffer** → smooth spikes
- **Write fan-out** → spread recent writes

## Read-heavy Hotspots
- **Cache hot keys aggressively**
- **Replicate hot data** → read replicas
- **Client-side caching**
📌 Links → Caching hot keys

## Write-heavy Hotspots
- **Batching & async writes**
- **Backpressure**
- **Rate limiting at key level**
📌 Links → [[Rate limiting]]

## Kafka-specific
- Increase partition count (only partial fix)
- Custom partitioner with entropy
- Key salting + downstream aggregation
- Avoid time-only keys

## Cassandra / Dynamo
- Composite partition keys
- Token-aware writes
- Avoid unbounded partitions
- Read repair tuning

# Trade-offs to Call Out (Interview-ready)
- More entropy → harder aggregation
- Bucketing → more reads to merge
- Replication → higher storage + write cost
- Rate limiting → intentional data loss or delay

---

# Golden Rule (One-liner takeaway)

> **Perfect partitioning doesn’t exist — detect early, design for skew, and mitigate dynamically.**

[^1]: Query Per Second is the number of requests (queries/operations) a system, service, or partition handles per second.
