High QPS APIs handle thousands to millions of requests per second while keeping latency predictable, resources stable, and failures contained.

Core goals:
- Stable p99 latency
- No cascading failures
- Controlled resource usage
- Linear scalability

# Traffic Modeling
Throughput = Requests/sec system can sustain without saturation
Latency = Time per request (watch p95/p99, not average)

Little’s Law:

`Concurrency = QPS × Latency`

If QPS = 20k and latency = 50ms
Concurrency = 20,000 × 0.05 = 1000 in-flight requests

Concurrency drives:
- Thread count
- DB connections
- Memory usage

# Request Amplification
One request fans out to multiple internal calls.

Example:
- 1 API call
- 5 downstream services
- 2 DB calls each
- 1.2 retry factor

Effective load multiplies rapidly.

Impacts:
- Internal QPS explosion
- Increased tail latency
- Higher failure probability

Controls:
- Coarse-grained APIs[^1] – Reduce chatty calls by combining multiple operations into a single request.
- Batching instead of N+1[^2] – Fetch or process multiple items in one call to avoid repetitive round trips.
- Caching hot reads[^3] – Serve frequently requested data from fast memory instead of hitting downstream systems.
- Idempotent retries[^4] – Ensure repeated requests produce the same result to make retries safe.
- Parallel fan-out with strict timeouts[^5] – Call dependencies concurrently but fail fast if any exceed their time budget.
- Collapse duplicate in-flight requests[^6] – Merge simultaneous identical requests to avoid duplicate downstream load.

Always calculate internal QPS, not just external.

# Latency Budgets
Total allowed response time is split across components.

Example (100ms SLA):

- Gateway: 5ms
- Business logic: 20ms
- Downstream services: 50ms
- DB: 20ms
- Buffer: 5ms

Rules:

- Downstream timeouts < upstream timeout
- Fail fast, don’t wait full timeout chains
- Avoid retry storms inside tight budgets
- Protect p99, not average

Tail latency grows under:
- Lock contention – Threads wait for shared resources, increasing worst-case response times.
- Queue buildup – Requests waiting in queues increase response delay exponentially under load.
- GC pauses – Stop-the-world garbage collection halts processing temporarily.
- Network jitter – Unpredictable network delays inflate p99 latency.

# Backpressure
System signals “slow down” when overloaded.

Without backpressure:
- Queues grow
- Memory spikes
- Thread starvation
- Cascading failure

Mechanisms:
- Bounded queues – Cap queued requests to prevent unlimited memory growth.
- [[Rate limiting]] – Restrict incoming request rate to sustainable levels.
- Load shedding (return 429/503) – Reject excess traffic early to protect core capacity.
- [[Circuit Breaker|Circuit breaker]]s – Stop calling failing dependencies to prevent resource drain.
- Adaptive concurrency limits – Dynamically adjust allowed parallelism based on system health.

Goal:
Fail fast instead of failing late.
Queue growth = latency growth.

# Threading, Pooling, Async Boundaries
Concurrency model defines scalability.

## Thread-per-request (blocking)

Simple but:
- Threads consume memory (~1MB stack)
- Context switching overhead
- Thread pool exhaustion → request rejection

Needs:
- Sized thread pools – Limit concurrent threads to match CPU and workload characteristics.
- Bounded queues – Prevent unlimited request buffering behind thread pools.
- DB pool tuned carefully – Align connection count with database capacity to avoid overload.

## Async / Event-driven (non-blocking I/O)
Threads not blocked on I/O.

Benefits:
- Higher throughput per core
- Better under I/O-heavy workloads

Risks:
- CPU-heavy work blocks event loop – Long computations stall all other non-blocking tasks.
- Harder debugging
- Requires careful async boundaries – Clearly separate blocking and non-blocking operations to avoid hidden bottlenecks.

## Pooling
DB pool size > DB capacity = meltdown
Too small = underutilization

Rules:
- DB connections proportional to CPU cores
- Avoid unbounded executors
- Separate pools for:
    - CPU work
    - IO work
    - External calls

Never share thread pool across unrelated workloads.

# Resource Protection
Protect:
- CPU
- Memory
- DB
- Downstream services

Use:
- Bulkheads (isolate resources per dependency) – Isolate resources per dependency to prevent shared failure impact.
- Circuit breakers – Short-circuit failing calls to preserve system capacity.
- [[Rate limiting]] (Token bucket / leaky bucket)– Enforce fair usage and prevent overload.
- Adaptive throttling – Automatically reduce traffic when system stress increases.

# Caching Strategy

High QPS read-heavy APIs require:

- In-memory cache (Redis / local cache) – Store frequently accessed data in fast storage to reduce latency.
- Cache-aside pattern – Application loads data into cache on miss and writes through DB.
- TTL tuning – Adjust expiration to balance freshness and load reduction.
- Stampede protection – Prevent multiple threads from recomputing the same expired key.
- Request coalescing – Combine concurrent identical cache misses into one backend call.

Hot keys must be monitored.

# Idempotency & Retries

High QPS + retries amplify load.

Best practices:
- Idempotency keys for write APIs
- Exponential backoff
- Jitter
- Retry only on safe failures
- Cap retry attempts

# Observability

Measure:
- QPS
- p95 / p99 latency
- Error rate
- Queue depth
- Thread pool utilization
- DB connection usage

Watch leading indicators:
- Queue growth
- GC time
- Context switching spikes

---

# Failure Patterns in High QPS
- Retry storms – Excessive retries multiply load during partial outages.
- Thundering herd – Many clients simultaneously hit a resource after cache expiry or recovery.
- Hot partitions – Uneven key distribution overloads specific shards.
- Connection pool exhaustion – All connections occupied, causing request blocking.
- Lock contention – Excessive synchronization reduces throughput.
- Head-of-line blocking – Slow requests delay faster ones in shared queues.

---

# Interview-Level Summary

High QPS APIs require:

- Predictable latency under load
- Controlled request amplification
- Clear latency budgets
- Strict backpressure
- Proper threading and pool isolation
- Protection of downstream dependencies
- Strong observability

If concurrency grows unbounded → latency explodes → failures cascade.

[^1]: (e.g., `/dashboard` returns user, orders, and notifications instead of 5 separate calls
[^2]: fetch 100 product details in one DB/API call instead of 100 individual calls
[^3]: e.g., product catalog, user profile
[^4]: (so payment isn’t processed twice during retry
[^5]: e.g., pricing, inventory, recommendations
[^6]: **Collapsing duplicate in-flight requests** (request coalescing) ensures that if 1,000 users request the same popular item simultaneously, only one backend call is made and others wait for its result—preventing a thundering herd effect.
