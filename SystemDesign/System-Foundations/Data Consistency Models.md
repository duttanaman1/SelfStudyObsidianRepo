# What is a Data Consistency Model?
**Definition:** A data consistency model defines **what guarantees the system gives about reads and writes**, especially _when data is replicated, cached, or denormalized_.

In interviews, consistency is really about:
- **When a write becomes visible**
- **Who sees it**
- **In what order**

# Core dimensions of a data consistency model

## 1️⃣ Visibility guarantees
- **Strong / linearizable** → every read sees the latest committed write
- **Eventual** → reads may be stale, but replicas converge
- **Client-centric (session)** → consistency from _one client’s perspective_

👉 This is the _heart_ of the consistency model.

---

## 2️⃣ Update propagation strategy (where normalization fits)
This decides **how many places a change must update**.

### Normalization (relevant because it simplifies consistency)
- Single source of truth
- Fewer propagation paths
- Easier to reason about correctness

Used when:
- Writes must be correct
- Data changes frequently

### Denormalization (relevant because it complicates consistency)
- Multiple copies of the same data
- Requires fan-out updates
- Partial failure can create inconsistency

Used when:
- Reads dominate
- Latency matters more than immediate correctness

> Normalization and denormalization are not consistency models themselves, but **consistency enablers or stressors**.

---

## 3️⃣ Write propagation cost (Write Amplification)
**Definition:** How many physical updates are triggered by one logical write.

**Why it matters to consistency**
- More writes → more chances for partial failure
- Higher amplification → harder to keep replicas in sync

Examples:
- Denormalized tables
- Secondary indexes
- Replication + compaction

> High write amplification increases _consistency risk_ even if the model is strong.

---

## 4️⃣ Read vs Write paths (how guarantees are enforced)

### Write path (consistency is decided here)

- Validation
- Ordering
- Replication
- Durability

Strong consistency → **heavier write path**
Eventual consistency → **lighter write path**

### Read path (consistency is observed here)

- Cache vs replica selection
- Version reconciliation
- Read repair

A system can have:

- Weak writes but smart reads (eventual + repair)
- Strong writes and simple reads (linearizable)

---

# How these pieces fit together (key insight 💡)

> **Consistency is not one switch — it emerges from schema design, write fan-out, and read/write paths.**

|Design choice|Effect on consistency|
|---|---|
|Normalization|Easier correctness|
|Denormalization|Manual consistency management|
|High write amplification|Higher inconsistency risk|
|Heavy write path|Strong guarantees|
|Smart read path|Better perceived consistency|

---

# Practical examples

- **OLTP systems**
    Normalized schema + strong consistency → correctness first
    
- **User-facing APIs**
    Denormalized views + session consistency → UX first
    
- **Distributed KV stores**
    Lightweight write path + read repair → availability first

---

# Interview-ready closing line 🎯

> _“A data consistency model defines when writes become visible and in what order — schema choices, write amplification, and read/write paths don’t define consistency, but they determine how hard it is to maintain.”_
