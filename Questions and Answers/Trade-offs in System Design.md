# 1. What are consistency models in distributed systems?

Consistency defines how up-to-date and uniform data is across nodes after a write.

Types:

- Strong consistency → all reads see latest write
- Eventual consistency → reads may see stale data temporarily
- Causal consistency → preserves cause-effect ordering

Senior insight:
Strong consistency = correctness, Eventual = availability + performance. Choose based on business tolerance for stale data.

# 2. How does CAP theorem influence consistency choices?

CAP states you can only guarantee two of:

- Consistency
- Availability
- Partition tolerance (always required in distributed systems)

Trade-offs:

- CP → consistent but may reject requests
- AP → always available but may serve stale data

Senior insight:
Modern systems lean AP with eventual consistency + compensating logic.

# 3. What is eventual consistency and when is it acceptable?

System guarantees convergence over time, not immediate correctness.

Examples:

- Social feeds
- Analytics dashboards

Senior insight:
Use when temporary inconsistency doesn’t break business logic.

# 4. What is strong consistency and where is it required?

All reads return latest committed write.

Required in:

- Payments
- Inventory systems

Senior insight:
Strong consistency increases latency due to coordination (quorum, locks).

# 5. What is caching and why is it used?

Caching stores frequently accessed data closer to computation.

Benefits:

- Reduces latency
- Reduces DB load
- Improves throughput

Senior insight:
Caching shifts bottleneck from compute → memory.

# 6. What are common caching strategies?

- Cache-aside (lazy loading)
- Write-through (write to cache + DB)
- Write-back (async DB update)

if (cache.get(key) == null) {
    data = db.get(key);
    cache.put(key, data);
}

Senior insight:
Cache-aside is most flexible but requires careful invalidation.

# 7. What are cache invalidation strategies?

- TTL (time-based expiry)
- Explicit invalidation on write
- Versioning

Senior insight:
Cache invalidation is harder than caching itself; stale data bugs are subtle.

# 8. What is latency vs throughput?

Latency:

- Time per request

Throughput:

- Requests per second

Trade-off:

- Optimizing one may degrade the other

Senior insight:
User experience cares about latency; system efficiency cares about throughput.

# 9. How do you optimize for low latency?

- Reduce network hops
- Use caching
- Use async processing
- Keep payloads small

Senior insight:
Tail latency (p99) matters more than average latency.

# 10. How do you optimize for high throughput?

- Batch processing
- Parallelism
- Efficient data structures
- Load balancing

Senior insight:
Throughput optimization often increases latency slightly.

# 11. What is SQL vs NoSQL fundamental difference?

SQL:

- Structured schema
- ACID guarantees
- Strong consistency

NoSQL:

- Flexible schema
- Horizontal scalability
- Eventual consistency

Senior insight:
Choose based on access pattern, not trend.

# 12. When should you use SQL databases?

- Complex queries (joins)
- Transactions required
- Strong consistency needed

Examples:

- Banking systems
- Order management

Senior insight:
Relational model excels in data integrity and relationships.

# 13. When should you use NoSQL databases?

- High scalability
- Flexible schema
- Large-scale distributed systems

Examples:

- Logs
- User activity feeds

Senior insight:
NoSQL trades strict consistency for scalability.

# 14. What are types of NoSQL databases?

- Key-value (Redis)
- Document (MongoDB)
- Column-family (Cassandra)
- Graph (Neo4j)

Senior insight:
Each type is optimized for specific access patterns.

# 15. What is synchronous vs asynchronous communication?

Synchronous:

- Caller waits for response

Asynchronous:

- Caller continues, response handled later

CompletableFuture.runAsync(() -> task());

Senior insight:
Sync = simple but blocking; Async = scalable but complex.

# 16. When should you use async communication?

- Long-running tasks
- High-latency operations
- Decoupled systems

Examples:

- Message queues
- Event-driven systems

Senior insight:
Async improves scalability but introduces eventual consistency challenges.

# 17. What are trade-offs between sync and async systems?

Sync:

- Easier debugging
- Strong consistency

Async:

- Better scalability
- Loose coupling

Senior insight:
Hybrid systems are most common in production.

# 18. What is cache vs replica trade-off?

Cache:

- Fast reads
- May be stale
- Not source of truth

Replica:

- Consistent (eventually)
- Slower than cache
- Source of truth copy

Senior insight:
Cache = performance optimization, Replica = scaling reads.

# 19. When should you use cache vs read replicas?

Use cache:

- Hot data
- Read-heavy workloads

Use replicas:

- Large datasets
- Consistency important but can tolerate slight lag

Senior insight:
Cache reduces DB load; replicas distribute it.

# 20. What are consistency challenges with caching?

- Stale reads
- Cache stampede
- Race conditions

Senior insight:
Need strategies like locking, TTL, and refresh-ahead.

# 21. What is cache stampede and how do you handle it?

When multiple requests miss cache and hit DB simultaneously.

Solutions:

- Request coalescing
- Locking
- Early refresh

Senior insight:
Can bring down DB under high load.

# 22. What is read-after-write consistency?

Guarantee that a read immediately after write returns updated value.

Broken in:

- Eventual consistency systems
- Cache layers

Senior insight:
Critical for user-facing operations like profile updates.

# 23. What is quorum in distributed databases?

Quorum ensures consistency using majority agreement.

Formula:

- R + W > N

Where:

- R = read nodes
- W = write nodes
- N = total replicas

Senior insight:
Used in systems like Cassandra to balance consistency and availability.

# 24. What is replication lag and why does it matter?

Delay between primary and replica synchronization.

Impact:

- Stale reads

Senior insight:
Critical when using read replicas for user-facing reads.

# 25. What are best practices for system design trade-offs?

- Understand access patterns
- Measure before optimizing
- Prefer simplicity first
- Introduce complexity only when needed

Senior insight:
Most failures come from wrong trade-offs, not wrong technology.
