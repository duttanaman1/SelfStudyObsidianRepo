**Cache shared across multiple nodes → reduces DB load + improves latency while staying consistent across services**

# **Why Distributed Cache (vs local cache)**

- Local cache → fast but **inconsistent across instances**
- Distributed cache → **single shared state** across cluster
# **Core Characteristics**

- **Remote access** (network hop)
- **Shared state across nodes**
- **Horizontally scalable**
- **Eventually consistent (mostly)**
# **Popular Systems**

- Redis → in-memory, ultra-fast, rich data structures
- Memcached → simple key-value, no persistence
- Hazelcast → embedded/distributed JVM cache
# **Architecture Patterns**
## **1. Side Cache (Cache-Aside) — Most Used**
`App → Cache → DB`
- App owns cache lifecycle
- Failure mode → stale reads

**Senior insight**
- Gives **fine-grained control** (invalidate selectively, partial caching)
- Works best with **idempotent reads + eventual consistency tolerance**
## **2. Inline Cache (Read/Write Through)**
`App → Cache → DB (hidden behind cache)`

- Simpler API, less control
- Often used in frameworks / managed systems
## **3. Multi-Level Cache (L1 + L2)**
Request
 → L1 (in-memory, per instance)
 → L2 (distributed, e.g. :contentReference[oaicite:0]{index=0})
 → DB

- L1 → microseconds latency
- L2 → shared consistency

**Trade-off**
- L1 introduces **staleness window**
- Need **invalidation sync (pub-sub)**
# **Data Partitioning (Advanced)**
## **Consistent Hashing (with virtual nodes)**
- Key → hash ring → node
- Virtual nodes → better load distribution

**Why it matters**

- Adding/removing nodes → minimal key movement (~1/N)

## **Hot Key Mitigation**
- **Key replication**

user:123 → user:123:1, user:123:2

- Client-side randomization
- Local cache (L1) for ultra-hot keys

# **Replication Strategy**
## **Master–Replica**
- Writes → primary
- Reads → replicas

**Problems**
- **Replication lag → stale reads**
- Read-after-write inconsistency
**Fix**
- Read from primary after write
- Session stickiness

## **Quorum-based (less common in cache, more in DBs)**
- R + W > N ensures consistency
# **Consistency Trade-offs**
## **Key Insight**
**Cache is not source of truth → consistency is best-effort**

|Pattern|Consistency|Latency|
|---|---|---|
|Write-through|strong|higher|
|Cache-aside|eventual|low|
|Write-behind|weak|lowest|

# **Cache Invalidation — Advanced**
## **Event-driven Invalidation (Best at scale)**
DB update → event (Kafka) → consumers invalidate cache

- Decouples services
- Works well in [[Microservices|microservices]]
## **Versioned Keys (Anti-stale strategy)**
user:123:v5

- Increment version on update
- Old cache naturally becomes unused
## **Soft TTL + Hard TTL**

- **Soft TTL** → refresh in background
- **Hard TTL** → force expiry
# **Stampede Protection (Critical)**

## **Single Flight (Request Coalescing)**
Multiple requests → 1 DB call → others wait

## **Probabilistic Early Expiration**
expire earlier randomly → avoids thundering herd

# **Failure Scenarios (Real-world)**
## **1. Cache Node Failure**
- Data loss if no persistence
- Mitigation → replication
## **2. Network Partition**
- Different nodes see different cache states
- Leads to inconsistency
## **3. Cache-DB Inconsistency**
**Classic race condition**
T1: read miss → fetch DB
T2: update DB + invalidate cache
T1: writes stale data to cache

**Fix**
- Write-through
- Versioning
- Delayed double delete
# **Delayed Double Delete Pattern**
1. Delete cache
2. Update DB
3. Sleep (few ms)
4. Delete cache again

- Reduces stale writes from race conditions

# **Eviction + Memory Management**
- LRU → common, simple
- LFU → better for skewed traffic
- TTL-based eviction → avoids stale data

**Senior insight**
- Eviction ≠ invalidation
- Eviction = memory pressure
- Invalidation = correctness

# **Serialization Cost (Often Ignored)**
- JSON → readable but heavy
- Kryo / ProtoBuf → faster, compact

**Impact**
- Serialization/deserialization latency can dominate cache latency

# **Data Modeling in Cache**
- Avoid large objects → split keys
- Use **denormalized data** (read optimization)
- Store **precomputed results** (aggregations)
# **Observability (Production Readiness)**
Track:
- Hit ratio (cache hit / total requests)
- Eviction rate
- Latency (P95, P99)
- Hot keys
- Memory usage

# **When Cache Hurts**
- Low hit ratio → wasted complexity
- Highly volatile data → constant invalidation
- Large objects → memory pressure
- Incorrect invalidation → stale bugs

# **Integration with DB (Critical Thinking)**
## **Cache + DB Consistency Models**

- **Cache-aside + eventual consistency** → most practical
- **Write-through + strong consistency** → slower but safer
- **CDC (Change Data Capture)** → DB → stream → cache sync
# **Interview Edge Lines (Senior)**
- “Distributed cache introduces consistency problems, not just performance benefits.”
- “[[Cache Invalidation|Cache invalidation]] and race conditions are bigger challenges than cache storage.”
- “Hot keys and stampede can bring down DB even with cache.”
- “Multi-level caching improves latency but complicates consistency.”
- “Serialization cost and network hop often dominate cache latency.”

# **Mental Model (Refined)**

- Cache = **performance optimization layer, not correctness layer**
- Distributed cache = **shared, fast, eventually consistent memory system**
