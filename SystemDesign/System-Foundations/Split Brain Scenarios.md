# Split Brain Scenarios

**Definition (What)**
Split brain → multiple nodes believe they are the leader and accept writes simultaneously.

# Why Split Brain Happens

- Network partitions
- Clock skew / delayed heartbeats
- Weak or no quorum enforcement
- Improper leader fencing
- Misconfigured timeouts

# Why Split Brain Is Dangerous

- Divergent state
- Data corruption
- Lost or overwritten writes
- Irreconcilable conflicts

> Downtime is recoverable; split brain often isn’t.

# Common Split Brain Scenarios

## 1. Network Partition

- Cluster splits into A and B
- Both sides think other is dead
- Both elect leaders without quorum

## 2. Partial Connectivity

- Leader isolated from quorum
- Followers still communicate among themselves
- Dual leadership emerges

---

## 3. Clock-based Leadership

- Time-based leases expire incorrectly
- Skew causes premature takeover

---

## 4. External Dependency Failure

- Coordination service unreachable
- Nodes fall back to local decisions

---

# System Examples

## Databases

- Primary–primary writes without fencing
- Replication conflict storms

---

## Kafka

- Old leader continues producing
- New leader elected without epoch check

---

## Kubernetes

- Multiple control-plane leaders
- etcd quorum loss leads to write halt (by design)

---

# Prevention Techniques (How)

## Majority Quorum

- ⌊N/2⌋ + 1 required for leadership
- Minority partition becomes inactive

📌 Links → Quorums + Leader Election

---

## Leader Fencing

- Monotonic leader epochs
- Reject stale leaders at storage layer

---

## Term / Epoch Validation

- Every write tagged with term
- Old term writes rejected

---

## Heartbeat Discipline

- Conservative timeouts
- Avoid aggressive failure detection

---

## External Coordinator

- ZooKeeper / etcd
- Single source of truth for leadership

---

# Detection Signals

- Concurrent leaders observed
- Diverging logs
- Conflicting writes
- Rapid leadership churn

---

# Recovery Strategies

- Freeze writes
- Identify authoritative leader
- Roll back minority state
- Replay logs from quorum-approved leader

---

# Trade-offs

- Strict quorum → lower availability
- Relaxed rules → higher split-brain risk
- Correctness prioritized over uptime

---

# Interview One-liners

- **Why majority?** → Quorum intersection
- **Why fencing?** → Kill stale leaders
- **Why CP systems halt?** → Split brain worse than downtime

---

# Golden Rule

> **If a system keeps serving writes without a quorum, it’s flirting with split brain.**
