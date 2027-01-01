# Time, Clocks & Ordering

**Definition (What)**
Time & ordering → how distributed systems reason about **event sequence** without a global clock.

---

# Why Time Is Hard

- No global clock
- Clock skew + drift
- Network latency > clock precision
- Failures reorder events

> Correctness depends on ordering, not timestamps.

---

# Types of Clocks

## 1. Physical Clocks

**What**

- Wall-clock time (system clock)

**Why**

- Human interpretation
- TTLs, logs, expiries

**How**

- NTP, PTP synchronization

**Problems**

- Skew, backward jumps
- Unsafe for causality

---

## 2. Logical Clocks

**What**

- Monotonic counters

**Why**

- Capture causality
- Ignore real time

**How**

- Increment on events
- Piggyback on messages

---

## 3. Lamport Clock

**What**

- Scalar logical clock

**Guarantee**

- If A → B then time(A) < time(B)

**Limit**

- Cannot detect concurrency

---

## 4. Vector Clock

**What**

- Per-node counters

**Guarantee**

- Detect causality vs concurrency

**Trade-off**

- Metadata grows with cluster size

---

## 5. Hybrid Logical Clock (HLC)

**What**

- Physical time + logical counter

**Why**

- Near-real timestamps
- Causality safe

**Used in**

- Spanner-like systems, CockroachDB

---

# Ordering Models

## Total Ordering

- Single global order
- Required for transactions
- Achieved via leader

📌 Example → Kafka partition, Raft log

---

## Partial Ordering

- Only causally related events ordered
- Higher availability

📌 Example → Dynamo-style systems

---

# Ordering Mechanisms

## Leader-based Ordering

- One writer decides order
- Strong consistency
- Bottleneck risk

📌 Links → Quorums + Leader Election

---

## Timestamp-based Ordering

- Compare clocks
- Requires skew handling
- Needs conflict resolution

---

## Log-based Ordering

- Append-only log
- Sequential offsets
- Replayable state

📌 Used in → Kafka, Event Sourcing

---

# Real System Examples

## Kafka

- Ordering guaranteed **per partition**
- Offset = logical clock
- Cross-partition ordering not guaranteed

---

## Databases

- MVCC uses timestamps
- Snapshot isolation depends on clock ordering
- Write skew risks without total order

---

## Cassandra / Dynamo

- Last-write-wins via timestamps
- Clock skew causes anomalies
- Read repair mitigates

---

# Common Pitfalls

- Using wall-clock for ordering
- Assuming synchronized clocks
- Cross-shard ordering assumptions
- Time-based shard keys (hotspots)

---

# Design Guidelines (How)

- Use **logical clocks** for correctness
- Use **physical clocks** for UX
- Prefer **leader + log** for strong ordering
- Accept partial order for scalability

---

# Interview One-liners

- **Why no global time?** → Physics + failures
- **Lamport vs Vector?** → Order vs concurrency
- **Why Kafka ordering is limited?** → Partitioned logs
- **Why HLC?** → Practical causality + time

---

# Golden Rule

> **In distributed systems, ordering is a protocol decision, not a timestamp.**
