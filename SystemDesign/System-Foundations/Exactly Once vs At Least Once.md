# What are these guarantees?
They describe **how many times a message or event may be processed** in the presence of failures, retries, and restarts.

> This is about **processing semantics**, not network delivery perfection.

# At-Least-Once
**Definition:** Every message is processed **one or more times**.

## How it works
- Producer sends message
- Consumer processes
- Ack happens **after** processing
- If failure occurs before ack → retry → duplicate

## Guarantees
- No message loss
- Duplicates possible

## Why it’s popular
- Simple
- Reliable under failures
- Scales well

## What you must handle
- **[[Idempotency]]**
- Deduplication
- Side-effect control[^1]

## Examples
- Most message queues
- HTTP retries
- Default Kafka consumers

# Exactly-Once
**Definition:** Each message’s **effects are applied once and only once**, even if the message is delivered multiple times.

> Note: The message may still be delivered multiple times — **effects are exactly once**.

## How it’s achieved (important)
Exactly-once is **never free**. It requires:
1. **Idempotent operations**
2. **Transactional boundaries**
3. **State + offset coupling**
4. **Atomic commit of side effects**

## Common techniques
- Database transactions (write + offset commit)
- Deduplication keys
- Kafka EOS (producer idempotence + transactions)
- Two-phase commit (rarely)

## Costs
- Higher latency
- Lower throughput
- Complex failure handling

## Examples
- Kafka Streams
- Financial processing pipelines
- Inventory / payments

**Interview line**

> “Exactly-once is about effects, not delivery.”

---

# At-Least-Once + Idempotency = Practically Exactly Once 💡
Most real systems do:

- At-least-once delivery
- Idempotent consumers

Result:
- Same observable effect as exactly-once
- Much simpler and scalable

# Comparison table

| Dimension        | At-Least-Once  | Exactly-Once        |
| ---------------- | -------------- | ------------------- |
| Message loss     | ❌ No           | ❌ No                |
| Duplicates       | ✅ Possible     | ❌ No (effects)      |
| Complexity       | Low            | High                |
| Latency          | Low            | Higher              |
| Throughput       | High           | Lower               |
| Failure handling | Simple retries | Coordinated commits |

# Where each makes sense

## Use At-Least-Once when:
- System is large-scale
- Side effects can be idempotent
- Throughput matters

## Use Exactly-Once when:
- Side effects are irreversible
- Money / inventory / compliance
- Duplicate effects are unacceptable

---

# Real-world mapping

|System|Guarantee|
|---|---|
|Kafka (default)|At-least-once|
|Kafka EOS|Exactly-once semantics|
|SQS standard|At-least-once|
|SQS FIFO|Exactly-once (dedup window)|
|HTTP APIs|At-least-once (retries)|

# Interview closer 🎯

> _“At-least-once is the default because failures are common; exactly-once is an optimization you pay for when duplicates are more expensive than coordination.”_

[^1]: **Side-effect control** is the mechanism that ensures duplicate executions do not cause duplicate real-world effects**, such as double payment, double order creation, or double email sending. It usually involves making operations idempotent, tracking processed message IDs, or using transactional guarantees so that even if a message is processed multiple times, the external outcome happens only once.

	- Prevent duplicate real-world effects
	- Required in at-least-once delivery
	- Achieved via idempotency
	- Use unique request/message IDs
	- Deduplication store or processed-event table
	- Conditional writes (UPSERT, unique constraints)
	- Transactional boundaries
