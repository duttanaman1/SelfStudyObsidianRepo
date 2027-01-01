Failure modes describe the **ways components fail and how those failures propagate** through a system.

> Distributed systems don’t fail cleanly — they fail _partially, silently, and asymmetrically_.

# Core Failure Modes (interview must-knows)

## 1️⃣ Crash failures
**What happens**
- Node/process stops responding
- No more messages

**Examples**
- JVM crash
- Pod eviction
- Machine reboot

**Handling**
- Timeouts
- Heartbeats
- Leader re-election
- Replication

**Interview line**

> “Crash failures are the easiest to detect and recover from.”

---

## 2️⃣ Partial failures (the hardest one)
**What happens**

- Some components fail, others work
- System is neither fully up nor fully down

**Examples**
- One replica slow
- One AZ unavailable
- One shard overloaded

**Why it’s dangerous**
- Creates inconsistency
- Triggers retries and timeouts
- Can cascade

**Interview line**

> “Partial failure is the defining problem of [[Distributed Systems|distributed systems]].”

---

## 3️⃣ Network partitions
**What happens**
- Nodes are alive but cannot communicate

**Effects**
- Split-brain risk
- Stale reads
- Divergent state

**System choice**
- **CP** → block writes
- **AP** → allow divergence

**Handling**
- [[Quorums]]
- Leader fencing
- Versioning (terms / epochs)

---

## 4️⃣ Slow failures (gray failures)
**What happens**
- Component responds, but very slowly

**Examples**
- GC pauses
- Disk I/O saturation
- Network congestion

**Why worse than crashes**
- Not detected immediately
- Causes thread exhaustion
- Amplifies load

**Handling**
- Timeouts
- [[Circuit Breaker|Circuit breaker]]s
- Load shedding

---

## 5️⃣ Data corruption
**What happens**
- Wrong data, not missing data

**Examples**
- Bit rot
- Serialization bugs
- Bad deployments

**Handling**
- Checksums
- Versioned schemas
- Replication + validation
- Backups

**Interview line**

> “Corruption is more dangerous than downtime.”

---

## 6️⃣ Duplicate execution
**What happens**
- Same request processed multiple times

**Why**
- Retries
- At-least-once delivery
- Client timeouts

**Impact**
- Double charges
- Duplicate events

**Handling**
- [[Idempotency]] keys
- Deduplication
- Exactly-once semantics (where needed)

---

## 7️⃣ Cascading failures
**What happens**
- One failure overloads others
- Entire system collapses

**Examples**
- Retry storms
- Shared dependency outage
- Thread pool exhaustion

**Handling**
- [[Circuit Breaker|Circuit breaker]]s
- Bulkheads
- Backpressure

**Interview line**
> “Most outages are cascades, not single failures.”

---

## 8️⃣ Split-brain
**What happens**
- Multiple leaders accept writes

**Why**
- Network partitions
- Bad [[Leader Election|leader election]]

**Impact**
- Permanent data divergence

**Handling**
- [[Quorums]]
- Fencing tokens
- Epoch/term validation

---

# Failure Mode → Design Pattern Mapping (gold table ⭐)

|Failure mode|Primary defense|
|---|---|
|Crash|Replication, restart|
|Partial failure|Timeouts, isolation|
|Network partition|Quorums, CAP choice|
|Slow node|Circuit breakers|
|Duplicate execution|Idempotency|
|Cascading failure|Backpressure|
|Data corruption|Checksums, backups|
|Split-brain|Leader fencing|

---

# Key mental model 🧠

> **Failures are normal. Incorrect assumptions about failures cause outages.**

Most systems fail because:

- They assumed “the network is reliable”
- They assumed “this call is fast”
- They assumed “it runs only once”

---

# Interview-ready closing line 🎯

> _“[[Distributed Systems|Distributed systems]] don’t fail by crashing — they fail by being slow, partial, duplicated, and inconsistent. Good design assumes failure first.”_

[[Retry Pattern]]
