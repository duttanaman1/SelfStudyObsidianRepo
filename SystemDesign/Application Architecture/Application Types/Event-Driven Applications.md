Decouple producers and consumers via events; state changes are propagated asynchronously
# Key bullets (why/how)
- Producer emits event (state change) → does not wait for consumer → reduces coupling and latency on write path
- Event = immutable fact; includes payload + metadata (eventId, timestamp, version) → enables replay/debugging
- Consumers subscribe and react → multiple independent side-effects from same event
- Broker (e.g., Apache Kafka, RabbitMQ) handles delivery, buffering, ordering (partition-level)
- Backpressure handled via partitions/queues → consumer lag visible → scalable consumption
- Schema evolution via versioning (backward/forward compatibility) → avoids breaking consumers

# Architecture / flow (compact)
- Producer → Topic/Exchange → Partition/Queue → Consumer Group
- Ordering guarantee only within partition → key-based partitioning needed for consistency
- At-least-once default → duplicates possible → consumers must be idempotent
- Exactly-once requires coordination (idempotent producer + transactional writes + offset commit) → higher latency
- Event sourcing variant: state reconstructed by replaying events → write is append-only

```java
@KafkaListener(topics = "orders", groupId = "billing")
public void consume(OrderCreatedEvent e) {
    if(processed(e.getId())) return; // idempotency check
    processPayment(e);
    markProcessed(e.getId());
}
```

## Pros
- Independent scaling of producers/consumers → isolates load spikes
- Failure isolation → consumer failure doesn’t block producer
- Natural audit log → replay enables recovery/debugging
- Extensible → new consumers added without touching producer
## Cons
- Eventual consistency → read-after-write not guaranteed across services
- Debugging harder → flow spans multiple async components
- Duplicate/out-of-order events → requires [[Idempotency|idempotency]] + ordering strategy
- Schema evolution management required → tight discipline needed
## When to use
- High write throughput systems → avoid synchronous chaining
- Multiple downstream reactions (notifications, analytics, billing)
- Loose coupling across [[Microservices|microservices]]
- Auditability or replay requirement
## When to avoid
- Strong consistency required across services (e.g., financial double-spend without safeguards)
- Low latency synchronous workflows where chaining cost is minimal
- Simple CRUD systems with single DB → added complexity not justified
# Pitfalls (interview focus)
- Missing idempotency → duplicates cause incorrect state (double charge, duplicate email)
- Wrong partition key → breaks ordering guarantees (e.g., same user across partitions)
- Unbounded retries → poison messages block consumption → use Dead Letter Queue[^1]
- Consumer lag ignored → stale processing under load
- Large payload events → broker memory/throughput issues → use event + reference pattern
- Tight coupling via event schema → changes break consumers → enforce versioning strategy
- Exactly-once misunderstanding → requires end-to-end guarantee, not just broker config

[^1]: DLQ (Dead Letter Queue)
	Separate queue/topic where **unprocessible messages are moved after retry limit is exhausted**

	Key bullets (why/how)

	- Consumer fails to process message → retry N times → still fails → send to DLQ instead of blocking main flow
	- Prevents **poison message** (always failing event) from stopping entire partition/queue
	- Keeps main stream moving while isolating bad data for later inspection
	- DLQ message usually contains: original payload + error reason + retry count + timestamp
	
	Architecture / flow (compact)

	- Main Topic → Consumer → Retry (with backoff) → Failure → DLQ Topic
	- DLQ is consumed separately (manual fix / reprocess pipeline)
	- In Apache Kafka → DLQ = another topic
	- In RabbitMQ → DLQ via dead-letter exchange (DLX)
