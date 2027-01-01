Sharding → horizontal data partitioning across nodes using a shard key.

# Why Sharding Exists

- Scale beyond single-node limits
- Increase throughput (parallelism)
- Isolate failures
- Reduce per-node data size
# Core Design Question

> **What is the shard key and how evenly does it distribute load?**

Bad shard key = hotspots + re-sharding pain.

# Common Sharding Strategies

## 1. Hash-based Sharding
**What**

- Hash(key) → shard

**Why**

- Uniform distribution
- Simple to reason

**How**

- Consistent hashing
- Modulo hashing (static clusters)

**Trade-offs**

- Hard range queries
- Hot keys still possible

---

## 2. Range-based Sharding

**What**

- Key ranges → shard

**Why**

- Efficient range scans
- Ordered data access

**How**

- Predefined or dynamic ranges
- Split ranges when large

**Trade-offs**

- Time-based hotspots
- Requires active rebalancing

---

## 3. Directory-based Sharding

**What**

- Lookup service maps key → shard

**Why**

- Flexible placement
- Easy resharding

**How**

- Metadata service (DB / cache)

**Trade-offs**

- Extra hop
- Metadata availability risk

---

## 4. Composite / Compound Sharding

**What**

- Multiple fields form shard key

**Why**

- Reduce skew
- Preserve query locality

**How**

- `(userId, region)`
- `(date, hash(id))`

**Trade-offs**

- Complex queries
- Key design rigidity

---

# Hotspot Mitigation Patterns

- Key salting
- Bucketing hot keys
- Time-window + hash
- Adaptive re-sharding

📌 Links → Partitioning & Hotspots

---

# System-specific Examples

## Cassandra

- Partition key = shard key
- Avoid unbounded partitions
- Use composite keys

---

## DynamoDB

- Partition key + optional sort key
- Auto-scaling hides rebalancing
- Hot partitions still possible

---

## Sharded SQL

- Application-level routing
- Cross-shard joins expensive
- Transactions limited or 2PC

---

## Kafka

- Partition key determines ordering
- More partitions ≠ fewer hotspots
- Custom partitioners help

---

# Sharding vs Replication

- Sharding → scale **writes**
- Replication → scale **reads**
- Often combined

---

# Re-sharding Strategies

| Online rebalancing                | Live movement of partitions between nodes while the system continues serving traffic. | - Cluster detects imbalance (CPU, storage, QPS)<br>    <br>- Select partitions to move<br>    <br>- Copy data to new node<br>    <br>- Sync delta writes during transfer<br>    <br>- Switch ownership<br>    <br>- Old replica removed                                               |
| --------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dual-write + backfill             | Write new data to both old and new shard layout, then backfill historical data.       | - Introduce new shard topology<br>    <br>- All new writes go to:<br>    <br>    - Old shard<br>        <br>    - New shard<br>        <br>- Background job copies historical data<br>    <br>- Verify consistency<br>    <br>- Cut over reads<br>    <br>- Stop writing to old shard |
| Consistent hashing ring expansion | Add new nodes to hash ring with minimal key movement.                                 | Before:<br><br>`Hash Ring: A — B — C`<br><br>Add node D:<br><br>`A — B — C — D`<br><br>Only keys between C and D move to D.                                                                                                                                                           |
| Read-repair-driven migration      | Lazy migration where data moves to new shard only when it is read.                    | - Routing layer knows new shard mapping<br>    <br>- On read:<br>    <br>    - If data found on old shard<br>        <br>    - Copy to correct new shard<br>        <br>- Over time, hot data migrates automatically<br>    <br>- Background job cleans old shards                    |

---

# Anti-patterns (Call Out in Interviews)
An anti-pattern is a shard key choice that works at small scale but causes hotspots, imbalance, or painful re-sharding later.

- Time-only shard keys: Using only timestamp (e.g., `created_at`) as the shard key. Solution: **Bucketing or Composite key**
- UserId without entropy: shard = userId % N. But Not all users generate equal traffic. Use consistent hashing with virtual nodes[^1]
- Ignoring future growth: Hardcoding 4 shards or Assuming 10M users max. Solution Consistent hashing with virtual nodes
- Assuming uniform traffic forever

---

# Interview One-liners

- **Best shard key?** → High cardinality + even access
- **When hash?** → OLTP workloads
- **When range?** → Analytics, scans
- **Hardest part?** → Re-sharding without downtime

---

# Golden Rule

> **Shard for load distribution first, query efficiency second.**

___
## Re-sharding Playbook

**Definition (What)**
Re-sharding → redistribute data across shards to fix imbalance or scale capacity.

---

## When Re-sharding Is Needed (Why)
- Hot shards (QPS / size skew)
- Node saturation (CPU / IO)
- Storage growth limits
- Shard count increase
- Shard key evolution

📌 Links → [[Partitioning & Hotspots]], Sharding Strategies

---

## Core Constraints

- Zero / minimal downtime
- No data loss
- Correct routing at all times
- Backward compatibility

## Step-by-Step Playbook (How)

### 1. Prepare Metadata

- Add new shard map / ring
- Version shard config
- Deploy routing logic (old + new)

---

### 2. Enable Dual Routing

- Reads → old shards (source of truth)
- Writes → old + new shards (dual-write)
- Idempotent writes mandatory

📌 Links → [[Idempotency]], [[Quorums]]

---

### 3. Backfill Data

- Copy historical data to new shards
- Chunked migration
- Throttled to protect hot shards
- Checksums / row counts for validation

---

### 4. Catch-up Sync

- Replay write logs / CDC
- Ensure new shards fully up-to-date
- Compare lag metrics

---

### 5. Switch Read Path

- Reads → new shards
- Feature-flag controlled
- [[Fast rollback]] supported

---

### 6. Decommission Old Shards

- Disable dual-writes
- Freeze old shards
- Delete after safety window

---

## Common Re-sharding Patterns

### Hash Ring Expansion

- Add nodes to consistent hash
- Minimal key movement
- Used by Dynamo-style systems
### Range Split

- Split large ranges
- Move sub-ranges
- Used in Bigtable / HBase

### Key Redesign

- Old key → new composite key
- Requires full migration
- Highest risk, highest payoff

---

## System-Specific Notes

### Cassandra
- Token rebalancing
- Streaming via bootstrap
- Avoid repair storms

### DynamoDB
- Hidden but still key-design sensitive
- Adaptive capacity helps, doesn’t eliminate hotspots

### Sharded SQL
- App-level routing updates
- Foreign keys hardest part
- Avoid distributed transactions

### Kafka
- Partition increase ≠ rebalance
- Consumers must handle reassignments
- Ordering breaks for existing keys

---

## Safety Mechanisms

- [[Feature flags]]
- Canary shards
- Shadow reads
- Rate-limited migration
- Hard rollback switch

---

## Failure Scenarios to Plan For

- Partial backfill
- Dual-write divergence
- Read inconsistency
- Latency spikes
- Hot shard amplification

---

## Metrics to Watch

- Per-shard QPS
- Migration lag
- Error rates
- p99 latency
- Data mismatch counts

---

## Anti-Patterns

- Re-shard during peak traffic
- No rollback plan
- Non-idempotent writes
- Blind full-speed backfill
- Changing key without query audit

---

## Interview One-liners

- **Hardest part?** → Serving correct reads during migration
- **Why dual-write?** → No write loss
- **Rollback?** → Switch reads back, stop dual-write
- **When redesign key?** → Only if skew is fundamental

---

## Golden Rule

> **Re-sharding is a traffic problem disguised as a data problem.**

[^1]: **Consistent hashing with virtual nodes** is a sharding technique where both data and servers are mapped onto a logical hash ring, and each physical server is represented by multiple “virtual nodes” (vnodes) on that ring. Instead of assigning one large continuous hash range per server, you spread many small hash ranges (vnodes) across the ring for each server. When a new server is added or removed, only the keys belonging to the affected virtual nodes move, not the entire dataset. This minimizes data reshuffling (typically ~1/N of keys move) and, more importantly, improves load balancing — because traffic and data are distributed across many small partitions rather than a few large ones. Virtual nodes also help absorb skew: if one vnode becomes hot, its load is only a fraction of the total capacity of that physical machine. Systems like Cassandra and Dynamo use this approach to achieve smoother scaling, better fault tolerance, and more predictable rebalancing during cluster changes.
