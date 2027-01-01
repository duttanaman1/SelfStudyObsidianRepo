# 1. What does CAP theorem really mean in real systems?

CAP states that in presence of network partition, a system must choose between:

- Consistency (C) → all nodes see same data
- Availability (A) → every request gets a response

Partition tolerance (P) is non-negotiable in distributed systems.

Real-world:

- Systems don’t “choose CA vs CP vs AP” statically
- They make trade-offs per operation

Senior insight:
CAP is not a design choice—it’s a constraint. Real systems dynamically trade consistency vs availability based on business needs.

# 2. How do real systems implement CAP trade-offs?

Examples:

- Apache Cassandra → AP (eventual consistency, tunable consistency levels)
- PostgreSQL → CP (strong consistency, limited availability under partition)

Senior insight:
Modern systems offer tunable consistency (e.g., quorum reads/writes) instead of fixed CAP behavior.

# 3. What is consistent hashing and why is it used?

Distributes data across nodes with minimal reshuffling when nodes change.

Flow:

- Hash(key) → ring position
- Nodes also mapped to ring

Senior insight:
Avoids massive data movement when scaling cluster.

# 4. What are virtual nodes (vnodes) in consistent hashing?

Each physical node owns multiple positions on ring.

Benefits:

- Better load distribution
- Easier rebalancing

Senior insight:
Without vnodes → uneven data distribution and hotspots.

# 5. How do you avoid hotspots in consistent hashing?

Strategies:

- Use high-cardinality keys
- Add vnodes
- Use key salting

Senior insight:
Hotspots are usually data modeling issues, not hashing issues.

# 6. What is distributed locking and why is it hard?

Ensures mutual exclusion across distributed nodes.

Challenges:

- Network failures
- Clock drift
- Partial failures

Senior insight:
Unlike local locks, distributed locks must handle uncertainty and failure.

# 7. What is Redlock algorithm?

Distributed lock using multiple Redis nodes.

Flow:

1. Acquire lock on majority of nodes
2. Validate within time window
3. Release safely

Senior insight:
Provides fault tolerance but is debated for strict correctness guarantees.

# 8. How does ZooKeeper provide distributed locking?

Uses:

- Ephemeral znodes
- Sequential nodes

Flow:

- Client creates sequential node
- Lowest node gets lock

Senior insight:
ZooKeeper provides stronger guarantees than Redis-based locks.

# 9. What is leader election in distributed systems?

Process of selecting a single node as leader.

Responsibilities:

- Coordination
- Write ownership

Senior insight:
Leader simplifies coordination but becomes critical component.

# 10. How is leader election implemented?

Techniques:

- ZooKeeper (ephemeral nodes)
- Raft consensus
- Paxos

Senior insight:
Consensus algorithms ensure correctness under failures.

# 11. What is clock skew and why is it dangerous?

Clock skew = difference in system clocks across nodes.

Problems:

- Incorrect ordering
- Expired locks
- Data inconsistency

Senior insight:
Never rely on system clocks for correctness in distributed systems.

# 12. What are logical clocks?

Track ordering of events without real time.

Example:

- Lamport clocks

Rule:

- Increment counter per event

Senior insight:
Provides ordering but not causality.

# 13. What are vector clocks?

Track causality between events.

Structure:

- Each node maintains vector of counters

Use:

- Detect concurrent updates

Senior insight:
More accurate than Lamport clocks but higher overhead.

# 14. How do logical vs vector clocks differ?

Logical clocks:

- Simple ordering

Vector clocks:

- Capture causality

Senior insight:
Vector clocks are used in systems like Dynamo for conflict resolution.

# 15. What is idempotency in distributed systems?

Operation can be applied multiple times without changing result.

Example:

PUT /order/123 → same result if retried

Senior insight:
Critical for retries and fault tolerance.

# 16. How do you design idempotent APIs?

Strategies:

- Use unique request IDs
- Store processed requests
- Use natural keys

if (requestId already processed) return previous response;

Senior insight:
Idempotency shifts complexity from retry logic to storage.

# 17. What is idempotency key pattern?

Client sends unique key per request.

Idempotency-Key: 12345

Server:

- Stores response for key
- Returns same response on retry

Senior insight:
Common in payment systems.

# 18. What are challenges with idempotency?

- Storage overhead
- Key expiration
- Handling partial failures

Senior insight:
Must define retention and cleanup strategy.

# 19. What are common distributed system pitfalls?

- Assuming no network failures
- Relying on system clocks
- Ignoring idempotency
- Poor partitioning strategy

Senior insight:
Failures are the norm, not the exception.

# 20. What are best practices for distributed system design?

- Design for failure
- Prefer eventual consistency when possible
- Use idempotent operations
- Monitor and observe system behavior
- Keep systems simple

Senior insight:
Distributed systems are about managing trade-offs, not eliminating them.
