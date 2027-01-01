CAP Theorem states that in a distributed system, you can guarantee only two of the three: Consistency (C), Availability (A), and Partition Tolerance (P).**

# 2. What do C, A, P actually mean?

## Consistency (C)
**Every read returns the most recent successful write.**
- All nodes see the same data at the same time
- No stale reads
- Similar to strong consistency / linearizability
## Availability (A)
**Every request receives a response (success or failure), even during failures.**
- System never hangs
- May return stale or partial data
- “Always responds” is the key idea
## Partition Tolerance (P)
**System continues to operate despite network partitions (node-to-node communication failures).**
- Messages can be dropped or delayed
- Nodes may be isolated
- Mandatory for any real distributed system
# 3. Why is there a tradeoff?
When a **network partition happens**, nodes cannot talk to each other.
- **Consistency (C):**
    👉 Reject requests until nodes sync
    👉 Some requests fail → Availability drops
- **Availability (A):**
    👉 Serve requests from isolated nodes
    👉 Data may be stale → Consistency drops

# 4. When to choose CP vs AP?

## Choose CP (Consistency + Partition Tolerance)
**When correctness matters more than uptime**

- Financial systems
- Inventory / stock count
- User authentication
- Order processing
- Banking / payments

Behavior:
- System may reject requests during partition
- Prevents incorrect data
## Choose AP (Availability + Partition Tolerance)
**When uptime matters more than immediate correctness**

- Social media feeds
- Metrics / logs
- Recommendations
- Search
- Analytics

Behavior:
- Always responds
- Data may be eventually consistent

# 5. PACELC Theorem (Extension of CAP)

## Why CAP is incomplete

CAP talks **only about partition scenarios**.
But most systems run **without partitions** most of the time.
## One-liner definition

If there is a Partition (P), choose Availability or Consistency; Else (E), choose Latency or Consistency.**

`If P  → A or C Else → L or C`

| Scenario         | Question                    |
| ---------------- | --------------------------- |
| During partition | Availability vs Consistency |
| Normal operation | Latency vs Consistency      |
## Example interpretations

- Some systems choose **low latency** over strong consistency even _without_ partitions
- Others maintain strong consistency but accept higher latency

📌 **PACELC explains real-world design better than CAP**

# 6. System Examples (Interview Gold)

## [[Database/PostgreSQL]]
**Category:** CA (single-node) / CP (distributed setups)
- Strong consistency
- High availability via replicas
- No partition tolerance in single-node
- Distributed Postgres (Citus) → CP

👉 **If partition happens, writes may fail**
## MongoDB
**Category:** CP
- Primary-secondary replication
- Writes go to primary
- If primary unreachable → writes fail
- Consistency prioritized

## [[Database/Cassandra]]
**Category:** AP
- Peer-to-peer
- Tunable consistency
- Writes always accepted
- Eventual consistency

👉 Defaults to **AP**, but consistency can be tuned using LWT

## [[Elasticsearch]]
**Category:** AP (with some CP behaviors)
- Search optimized
- Writes accepted during partitions
- May return stale results
- Master election can block writes briefly

👉 **Mostly AP, not ideal for transactional consistency**
## [[Database/Redis]] (Cluster)
**Category:** AP (default)
- High availability
- Replicas async
- Data loss possible during failover
## ZooKeeper / etcd
**Category:** CP
- Strong consistency
- Leader-based
- Writes fail during partition

👉 Used for coordination, not data storage
___

# 1. Mapping CAP → Application Types

## OLTP Applications
**Examples:** Payments, orders, inventory, banking
### CAP Choice: **CP**

- Incorrect data is unacceptable
- Lost or duplicate writes = money loss
- Strong read-after-write consistency required

📌 **Design intuition:**
> “If network breaks, stop accepting writes.”

## Analytics / Data-Intensive Applications
**Examples:** Logs, metrics, reporting, dashboards
### CAP Choice: **AP**

- Data correctness can be eventual
- Queries are often aggregations
- Missing few events is acceptable

📌 **Design intuition:**
> “Never block writes, reconcile later.”

## Real-time / Near Real-time Applications
**Examples:** Chat, feeds, notifications, live dashboards
### CAP Choice: **AP → CP (selective)**

- Reads must be fast
- Writes should rarely block
- Some operations need strong consistency (presence, ordering)

📌 **Design intuition:**
> “User experience first, correctness where it matters.”

# CAP Mapping Summary Table

|App Type|CAP Choice|Reason|
|---|---|---|
|OLTP|CP|Correctness > uptime|
|Analytics|AP|Throughput > correctness|
|Real-time|AP + CP|Latency first, coordination consistent|

# 2. Connecting CAP with Core Distributed Mechanisms

## A. CAP ↔ Replication
**Replication = keeping copies of data across nodes**
### How replication impacts CAP

#### Synchronous Replication 👉 **CP behavior**
- Write acknowledged after all replicas confirm
- **Strong consistency**
- **Lower availability**
#### Asynchronous Replication 👉 **AP behavior**
- Write acknowledged before replicas sync
- **High availability**
- **Eventual consistency**

## B. CAP ↔ [[Quorums]]
**Quorum ensures that read and write operations overlap on a majority of replicas.**
### Quorum math
If:
`N = total replicas
`W = write quorum` (replicas required to acknowledge write)
`R = read quorum` (replicas consulted for read)
Guarantee consistency if:
`R + W > N`

### How quorums affect CAP
#### Strong consistency 👉 **CP**
- Large W and R
- Writes may fail during partition
#### High availability 👉 **AP**
- Small W and R
- Writes succeed even during failures
### Example: [[Database/Cassandra]] (Tunable CAP)

- `ONE` → AP
- `QUORUM` → Balanced
- `ALL` → CP

📌 **Interview line**

> “[[Quorums]] let systems move along the CAP spectrum dynamically.”

## C. CAP ↔ Leader Election
**[[Leader Election|Leader election]] decides which node is authoritative for writes.**
### Leader-based Systems 👉 **CP behavior**
**Examples:** [[Database/PostgreSQL]], MongoDB, ZooKeeper

- Only leader accepts writes
- Followers replicate
- If leader unavailable → election
#### During partition

- Minority side cannot elect leader
- Writes blocked
- Prevents split-brain
### Leaderless Systems 👉 **AP behavior**
**Examples:** [[Database/Cassandra]], DynamoDB

- Any node can accept writes
- Conflict resolution later
- No single point of failure
## D. CAP ↔ Consensus Protocols

### Paxos / Raft 👉 **CP**
- Majority agreement
- Requires quorum
- Rejects operations without majority
### Gossip protocols 👉 **AP**
- Eventually converge
- No strict agreement
