# 1️⃣ Strong vs Eventual Consistency

## **Strong Consistency**
**Definition:** Every read returns the most recently committed write.
**How it’s achieved**
- Leader-based writes: All writes go through a single leader node. Acknowledges only after replication condition is met. No conflicting concurrent writes
- [[Quorums]] (read/write majority): read and write majorities intersect, at least one node has the latest value.
- Synchronous replication: Primary waits until replicas confirm the write before responding.

**Why use it**
- Correctness > availability
- Financial systems, metadata, locks

**Trade-offs**
- Higher latency
- Lower availability during partitions (CAP)

**Interview line**

> “Strong consistency gives linearizability — the system behaves like a single machine.”

---
## **Eventual Consistency**
**Definition:** Replicas may temporarily diverge, but will converge if no new writes occur.

**How it’s achieved**
- Asynchronous replication
- Gossip / anti-entropy
- Conflict resolution (LWW, CRDTs)

**Why use it**
- High availability
- Low latency, global scale

**Trade-offs**
- Stale reads
- Conflict handling complexity

> “Eventual consistency favors availability; correctness is probabilistic and time-bound.”

---

# 2️⃣ Session Guarantees (Client-Centric Consistency)
**Definition:** Guarantees that apply _from a single client’s perspective_, even if the system is eventually consistent.

## Core session guarantees

### ✅ Read-your-writes
**Meaning:** After a client writes, it will never read an older value.

**How**
- Session stickiness
- Version tracking
- Leader routing

---

### ✅ Monotonic reads
**Meaning:** Once a client reads a value, it won’t read an older one later.

**How**
- Track last-seen version
- Route to replicas ≥ that version

---

### ✅ Monotonic writes
**Meaning:** Writes from the same client are applied in order.

**How**
- Session sequencing
- Per-client ordering

---

### ✅ Writes-follow-reads
**Meaning:** A write is based on the latest read seen by that client.

**How**
- Version checks / CAS
- Conditional writes

**Why session guarantees matter**
- Provide **illusion of consistency**
- Cheap compared to strong consistency
- Huge UX improvement

> “Session guarantees are consistency for humans, not for replicas.”

---

# 3️⃣ Client-Observed Consistency

**Definition:** What _clients actually perceive_, regardless of the system’s internal consistency model.

## Why it matters

Two systems can both be “eventually consistent” internally but feel very different to users.

---

## Common client-observed models

### 🔹 Linearizability
- Global real-time order
- Reads see latest committed write
- Expensive but simple

### 🔹 Sequential Consistency
- Same order for everyone
- Order doesn’t have to match real time

### 🔹 Causal Consistency
- Preserves cause → effect
- Independent operations may reorder

### 🔹 Session Consistency
- Guarantees scoped to a client session
- Widely used in practice

---

## Example
User updates profile picture:

- **Eventual consistency only** → user may see old photo
- **Session consistency** → user always sees new photo
- **Strong consistency** → everyone sees new photo immediately

---

# How real systems combine these

|System|Internal model|Client-observed guarantee|
|---|---|---|
|ZooKeeper|Strong (Zab)|Linearizable reads (leader)|
|etcd|Strong (Raft)|Linearizable|
|Cassandra|Eventual|Tunable + session guarantees|
|DynamoDB|Eventual / Strong (opt-in)|Session-like semantics|
|Kafka|Strong per partition|Monotonic reads per consumer|

---

# Decision cheat sheet 🧠

- **Money / locks / metadata** → Strong consistency
- **Social feeds / metrics** → Eventual + session guarantees
- **User-facing UX** → Client-observed consistency > theoretical model

---

# Interview closer 🎯

> _“Consistency isn’t what replicas agree on — it’s what users observe. Session guarantees bridge the gap between strong and eventual systems.”_
