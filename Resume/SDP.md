---
tags:
  - linker-exclude
---
Sensitive Data Platform
Green Field Project, Near Real Time Application

The value that SDP application is providing
- Centralized and Consistent protection (encryption) of Sensitive data and [[PII]] data
- Offloading of crypto overhead for many internal services, thus reducing the resource load from Client Services.
- Reduced duplication of efforts in protecting the same data, thus reducing cumulative resources required to maintain data protection across Mastercard.
- Reduced proliferation of plain text sensitive data. Decreasing how often sensitive information appears or spreads in an unprotected (readable) form. Sensitive Data can be saved in database, displayed in the logs, etc.
- Centralized tokenization allows other protected services to communicate across services.
- Encryption Key Upgrade happens annually or half annually. Client Services that has billions of records in there data warehouse need the data to be updated. This is a huge burden on the client team. SDP application handles that.
- Reducing load on CaaS APIs by using SDP application. SDP application would use SGX machine that uses [[Enclave|enclave]] based crypto based mechanism to encrypt/decrypt data. Computation or resource utilization for Encryption/Decryption is done by SDP application because of Enlave based crypto mechanism. (Extra layer of protection)
- SDP is near real time application, so other real time applications can use SDP and not have reduced latency while generating tokens for PII data.

# Non functional Requirements:
## Strict Data Consistency and zero data Loss
In order to support the ability to use persistent tokens as a mechanism for matching and ensure that a token can always be exchanged for sensitive data, it is critical that only a single token ever be generated for a given piece of sensitive data and those token cannot be lost.
## High Availability
The Producer services of SDP applications are mostly analytical data processing services. They require ability to tokenize/detokenize data on demand. Ability should approach 100% with a minimum of 99.99% per modernized region.
## Performance
SDP application estimates to process (tokenize/detokenize) 50k data elements per second, making low latency and high throughput critical.
## Scale
SDP should support horizontal scaling of all components within a region.

# Threat Model Analysis
- SDP applies centralized tokenization and encryption ensuring all PII protection follows consistent PCI-v4 aligned practices.
- Sensitive data never persists in plaintext
- SGX-enabled secure enclaves isolates encryption keys so they cannot be accessed directly by application or OS, drastically reducing runtime misuse risks.
- Consistent key management with centralized crypto service.
- [[Database/Cassandra]]-based token storage is high consistency (LWT & Paxos Protocols) ensuring tokens cannot collide or be inconsistently written.
- Hashicorp Vault Managment
- [[mTLS]] secured communication
- AES-ECB 128 bits Encryption and AES-GCM 256 bits+HMAC Encryption, string cryptographic algorithm
- Credential Rotations
- Parameterized Queries
- [[JWT]] Authentication
- Client Certificate Revocation (Not achieved)
- Key Revocation (Achieved through Key Rotation).
# Regional Design
SDP will adopt isolated region approach.
Implications:
- Unique and dedicated encryption keys will be utilized across each region.
- The same data will be encrypted differently across each region
- The same data will have different tokens across regions.
Why
- Simplicity - Strict data replication is hard and the implication of failed replication are disastrous eg. Multiple tokens generated for same data.
- Performance - Maintaining strict consistency across region is slow
- Data Sovereignty supportAlignements with data sovereignity/on-soil regulations

# 3AZ Cassandra DB pattern
Principles
- The database must provide eventual consistency and maximum availability
- By default, a replication factor (RF) of 3 and a Consistency level (CL) or 3 configured across all AZs. If any AZ failure, CL will be programmatically lowered to 2
- DBaaS (Database as a Service) deployment Model.
- Using Medusa: Cassandra backup & Reaper: Cassandra Repair.
- No Batch process is used because each DB call will have different partition areas. Batching in Cassandra is only to ensure atomicity. For high-throughput ingestion we usually use **asynchronous parallel writes instead of large batches**

## Why choose Cassandra
- Cassandra is designed for write-heavy workloads and can handle millions of writes per seconds across distributed nodes.
- Horizontal Scalability: Easy scale by adding more nodes without downtime
- Tunable Consistency: Depends upon Quorum, Consistency Level, etc
- High Availability: Cassandra is AP in the [[CAP Theorem]]
- Fault Tolerance: No single point of failure

## Why Not PostgresSQL
- Vertical scaling bottleneck
- Single primary write node: All writes go to the primary node → becomes a **write bottleneck under heavy load**.
- **Replication lag for high write volume**: Replicas use **WAL log**. With very high write frequency, replicas may **lag behind the primary**
- Harder horizontal sharding: [[Database/PostgreSQL]] sharding requires **manual partitioning**, Cassandra automatically distributes data across nodes using **consistent hashing**.
- Failover is not instant: When the primary fails, **replica promotion is required**. This introduces **downtime or failover delay**, whereas Cassandra nodes automatically take over.
- Write throughput limits: PostgreSQL enforces **ACID transactions, locks, WAL durability**, which slows extreme write rates.
- Not designed for multi-datacenter active-active writes: PostgreSQL replication is typically **active-passive**.
# Resiliency
Recovery Time Objective: Targeting RTO 0 within a modernized region. Service availability will be determined on the availability of 3 AZ which is targeted to be 99.99%. Any regional-level outage would result in SDP outage for that region
Recovery Point Objective: Right now it is 1 day because of daily cassandra backups. Token recovery is in progress.

## Retry
Evolved from Spring AOP based retries to inline retries applicable only on some defined exceptions.
## Graceful Degradation
On application stop, tomcat server will stop taking the new REST API calls, and application will compute all its current process before shutting down completely, hence preventing inconsistency or partial states.
## Health Checks
Health indicator is extended to supply health check on Database, and other integrated tools.
## Race Conditions Scenarios
Manually added a condition check on saving on 2 databases.

# JVM Caffeine Cache
- SDP uses local JVM Caffeine Cache because it avoids the consistency risks, latency overhead, and operational complexity of distributed cache, while aligning with strict correctness, high-throughput, and low-latency requirements.
- SDP runs on SGX VMs, each instance is isolated and stateful. Local JVM Caffeine cache fits with VM-based persistent enclave model
- SDP requires low latency, local JVM Caffeine cache favors this.
# Key Management
- Key Refresh: Expiry after Write (Synchronous) + Refresh after Write (Asynchronous)
- Key Rotation: Worker+Sweeper process
- Key Revocation: Application restart + new Keys upload + Key Rotation
- Key Deletion: Expired/revoked Keys are auto deleted after successful key rotation

# My Work
- Implemented application process (tokenization/detokenization) along with DB operations with CompletableFutures and ThreadPoolTaskExecutor to achieve concurrent execution(MultiThreading+asynchronous operation). The ThreadPoolTaskExecutor is configured with proper Queue Capacity, keepAlive sessions, & timeouts to prevent execution to be blocking. Future enhancement is to fail all the future executions before completion if a blocking error found (DB not available Exceptions)
- Implemented a BlockingQueue to handle process like last detokenization timestamp update, to futher improve on latency on main process of detokenize.
- Used NavigableMap<> datastructure for key cache, so as to make use of floorEntry or CeilingEntry of keys based on start Date.
- ECB 128 bits encryption, GCM+HMAC 256 bits encryption, numeric data compression, modified custom Signature based PKCS padding on data for addition check.
- Global, client, API level rate limiting (Token bucket, Greedy, Bucket4j).
- [[Virtual Threads]] adoption. rate limiting as backpressure mechanism but not sufficient. RPS of virtual threads good but error rate is also high hence not adopted but on POC phase.
- Caffeine Cache: Refresh after Write (asychnorous) + Expiry after write (Synchronous).
- Inline retry mechanism.
- Health Actuactors, Micrometer based monitoring exposed to Dynatrace for monitoring.

![[SDP.excalidraw]]
