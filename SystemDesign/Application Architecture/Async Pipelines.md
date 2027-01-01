An **Async Pipeline** is a [[System Design|system design]] pattern where processing is split into stages connected through asynchronous messaging instead of direct synchronous calls.

`Service A → publishes event → Queue → Service B → publishes → Queue → Service C`

# 2️⃣ Why Async Pipelines?
 Decouple producers and consumers in time, load, and failure domains.

## Benefits
- **Scalability** – consumers scale independently.
- **Fault isolation** – failures don’t cascade immediately.
- **Throughput optimization** – batching + parallelism.
- **Resilience** – retries + DLQ.
- **Loose coupling** – services evolve independently.

## Tradeoff
- Eventual consistency
- Operational complexity
- Harder debugging

---

# 3️⃣ Core Components

## 1. Producer
Publishes event/message instead of calling directly.

## 2. Message Broker
Middleware that stores and routes messages.
Examples: Kafka, RabbitMQ, SQS.

**Message Broker (Definition):** A system that buffers and distributes messages between producers and consumers asynchronously.

## 3. Consumer
Processes messages independently.

## 4. DLQ (Dead Letter Queue)
Stores failed messages after retry exhaustion.

**DLQ:** A queue for messages that repeatedly fail processing.

---

# 4️⃣ Async vs Sync (Interview Table)

|Aspect|Sync|Async Pipeline|
|---|---|---|
|Coupling|Tight|Loose|
|Latency|Low (immediate)|Higher (eventual)|
|Resilience|Low|High|
|Complexity|Low|High|
|Consistency|Strong|Often Eventual|

---

# 5️⃣ Delivery Semantics (Very Important)

## At-most-once
Message may be lost but never duplicated.

## At-least-once
Message is retried → duplicates possible.

## Exactly-once
Processed once logically (achieved via [[Idempotency|idempotency]] + transactional writes).

👉 In real systems, “exactly once” = at-least-once + idempotent consumer.

---

# 6️⃣ Ordering
**Ordering guarantee:** Whether messages are processed in the same order they were produced.

- Kafka → ordered per partition
- Global ordering → expensive and limits scalability
- Usually enforce ordering per key (e.g., userId)

Tradeoff: Ordering reduces parallelism.

# 7️⃣ Backpressure
**Backpressure:** Mechanism to slow producers when consumers can’t keep up.

- Queue buffering: Temporarily storing messages in a broker to absorb traffic spikes when consumers are slower than producers.
- [[Rate limiting]]: Controlling the number of requests/messages processed per unit time to prevent overload.
- Consumer scaling: Increasing or decreasing the number of consumer instances to match incoming workload.
- Partition-based scaling

Without backpressure → system overload.

# 8️⃣ Retry Strategies

- Immediate retry: Reprocessing a failed message instantly without delay.
- Exponential backoff: Retrying with progressively increasing wait times to reduce system stress.
- Retry with jitter: Adding randomness to retry delays to prevent synchronized retry storms.
- DLQ after N attempts: Moving a message to a Dead Letter Queue after a fixed number of failed retries

# 9️⃣ Idempotency Patterns
- Idempotency keys (store processed IDs)
- Upserts instead of inserts
- Version-based writes
- Unique constraints in DB
Common pattern:

`If messageId exists → skip Else → process + mark processed`

---

# 🔟 Transactional Patterns (Very High Value)

## 1. Outbox Pattern
Write DB + event in same transaction.
**Outbox Pattern:** Store events in DB table within same transaction and publish asynchronously to avoid dual-write problem.

Prevents:
- DB commit success but event lost
- Event published but DB rollback

## 2. Saga Pattern
**Saga:** Distributed transaction pattern using a sequence of local transactions with compensating actions.

Two types:
- Orchestration (central coordinator)
- Choreography (event-driven)

# 1️⃣1️⃣ Throughput & Scaling

- Increase partitions
- Increase consumer group instances
- Batch processing
- Parallel processing per partition

**Partition:** Logical subdivision of a topic to enable parallelism.

Tradeoff:
More partitions → better parallelism but more coordination overhead.

---

# 1️⃣2️⃣ Observability (Often Asked)

- Correlation IDs: Unique identifiers attached to requests/events to trace them across services.
- [[Distributed Tracing|Distributed tracing]]: Tracking a request’s journey across multiple services to measure latency and failures.
- Structured logging: - Logging in machine-readable formats (e.g., JSON) for easier querying and analysis.
- Lag monitoring: Measuring the delay between message production and consumption to detect bottlenecks.
- DLQ alerting: Triggering alerts when messages accumulate in the Dead Letter Queue indicating repeated failures.

**Consumer Lag:** Difference between latest message offset and consumer offset.

High lag = system falling behind.

---

# 1️⃣3️⃣ Common Interview Scenarios

## Scenario 1: Payment Processing
- Order created → Event → Payment service → Inventory → Notification
- Requires [[Idempotency|idempotency]] + ordering per orderId
## Scenario 2: Email Sending
- Low priority, async ideal
## Scenario 3: Analytics / Logging
- Fire-and-forget pipeline

# Where Async Pipelines Fit (Architecture Context)

| Application Type | Use Async?       |
| ---------------- | ---------------- |
| OLTP             | For side effects |
| Near Real-Time   | Yes              |
| High-QPS backend | Yes              |
| Analytics        | Strong yes       |
| User login auth  | No (needs sync)  |

---

# Design Deep-Dive Questions (High Probability)
## ❓ How do you handle duplicate events?
→ Idempotency key + DB constraint.
## ❓ How do you guarantee ordering?
→ Partition by business key.
## ❓ How do you avoid dual write problem?
→ Outbox pattern.
## ❓ How do you scale consumers?
→ Consumer groups + partition increase.
## ❓ What happens if consumer crashes?
→ Offset not committed → message reprocessed.
## ❓ How do you debug async system?
→ Correlation ID + tracing + lag metrics.

# Senior-Level Insight (Very Important)

Async pipelines are not about messaging.
They are about:

- **Failure isolation**
- **Throughput optimization**
- **Load leveling**
- **Decoupling write path from processing path**
