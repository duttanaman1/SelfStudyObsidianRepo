---
tags:
  - linker-exclude
---

Mastercard[^1]

1. Architected a high-consistency [[PII]] data platform using Apache [[Database/Cassandra]] (LWT[^2]) designed for 50K TPS with near-real-time processing[^3], structured as a modular monolith with query-first access patterns[^4] and optimized record partitioning[^5] to mitigate hot-partition[^6] issues
2. Engineered [[Database/Cassandra]] fault tolerance with quorum-loss detection[^7], consistent read/write enforcement during quorum unavailability[^8], and a custom [[Circuit Breaker|circuit breaker]] preventing partial writes[^9]; architected a WAL-inspired append-only log on NAS/SAN to automatically replay lost writes back to Cassandra[^10].
3. Led performance engineering using [[JProfiler]] to identify bottlenecks and redesigning execution paths with [[CompletableFutures]] and [[Blocking Queues]],[^11] improving throughput by 76% validated through [[Gatling]] [^22]and [[BlazeMeter]]; benchmarked [[Java 21]] [[Virtual Threads]] [^12]to evaluate high-concurrency scalability gains.
4. Strengthened platform security and reliability by integrating [[Enclave|enclave]]-based cryptographic services (DCaaS), designing encryption pipelines with compression[^13] and PKCS#7 padding[^14], implementing key-revocation strategies[^15], and improving cache hit rate from 60% to 84% via Caffeine LoadingCache[^16].
5. Designed a distributed architecture[^17] with Kafka-based CDC and transformation pipelines, [[Database/PostgreSQL]] persistence, and SAGA workflows; engineered async processing with [[Database/Redis]] caching, [[Circuit Breaker]], and idempotent handling[^18], reducing processing time by 58% (12 → 5 mins); authored HLD/LLD architecture documentation.
6. Migrated a legacy UI to reusable React components and a micro-frontend architecture[^19]; implemented SWR[^20] data fetching with optimistic updates[^21] and prototyped [[gRPC]] for large payload transfers.
   
Barclays

7. Built backend and UI features for a customer acquisition platform, modernizing the system by extracting [[domain-driven design]] backend services and refactoring legacy UI into a [[feature-driven]] [[React]] architecture to support scalable onboarding of new enterprise clients.
8. Designed event-driven and asynchronous processing using [[ActiveMQ]] and [[Apache Camel]] 3.0–based orchestration, improving routing efficiency and reducing coupling between core processing and client-specific extensions.[^5]
9. Owned platform reliability and delivery by introducing [[Docker]]-based deployments with versioned application snapshots, reducing deployment time by 40%, and eliminating security vulnerabilities and code smells, enforcing 95% unit test coverage via [[TDD]], and resolving production issues per release standards.

[^1]: Worked in 2 projects: Sensitive Data Protection and Enterprise Offers Platform. PoC Done: grPC, [[Virtual Threads]],
[^2]: [[Database/Cassandra#LWT (Lightweight Transactions)]]
[^3]: [[Near Real-Time Applications]]
[^4]: In Apache Cassandra, you define tables so that each query can be served with a **single, fast partition lookup**, avoiding joins, scans, or aggregations. In RDBMS, the pattern is **schema-first (normalized modeling)** → design data structure independent of queries, then use SQL (joins, indexes) to serve flexible access patterns.
[^5]: data is split across nodes using a partition key so each query hits a specific node instead of scanning the cluster. Ways to do partitions: [[High Scale Distributed System#Data Partitioning (Sharding)]]
[^6]: [[Partitioning & Hotspots]]
[^7]: Apache Cassandra does NOT expose “quorum lost” as a state. Used`RequestTracker` and `NodeStateListener` interfaces exposed from DataStax Java Driver to observe runtime exceptions (`ReadTimeOutException`, `WriteTimeOutException`, `NodeUnavailableException`) and estimate Cassandra Quorum state.
[^8]: Enforced consistency during quorum loss by mandating QUORUM-level operations with no fallback, using a circuit breaker to fail fast on quorum instability, and explicitly avoiding retries at lower consistency levels—ensuring no partial writes or stale reads were ever served
[^9]: Implemented a quorum-aware custom circuit breaker: kept the circuit closed in healthy state, transitioned to half-open under degradation with token-bucket [[Rate limiting|rate limiting]] to allow controlled probes, and moved to open on sustained failures or explicit quorum unavailability—failing fast with no retries and no consistency downgrades.
[^10]: Implemented a WAL-style append-first logging mechanism with segmented per-node logs, and reduced latency by decoupling disk I/O using asynchronous buffered writes, group commit, and memory-mapped files. Controlled durability using periodic fsync and bounded queues for backpressure, ensuring high throughput while limiting data loss exposure to a few milliseconds.
[^11]: Optimized a synchronous request pipeline by decomposing it into parallel execution stages using `CompletableFuture` with custom `ThreadPoolExecutor`s, and offloading non-critical work to asynchronous queues. This reduced end-to-end blocking, improved resource utilization, and increased throughput by ~76% (1.7 → 3.0 RPS), validated via Gatling and BlazeMeter. Also benchmarked [[Java 21]] virtual threads to evaluate scalability under high concurrency.
[^22]: ![[Gatling#Injection Profiles (Very Important for Interviews)]]
[^12]: [[Virtual Threads]]
[^13]: What type of compression. Also mention why compression needed.
[^14]: **PKCS padding (commonly PKCS#7)** = a scheme to pad plaintext so its length becomes a multiple of the block size in block cipher encryption. Block ciphers (like AES) work on fixed sizes (e.g., 16 bytes). If data isn’t aligned → must pad before encryption
[^15]: Keys are revoked and current state should automatically shift towards old keys with aligned Key Refresh of Caches, and Records rotation
[^16]: `/actuator/metrics/cache.gets` `/actuator/metrics/cache.hit` `/actuator/metrics/cache.misses`
[^17]: [[High Scale Distributed System]]
[^18]: [[Idempotency]] [[Idempotent Consumer Pattern]]
[^19]: How was microfrontend architecture implemented
[^20]: What SWR is? and its pros and cons
[^21]: What is optimistic updates
