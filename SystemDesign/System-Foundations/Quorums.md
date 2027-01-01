Quorum → minimum number of nodes that must agree for read/write to succeed.

# Why Quorums Exist

- Prevent stale reads
- Balance consistency vs availability
- Tolerate node failures
- Enable replicated data safety

# Core Idea (Invariant)

> **R + W > N ⇒ strong consistency guarantee**

- **N** → total replicas
- **W** → write quorum
- **R** → read quorum

At least one replica overlaps between read and write.

## Types of Quorums
### Write Quorum (W)
- Number of replicas that must acknowledge write
- Higher W → stronger consistency, higher latency
### Read Quorum (R)
- Number of replicas consulted for read
- Higher R → fresher data, slower reads

# Common Quorum Configurations

| Pattern            | R   | W   | Behavior                            |
| ------------------ | --- | --- | ----------------------------------- |
| Strong consistency | 2   | 2   | Linearizable reads                  |
| Read-heavy         | 1   | 2   | Fast reads, safe writes             |
| Write-heavy        | 2   | 1   | Faster writes, stale reads possible |
| Eventual           | 1   | 1   | Max availability                    |

# System-wise Behavior
## Cassandra / DynamoDB
- Tunable consistency per request
- Quorum read = latest version via reconciliation
- Read repair fixes divergence
## Kafka
- ISR quorum (`acks=all`)
- Leader waits for in-sync replicas
- Prevents data loss on leader failure
## etcd / ZooKeeper
- Majority quorum
- Strong consistency (CP systems)
- [[Leader Election|Leader election]] depends on quorum

# Failure Handling (Why it works)
- Tolerates ⌊(N−1)/2⌋ failures
- Minority partition rejected
- Prevents split-brain writes

📌 Links → [[Partitioning & Hotspots]]

# Performance Trade-offs
- Higher quorum → higher latency
- Cross-AZ quorum → network cost
- Slow replicas delay quorum

# Advanced Concepts

## Sloppy Quorum
- Write to any available node
- Temporary replica
- Used for high availability
## Hinted Handoff
- Store write hints
- Replay after node recovery
## Read Repair
- Detect version mismatch
- Background synchronization
# Quorums vs CAP

- **CP systems** → strict quorums (etcd, ZooKeeper)
- **AP systems** → relaxed quorums (Dynamo-style)
- Quorum tuning = CAP trade-off control
# When to Use What (Interview framing)

- Financial systems → high W
- User feeds → low R, async repair
- Metrics/logs → R=1, W=1
- Config / metadata → majority quorum
# One-line Takeaway

> **Quorums are the lever that lets you trade latency and availability for correctness.**

# Quorums + Leader Election

- **Quorum** → agreement threshold
- **Leader election** → single writer / coordinator selection
- Together → **prevent split-brain + ensure ordered state changes**

## Why Leader Election Needs Quorums
- Prevent multiple leaders (split-brain)
- Ensure only one authority commits writes
- Guarantee monotonic state progression
- Survive node and network failures

## Leader Election Flow (How)
### 1. Election Trigger
- Leader crash
- Heartbeat timeout
- Network partition
### 2. Candidate Proposal
- Node increments term / epoch
- Requests votes from peers
- Includes last known log/version
### 3. Quorum Voting
- Each node votes once per term
- Vote granted if:
    - Candidate term is newer
    - Candidate state ≥ voter state
### 4. Leader Commit
- Candidate wins **majority quorum**
- Becomes leader for that term
- Starts heartbeats

## Ordering Guarantee (Why it’s safe)
- Quorum intersection across terms
- At least one node remembers latest committed state
- New leader must include committed entries
## Writes + Quorums + Leader
### Write Path
- Client → Leader
- Leader replicates to followers
- Commit when **write quorum acks**
- Leader applies state change
### Why Followers Can’t Accept Writes
- Prevent concurrent conflicting writes
- Enforce single ordering authority
- Simplify conflict resolution

## Failure Scenarios
### Leader Crash
- Election triggered
- New leader chosen via quorum
- Uncommitted writes discarded
### Network Partition
- Majority partition → continues
- Minority partition → no leader
- Availability sacrificed for consistency

## Split-Brain Prevention
- Single leader per term
- Majority voting
- Term fencing
- Old leaders rejected automatically

## Performance Trade-offs
- Election latency ∝ network RTT
- Larger clusters → slower elections
- Cross-AZ quorum → higher commit latency

## Advanced Concepts
### Fencing Tokens
- Monotonic leader IDs
- Reject stale leaders at storage layer
### Pre-Vote Phase (Raft)
- Prevent unnecessary elections
- Avoid leadership flapping
### Observer / Learner Nodes
- Non-voting replicas
- Scale reads without quorum cost
## Quorums vs Availability
- Majority unavailable → no leader
- System halts writes intentionally
- Correctness > liveness

## Interview One-Liners

- **Why majority?** → Quorum intersection guarantee
- **Why single leader?** → Total order of writes
- **Why term numbers?** → Fence stale authority
- **Why CP?** → Split-brain is worse than downtime

![[CAP Theorem#B. CAP ↔ Quorums]]
