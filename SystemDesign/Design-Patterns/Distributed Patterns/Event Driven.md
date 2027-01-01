[[CQRS]]mponents communicate by producing and consuming events rather than calling each other directly.
# Core Idea
```
Traditional:  Service A → calls → Service B (tight coupling)
Event-Driven: Service A → emits event → [broker] → Service B consumes (decoupled)
```
- Producer doesn't know who consumes
- Consumer doesn't know who produced
- Broker holds events, handles delivery
# Key Components
```
[Producer]  →  [Event Broker]  →  [Consumer(s)]
               (Kafka/RabbitMQ)
```

| Component           | Role                                   |
| ------------------- | -------------------------------------- |
| **Producer**        | Creates and publishes event            |
| **Event / Message** | Immutable fact that something happened |
| **Broker**          | Stores, routes, delivers events        |
| **Consumer**        | Reacts to event, does its own work     |
| **Topic / Queue**   | Channel events flow through            |
# Event vs Command vs Query

| Type        | Meaning                   | Example          |
| ----------- | ------------------------- | ---------------- |
| **Event**   | Fact — something happened | `OrderPlaced`    |
| **Command** | Instruction — do this     | `PlaceOrder`     |
| **Query**   | Request for data          | `GetOrderStatus` |
Events are past tense. Consumers decide what to do with them.
# Two Core Models
## 1. Message Queue (Point-to-Point)
```
Producer → [Queue] → one Consumer
```
- One message, one consumer
- Consumer ACKs → message deleted
- Use: task distribution, job queues
- Tools: RabbitMQ, SQS, ActiveMQ
## 2. Pub/Sub (Publish-Subscribe)
```
Producer → [Topic] → Consumer A
                   → Consumer B
                   → Consumer C
```
- One message, many consumers
- Each consumer group gets its own copy
- Use: notifications, data pipelines, event fan-out
- Tools: Kafka, Google Pub/Sub, SNS
# Kafka Architecture (most common in backend)
```
[Producer]
    ↓
[Topic: order-events]
    ├── Partition 0  →  [Consumer Group A: Inventory Svc]
    ├── Partition 1  →  [Consumer Group A: Inventory Svc]
    └── Partition 2  →  [Consumer Group B: Notification Svc]
```
- Partitions = parallelism unit
- Consumer group = logical subscriber
- Offset = position in partition (consumers control their own)
- Messages retained for configured duration (not deleted on consume)
# Event Structure
```java
public record OrderPlacedEvent(
    String eventId,          // UUID — idempotency key
    String orderId,
    String customerId,
    BigDecimal amount,
    Instant occurredAt       // when it happened, not when published
) {}
```
- Always include `eventId` for deduplication
- Always use past tense naming
- Include `occurredAt` — processing time ≠ event time
# Producer (Spring Kafka)
```java
@Service
public class OrderService {

    private final KafkaTemplate<String, OrderPlacedEvent> kafka;

    public void placeOrder(Order order) {
        db.save(order);
        kafka.send("order-events", order.getId(), 
                   new OrderPlacedEvent(order));
        // key = orderId → same order always goes to same partition
    }
}
```
# Consumer (Spring Kafka)
```java
@KafkaListener(topics = "order-events", groupId = "inventory-svc")
public void handle(OrderPlacedEvent event) {
    if (processedEvents.contains(event.eventId())) return; // idempotency check
    
    inventory.reserve(event.orderId());
    processedEvents.add(event.eventId());
}
```
# Critical Concerns
## 1. Ordering
- Kafka guarantees order **per partition only**
- Use same partition key (e.g. `orderId`) for events that must be ordered
```java
kafka.send("order-events", order.getId(), event);
//                         ↑ partition key
```
## 2. Idempotency
Consumer may receive same event twice (retry, rebalance).
```java
// Check before processing
if (repo.existsByEventId(event.eventId())) return;
// process
// save eventId
```
## 3. At-Least-Once vs Exactly-Once

| Guarantee         | Meaning             | Risk                              |
| ----------------- | ------------------- | --------------------------------- |
| **At-most-once**  | No retry on failure | Data loss                         |
| **At-least-once** | Retry on failure    | Duplicate processing              |
| **Exactly-once**  | Kafka transactions  | High complexity, lower throughput |
Default in most systems = **at-least-once + idempotent consumer**.
## 4. Outbox Pattern (don't lose events)
-- reliably publish events without losing consistency between DB and Kafka
Problem:
- DB write succeeds but event publish fails → **data inconsistency**
- Dual write (DB + Kafka) is **not atomic**
Solution
- Write business data **and event into DB (outbox table) in same transaction**
- Separate process publishes events to Kafka

```
❌ db.save() succeeds → kafka.send() fails → event lost

✅ Outbox Pattern:
   db.save(order)
   db.save(outbox_event)   ← same transaction
   [Outbox poller] → reads outbox → publishes to Kafka → marks sent
```

```
[App TX]
  ├── orders table (insert)
  └── outbox table (insert)         ← atomic
         ↓
  [Poller / Debezium CDC]
         ↓
  [Kafka Topic]
```

```java
App  
→ Begin TX  
→ Write Order (business table)  
→ Write Event (outbox table)  
→ Commit TX ✅  
  
Outbox Poller / CDC  
→ Read outbox table  
→ Publish to Kafka  
→ Mark as processed
```
# Patterns Built on Event-Driven

|Pattern|What it does|
|---|---|
|**Saga**|Distributed transaction via events (choreography)|
|**CQRS**|Write model emits events → read model consumes and builds projections|
|**Event Sourcing**|Events ARE the source of truth, not current state|
|**Outbox**|Reliable event publishing via DB as intermediary|
# When to use / avoid

|Use|Avoid|
|---|---|
|Services need to react independently|You need synchronous response|
|Fan-out to multiple consumers|Simple CRUD with no side effects|
|Audit trail / event log needed|Team unfamiliar with async complexity|
|Decoupling services across teams|Strict ordering across partitions needed|
# Full Architecture

```
[Order Service]
      │ save order + outbox row (1 TX)
      ▼
[Outbox Poller / Debezium]
      │ publishes
      ▼
[Kafka: order-events topic]
      ├──────────────────────┐
      ▼                      ▼
[Inventory Svc]       [Notification Svc]
  reserves stock        sends email
      │
  emits: InventoryReserved
      │
      ▼
[Payment Svc]
  charges customer
```

> **Interview takeaway:** Event-driven decouples producers from consumers but introduces at-least-once delivery — always design consumers to be idempotent, use the outbox pattern to guarantee event publishing, and partition by a business key to preserve ordering where it matters.
