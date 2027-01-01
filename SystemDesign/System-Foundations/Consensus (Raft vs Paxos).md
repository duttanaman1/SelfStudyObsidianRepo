# What is Consensus?
**Consensus** is how a distributed system makes all nodes agree on the same value (order of operations) despite failures.
Used for **replicated state machines**, **[[Leader Election|leader election]]**, **configuration**, **metadata** (e.g., etcd, ZooKeeper).

# One-liner takeaway 💡
- **Raft** = _Designed to be understood_: leader-based, opinionated, easier to implement/debug.
- **Paxos** = _Designed to be proven_: minimal guarantees, flexible, notoriously hard to reason about.

# Raft
**Definition:** A leader-based consensus algorithm that decomposes consensus into understandable pieces.

**Core ideas**
- **Strong leader**: exactly one leader handles client writes.
- **Log replication**: leader appends entries → followers replicate → commit on majority.
- **Safety via terms**: monotonically increasing terms prevent stale leaders.
- **Built-in reconfiguration**: joint consensus for membership changes.

**Pros**
- Simple mental model (leader, followers).
- Easier debugging & ops.
- Clear failure handling and recovery.

**Cons**
- Less flexible than Paxos.
- Leader can be a bottleneck (though fine for most systems).

**Used in**
- **etcd**, **[[Consul]]**, **TiKV**, **RethinkDB**

# Paxos
**Definition:** A family of protocols that achieve consensus through [[Quorums|quorums]] and proposals.

**Core ideas**
- **Roles**: proposer, acceptor, learner (can overlap).
- **Two phases**: prepare → accept.
- **Quorum intersection** guarantees safety.

**Variants**
- **Single-decree Paxos**: one value.
- **Multi-Paxos**: sequence of values with a stable leader (common in practice).
- **Fast Paxos**: fewer round trips, more complexity.

**Pros**
- Minimal assumptions.
- Extremely well-studied and formally proven.
- More flexible in theory.

**Cons**
- Hard to implement correctly.
- Hard to explain/debug.
- Reconfiguration is tricky and ad-hoc.

**Used in**
- **Chubby (Google)**, **Spanner (internals)**, **Zookeeper-like designs (conceptually)**

# Raft vs Paxos — Quick Comparison

|Dimension|**Raft**|**Paxos**|
|---|---|---|
|Mental model|Leader-centric|Proposal/quorum-centric|
|Learnability|Easy|Hard|
|Implementation|Straightforward|Error-prone|
|Leader election|Explicit|Emergent / implicit|
|Log replication|Built-in|Needs Multi-Paxos|
|Reconfiguration|First-class|Complicated|
|Interview clarity|⭐⭐⭐⭐⭐|⭐⭐|

# Failure & Safety (what interviewers care about)

- **Both** tolerate _f = ⌊(N−1)/2⌋_ failures.
- **No split-brain commits**: quorum intersection ensures safety.
- **Raft** prevents stale leaders via terms + log matching.
- **Paxos** prevents conflicting commits via prepare/accept rules.

# When to choose what?

- **Choose Raft when**
    You want correctness _and_ sanity: most modern systems, infra tooling, startups, ops-heavy teams.
- **Choose Paxos when**
    You need maximum theoretical flexibility or are extending an existing Paxos-based system.
