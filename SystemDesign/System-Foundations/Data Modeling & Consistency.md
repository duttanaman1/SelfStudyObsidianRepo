# What is Data Modeling & Consistency?

**Definition:** Data modeling defines **how data is structured, grouped, and partitioned**; consistency defines **what guarantees reads and writes observe**.
In [[Distributed Systems|distributed systems]], **modeling choices directly constrain the strongest consistency you can realistically provide**.

> In short: _bad modeling forces weak consistency; good modeling makes strong consistency cheap._

---

# 1️⃣ Normalization vs Denormalization (foundational trade-off)

## Normalization

- Single source of truth
- Minimal duplication
- Clear ownership

**Consistency impact**

- Easy to enforce strong consistency
- Fewer partial updates

**Cost**

- Join-heavy reads
- Cross-partition access at scale

**Use when**

- OLTP, high correctness, frequent updates

---

## Denormalization

- Data duplication for read speed
- Precomputed views / aggregates

**Consistency impact**

- Updates must fan out
- Partial failure ⇒ stale copies
- Often forces eventual consistency

**Cost**

- Write amplification
- Repair complexity

**Use when**

- Read-heavy systems
- Latency-sensitive APIs

> Denormalization doesn’t weaken consistency by itself — **it multiplies failure points**.

---

# 2️⃣ Write-Optimized vs Read-Optimized Models

## Write-Optimized Models

- Append-only logs
- Event streams
- Normalized records

**Consistency traits**

- Ordering is easy
- Replication is simpler
- Strong consistency achievable

**Examples**

- Kafka
- WAL-based [[Database|database]]s

---

## Read-Optimized Models

- Materialized views
- Aggregated tables
- Search indexes

**Consistency traits**

- Built via [[Async Pipelines|async pipelines]]
- Lag is expected
- Eventual consistency is natural

**Examples**

- [[Elasticsearch]]
- OLAP cubes

> Many systems deliberately split: **write-optimized core + read-optimized projections**.

---

# 3️⃣ Aggregates & Ownership Boundaries (DDD insight)

## Aggregates

**Definition:** A cluster of objects treated as **one consistency unit**.

**Rules**

- One aggregate → one transaction
- One owner for writes

**Consistency impact**

- Strong consistency inside aggregate
- Eventual consistency across aggregates

---

## Ownership Boundaries

- Each service/table owns its data
- No cross-service transactions

**Why this matters**

- Prevents distributed transactions
- Makes failures survivable

> Aggregates define **where strong consistency stops**.

---

# 4️⃣ Partition Keys & Hot Partitions

## Partition keys

**Definition:** How data is distributed across nodes.

**Consistency impact**

- Single-partition writes → strong consistency
- Cross-partition writes → coordination or eventual consistency

---

## Hot partitions

- Skewed keys (user_id=1)
- Time-based keys
- Popular entities

**Effects**

- Leader overload
- Increased write latency
- Stale reads during backpressure

**Mitigations**

- Key salting
- Bucketing
- Time-windowed partitions

> Poor partitioning can _silently degrade consistency_ by forcing async behavior.

---

# 5️⃣ Read Paths vs Write Paths

## Write Path (where consistency is enforced)

- Validation
- Ordering
- Replication
- Durability

Heavy write path ⇒ strong consistency
Light write path ⇒ eventual consistency

---

## Read Path (where consistency is observed)

- Cache selection
- Replica routing
- Read repair
- Version reconciliation

Smart read paths can:

- Mask staleness
- Improve perceived consistency

---

# 6️⃣ How Modeling Choices Force Eventual Consistency (critical insight 💡)

You _must_ accept eventual consistency when you choose:

- Denormalized data
- Cross-aggregate updates
- Cross-partition transactions
- Async materialized views
- Multiple owners of the same fact

**Example**
Updating user name:

- User table (owner)
- Order history
- Search index
- Analytics store

Only the owner can be strongly consistent — everything else must lag.

---

# Mental model to remember 🧠

|Modeling choice|Consistency outcome|
|---|---|
|Single owner, single partition|Strong|
|Multiple owners|Eventual|
|Denormalized copies|Eventual|
|Async projections|Eventual|
|Large aggregates|Contention|

---

# Interview-ready closing line 🎯

> _“Consistency is not a [[Database|database]] feature — it’s a consequence of data modeling. Normalization, ownership, and partitioning decide where strong consistency is possible and where eventual consistency is inevitable.”_
