---
tags:
  - linker-exclude
---

# Q1:
Cassandra is an AP system by CAP theorem. Yet you used it for a _high-consistency_ platform with LWT. Walk me through the trade-offs you consciously accepted — and where exactly LWT was applied in your design. Why not just use [[Database/PostgreSQL]] or a CP database like CockroachDB?

> SDP application which is using Cassandra as DB is supposed to be designed as Near real time application with heavy write (low read) and high performance.

1. Cassandra's peer-to-peer architecture allows for horizontal scaling as we expect to store a huge amount of data records for very long (30-50 year) period.
2. Cassandra's Availability will help to handle high QPS needed for NRT applications.
3. Since SDP stores data that needs to be consistent, we traded off to eventual consistency and using LWT made sure that the consistency is achieved in distributed setup, complex code handling race conditions.
4. Cassandra is highly resilient, no single point of failure. SDP application promises to have 99.9% uptime and can continuing serving the traffic even during node failures.
5. I acknowledge that using LWT, I tradeoff performance for correctness, which is acceptable trade-off for sensitive flows.
6. The records stored are hardly related and complex, hence no need to complex query tables.

## Q1a:
Be precise — **what exact operation** in your SDP pipeline used LWT (`IF NOT EXISTS` / `IF condition`)? What was the race condition or correctness problem you were solving? And at 50K TPS, what was the **observed latency overhead** of Paxos-based LWT compared to regular writes?

>LWT(If not exists) was used for saving records into database (saveHashRecords and saveToken Records). 2000 max Database LWT save operations on 1 API tokenize call.

>Save with LWT caused a race condition. We had a boolean check for save with LWT, we sometimes recieved false result which should mean that saving record in database has failed but it eventually saves in database. So we performed an immediate lookup (read without) after save with LWT handling this race condition of records not saved. Latency overhead due to LWT was 2-3x slower compared to regular writes. But this is a necessary tradeoff for maintaining consistency.. Batched LWT could have been an option but to resolve hot partitioning problem, we introduced bucketing using consistent hashing, which ensured that when doing save with LWT, most of the records will be saved individually, making Batched LWT useless.

But Batched LWT are used in records rotation using latest key that happens linearly.

## Q1b:
That means one API call is potentially triggering **2000 Paxos consensus rounds** in [[Database/Cassandra]]. Walk me through how you kept the `/tokenize` API latency acceptable for an NRT system. Did you parallelize these 2000 writes? What was your **p99 latency** on the tokenize endpoint under load — and how did you validate it?

>2000 Paxos consensus rounds if executed in linear fashion would result in disastrous latency. I introduced multi-threading. I used CompletableFutures and created separate thread pool executors for tokenize (1 read + 2 writes) and seperate thread pool executor for detokenize (1 read + 1 async write). Since tokenize to detokenize ratio is 9:1, we increase core size of tokenize compared to detokenize. Also we increased the write threads of Cassandra to handle write threads more. I performed load testing, stress testing and performance testing using gatling script. Based on the last performance testing, response time was 3.01 rps. p99 was also proper but I do not remember the value.

# **Q2:**
Walk me through your Gatling test design. What scenarios did you simulate — and how did you ensure your load test was actually representative of production traffic patterns, not just a best-case hammer test?

> Yes, previous linear flow for tokenize+detokenize with 9:1 performance testing resulted in 1.71 rps and then after async with completable futures and thread pool executors it was 3.01 rps. This was validated using self created Gatling script using AI, where constant Rate load injection profile was used. I acknowledge this load injection is not best representation of production traffic patterns, which would use rampUpUsers or spikeLoad.

## Q2a:
You used `constantRate` injection. In a real NRT tokenization system, traffic is rarely flat — you'd see morning spikes, batch windows, partner bursts. Did production ever behave differently from your Gatling results post-deployment? How did you monitor drift between test assumptions and real behavior?

> Test using mixture of spike load and rampup load was done for stress testing, where our actual goal was to get reduced error count, and after stress test we achieved 1.3% error. This signifies that Production would be okay. Also there is global, client and data element specific rate limiting in place, this is to ensure that [[SDP]] application is not misused.

# **Q3:**
A standard circuit breaker opens when failure rate crosses a threshold — it _stops_ traffic. But partial writes in Cassandra are a consistency problem, not a availability problem. The node is _up_, the write just partially succeeded across replicas.

Explain exactly how your circuit breaker worked against partial writes specifically. What was the **trip condition**? What happened to in-flight requests when it opened? And how did the WAL-inspired log fit into recovery — did you replay writes from it, and how did you guarantee **[[Idempotency|idempotency]]** during replay?

>Yes, partial writes are a consistency problem. Since we are dealing with sensitive data flow, we need to ensure that eventual consistency is maintained. We are using requestTracker Datastax interface that helps us track number of write failures due to unavailable exceptions, readtimeout exceptions, write time out exceptions. Based on this we maintain query live tracker snapshot and calculate Cassandra Quorum Health. If health is unhealthy we trip the circuit breaker into Open state and after some timeout, we again evaluate live query snapshot to check if circuit should be in half open state or not. Live Query snapshot is also a time based sliding window hence it will help evaluate Quorum Health for that instance of time. After in half open state, we are using probe counter to track success response and is success count is greater than a threshold then close the circuit.

>Cassandra was doing daily backup, but unlike Postgres point in time recovery, Cassandra Disaster Recover was 2 hours. To reduce this and also make sure we do not get token not found exception for a valid token, we are maintaining WAL-inspired log saved in SAN.

>The architecture approval of either synchronous WAL. And triage of logs and Cassandra db will be handled by DBA team.

# **Q4:**
The [[Strangler Fig Pattern|Strangler Fig pattern]] is about incremental replacement — you don't rewrite all at once. Walk me through how you managed **live traffic** during the migration. Specifically:

- How did you route traffic between legacy and new services simultaneously?
- How did you handle **data consistency** between the old credit card flow and new sidecar services during the cutover period?
- What was your [[Rollback|rollback]] strategy if the new flow failed in production?

>Created a wrapper services on top of legacy service. These wrapper services are built using [[Feature flags|feature flags]]. Slowly from legacy the code is migrated to appropriate wrapper services and deployed with feature flag =false in production but true in test environment. Then we switched the flags in legacy and wrapper services giving traffic but easy roll back option.

>In legacy application, we segregated the flow into multiple parts. The middle parts like decisioning making or application processing were directly exposed via API and the new services instead of starting from legacy flow, continued down the middle, utilizing only relevant flows.

>New modernized [[Microservices|microservices]] was intorduced for new channels. Thes new channels mostly had seperate DB. For the shared DB, the data of old Credit card and data or new channel CC is maintained in same DB, hence no consitency issue. No major DDL transformation were done during modernization.

>feature flag based rollback strategy.

# Q5
**Q5:** Tell me about a time you pushed back on a technical decision made by someone senior to you — architect, tech lead, or manager. What was the decision, what was your argument, and what was the outcome?

Multiple technical decisions. Some were approved, some were rejected, and some I rejected on my own.

Approved:
- Segregating tokenize and detokenize into different thread pool, hence making sure that one does not over burden each other.
- Using NavigableMap<Instant, Key> to get the active key. This make sure all the distributed servers of SDP application would pick the same Key to encrypt and decrypt at the given time (considered clock skewness difference as well). Reducing need for complex calculations and chance of inconsistency.
- Displaying failing keys (time-based sliding window) in health api
- Displaying cassandra node status using NodeStateListner in health api
- Count based rate limiting additional to client & global.
- Inline retry mechanism of DB calls.

Rejected: For Records rotation, I implemented rotation metrics evaluation using atomic variables, concurrent hashmaps and display on health api to reflect what is the current status of records rotation. These Exposure to health api was later removed because, clients or system who would consume health api do not need this info.

Self rejected [[Virtual Threads]] I did a PoC on implementing virtual threads replacing platform threads. Even though we had increased RPS 3.15 achieved, error rate also increased significantly to 7-8%. Getting lower error rate was out priority hence dropped the PoC. Also I had to figure out backpressure mechanism other than rate limiting to cassandra DB.

# Q6
Explain the difference between **platform threads** and **virtual threads** in Java 21 at the JVM level. Specifically — what is a **carrier thread**, how does **thread pinning** occur, and why did pinning likely contribute to your increased error rate during the Virtual Threads PoC?

- Platform thread = 1:1 mapped to OS thread. Expensive. Blocked on I/O = OS thread blocked.
- Virtual thread = M:N mapped. Many virtual threads multiplexed onto few **carrier threads** (platform threads managed by ForkJoinPool)
- **Thread pinning** = virtual thread gets stuck to carrier thread when it hits `synchronized` block or native method — loses the M:N benefit entirely
- Your PoC error spike was likely pinning on Cassandra driver's internal `synchronized` blocks — Datastax driver had known pinning issues before virtual thread compatibility fixes
# **Q7:**
What is the difference between `thenApply()`, `thenApplyAsync()`, and `thenCompose()` in `CompletableFuture`? When would using `thenApply()` instead of `thenApplyAsync()` cause a thread pool starvation problem in your tokenize flow?
>
- `thenApplyAsync` → different thread.
- `thenCompose` flattens nested `CompletableFuture<CompletableFuture<T>>` → `CompletableFuture<T>`.

>`thenApply()` runs on **whichever thread completed the previous stage** — not necessarily your custom thread pool. This means:

- If Cassandra driver's internal thread completes the write → `thenApply()` runs **on Cassandra's thread**
- You've now accidentally borrowed a thread from Cassandra's pool for your business logic
- Under 2000 concurrent LWT writes, this causes **cross-pool thread starvation** — Cassandra threads blocked doing your work, your tokenize pool starved waiting for Cassandra

# Q7:
Explain the difference between `FetchType.LAZY` and `FetchType.EAGER` and when each causes production problems.
Specifically — what is the **N+1 query problem**, how does it manifest with `LAZY` loading, and how do you fix it without switching to `EAGER`?
>
- `FetchType.LAZY` = load the associated entity **only when accessed** — works on `@OneToMany`, `@ManyToMany`, `@ManyToOne`, `@OneToOne`
- `FetchType.EAGER` = load the associated entity **immediately with parent** — same annotations, different behavior
- JPA **defaults**: `@OneToMany` → LAZY, `@ManyToOne` → EAGER. But these are defaults, not rules — you can override either.

> N+1 Problem — what you should know:

```java
@Entity
public class Order {
    @OneToMany(fetch = FetchType.LAZY)
    private List<OrderItem> items;
}

// This causes N+1
List<Order> orders = orderRepo.findAll(); // 1 query
for (Order o : orders) {
    o.getItems(); // N queries — 1 per order
}
```
1 query to fetch orders + N queries to fetch items = **N+1 problem.**
Fix:
```java
// JPQL fetch join
@Query("SELECT o FROM Order o JOIN FETCH o.items")
List<Order> findAllWithItems();

// Or EntityGraph
@EntityGraph(attributePaths = "items")
List<Order> findAll();
```
