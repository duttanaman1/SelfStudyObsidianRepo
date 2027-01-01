Systems designed to handle massive traffic, data, and concurrency across multiple machines while remaining available and resilient.

# Core Goals

- **Horizontal scalability** – Add more machines, not bigger machines; scale-out over scale-up.
- **High availability** – Survive node, rack, or region failures without downtime.
- **Low tail latency** – Control p99/p999, not just average; user experience depends on worst-case.
- **Fault isolation** – Failures contained to small blast radius.
- **Operational observability** – Measure everything; unknown states kill [[Distributed Systems|distributed systems]].

# Scalability Model

- **Horizontal scaling** – Distribute load across nodes; remove single-node limits.
- **Stateless services** – Keep compute layer replaceable; state lives externally.
- **Elastic capacity** – Scale based on demand; traffic rarely constant.
- **Capacity planning** – Plan for peak × safety margin; not average load.

Concurrency ≈ QPS × Latency; scaling increases concurrency capacity.

# Data Partitioning (Sharding)

- **Hash-based partitioning** – Even distribution; good for uniform keys.
- **Range partitioning** – Ordered access efficient; risk of hot ranges.
- **Consistent hashing** – Minimal reshuffling when nodes added/removed.
- **Virtual nodes** – Multiple logical shards per machine; smooth load balance.
- **Hot partitions** – Skewed keys overload specific shards.

Partition key decides scalability ceiling.

# Replication

- **Leader–Follower** – Stronger write consistency; read scaling possible.
- **Multi-leader** – Higher write availability; conflict resolution needed.
- **Leaderless (quorum-based)** – Tunable consistency via read/write quorums.
- **Synchronous replication** – Stronger consistency; higher latency.
- **Asynchronous replication** – Lower latency; eventual consistency risk.

Replication improves availability but increases coordination complexity.

# Consistency Models

- **Strong consistency** – All reads see latest write; coordination cost high.
- **Eventual consistency** – System converges over time; better availability.
- **Read-after-write consistency** – User sees own writes; session guarantees.
- **Causal consistency** – Preserve cause-effect order; weaker than strong but intuitive.

Consistency choice affects latency, availability, and scalability.

# CAP & Tradeoffs

- **CP systems** – Prefer consistency over availability under partition.
- **AP systems** – Prefer availability; resolve conflicts later.
- **Partition tolerance mandatory** – Network partitions unavoidable at scale.

Design depends on business requirement, not theory preference.

# Request Handling at Scale

- **Load balancing** – Distribute traffic evenly across instances.
- **[[Service discovery]]** – Dynamic mapping of services; infra changes often.
- **Request amplification** – One request triggers many; internal load multiplies. [[High QPS APIs#Request Amplification]]
- **Latency budgets** – Divide SLA across components; enforce strict timeouts. [[High QPS APIs#Latency Budgets]]
- **Backpressure** – Reject excess traffic early; protect core capacity. [[High QPS APIs#Backpressure]]

Throughput meaningless without stability.

# Concurrency & Execution Model

- **Thread-per-request model** – Simple but limited by thread count and memory.[[High QPS APIs#Thread-per-request (blocking)]]
- **Event-driven / async model** – Efficient for I/O heavy systems; fewer threads. [[High QPS APIs#Async / Event-driven (non-blocking I/O)]]
- **Bounded thread pools** – Prevent unbounded resource growth.
- **Isolated pools per dependency** – Avoid cross-service starvation.
- **Head-of-line blocking** – Slow tasks delay fast ones in shared queues.

Execution model directly limits maximum QPS.

# Caching Strategy
[[High QPS APIs#Caching Strategy]]
- **In-memory cache** – Reduce read latency and DB load; critical for high QPS.
- **Cache-aside** – App loads data into cache on miss; simple control flow.
- **Write-through / write-behind** – Cache and DB coordination strategies.
- **TTL tuning** – Balance freshness vs load reduction.
- **Cache stampede protection** – Prevent thundering herd on expiry.

Caching converts expensive operations into memory lookups.

# Resilience Patterns
[[High QPS APIs#Resource Protection]]
- **[[Circuit Breaker|Circuit breaker]]s** – Stop calling failing services; prevent resource drain.
- **Bulkheads** – Isolate resources; one failure shouldn’t sink all.
- **Retries with backoff** – Recover from transient errors; avoid retry storms.
- **[[Idempotency]]** – Safe retries without duplicate side effects.
- **[[Graceful Degradation|Graceful degradation]]** – Serve partial response instead of failing entirely.

Failures are normal; resilience is design requirement.

# Data Management

- **Normalization vs denormalization** – Trade write cost vs read performance. [[Data Modeling & Consistency#1️⃣ Normalization vs Denormalization (foundational trade-off)]]
- **Read-optimized models** – Pre-aggregated data for fast reads. [[Data Modeling & Consistency#2️⃣ Write-Optimized vs Read-Optimized Models]]
- **Write-optimized models** – Append-heavy storage for high ingest.
- **Event-driven architecture** – Asynchronous processing for decoupling.
- **[[CQRS]]** – Separate read and write models; scale independently.

Modeling decisions force consistency behavior.

# Distributed Coordination

- **[[Leader Election|Leader election]]** – Single coordinator avoids split-brain scenarios.
- **[[Quorums]] (R + W > N)** – Guarantee overlap for consistent reads.
- **[[Consensus (Raft vs Paxos)]] protocols** – Maintain agreement across nodes.
- **[[Split Brain Scenarios]]** – Network partition creates multiple leaders; data divergence risk.

Coordination increases safety but reduces throughput.

# Observability

- **Metrics** – QPS, p95/p99 latency, error rate; baseline health signals.
- **[[Distributed Tracing|Distributed tracing]]** – Track request path across services.
- **Structured logging** – Machine-readable logs for correlation.
- **Alerting on saturation signals** – Queue depth, CPU, GC time.

Measure leading indicators, not just failures.

# Common Failure Patterns

- **Retry storms** – Retries amplify partial failures into outages.
- **Thundering herd** – Many clients hit resource simultaneously after recovery.
- **Hot keys** – Popular data overloads single shard.
- **Connection pool exhaustion** – All connections blocked; system stalls.
- **Cascading failure** – One dependency failure spreads system-wide.

Uncontrolled amplification is root cause of most outages.

# Scalability Mindset

- Design for failure first.
- Remove single points of contention.
- Bound every queue and resource.
- Prefer predictable degradation over catastrophic collapse.
- Stability > peak throughput.

High scale systems are about controlled complexity, not just more servers.
