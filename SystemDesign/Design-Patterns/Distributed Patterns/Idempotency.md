Same operation executed multiple times → same final state, no unintended side effects
# **Idempotent Consumer**
Consumes duplicate messages safely → ensures _exactly-once effect_ over _at-least-once delivery_

- Problem: Message brokers (e.g., Apache Kafka) → retries, replays → duplicates possible
- Key Idea: Track processed message IDs → ignore duplicates
- Approaches
    - **Dedup Store** → store `messageId` in DB/cache → reject if exists
    - **Natural Idempotency** → overwrite state (e.g., UPSERT instead of INSERT)
    - **Versioning** → apply only if version is newer
- DB Strategy
    - Unique constraint on `message_id` → duplicate insert fails safely

```java
if(processedMessageRepo.exists(messageId)) return;
process();
processedMessageRepo.save(messageId);
```

- Trade-off
    Storage overhead vs correctness

# **Retry Interactions**
Retrying failed operations without breaking consistency

- Problem
    Network timeouts → client retries → duplicate execution risk
- Safe Retry Rule
    Operation must be idempotent before retrying
- Patterns
    - **Exponential Backoff** → avoid retry storms
    - **Retry with Idempotency Key** → same request tracked
    - **[[Circuit Breaker]]** (e.g., [[Resilience4j]]) → stop retries during failure spikes
- Anti-pattern
    - Retrying non-idempotent operations (e.g., multiple payments)

# **API Idempotency**
Client can safely retry API calls without duplicating side effects

- HTTP Semantics
    Idempotent → GET, PUT, DELETE
    Non-idempotent → POST (needs handling)
- Idempotency Key
    Client sends unique key per logical request

POST /payments
Idempotency-Key: abc123

- Server Handling
    Store key + response
    If same key → return cached response
- Storage Options
    DB table (`key`, `response`, `status`)
    Cache (e.g., Redis) with TTL
- Flow
    New key → process + store result
    Duplicate key → return stored result
- Critical Use Cases
    Payments, order creation, financial transactions
- Edge Cases
    Key collision → enforce uniqueness (UUID)
    Partial failure → store intermediate state carefully

# **Interview Punchlines**

- Idempotency ≠ no execution → it allows multiple executions but same outcome
- Required for **[[Distributed Systems|distributed systems]] + retries + eventual consistency**
- Achieved via **keys, deduplication, constraints, or overwrite semantics**
