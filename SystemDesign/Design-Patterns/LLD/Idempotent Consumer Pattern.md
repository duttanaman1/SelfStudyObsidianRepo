**Idempotent Consumer Pattern**
Ensures message processing produces the same result even if the same message is consumed multiple times

---

**Why it exists**

- Message brokers (e.g., Apache Kafka, RabbitMQ) → _at-least-once delivery_ → duplicates are expected
- Without idempotency → duplicate side effects (double payment, duplicate orders)

---

**Core Idea**
Process each message **once logically**, even if received multiple times

---

**How it works**

- Each message carries a **unique identifier** (`messageId`, `eventId`)
- Consumer checks if already processed
- If yes → skip
- If no → process + mark as processed

if (processedRepo.exists(messageId)) return;

processBusinessLogic();

processedRepo.save(messageId);

---

**Implementation Strategies**

- **Deduplication Table**
    - Store `messageId` in DB
    - Unique constraint → prevents duplicate processing
- **Idempotent Writes (Natural Idempotency)**
    - Use UPSERT instead of INSERT
    - Overwrite state instead of incrementing

INSERT INTO orders(id, status)
VALUES(1, 'CREATED')
ON CONFLICT (id) DO UPDATE SET status='CREATED';

- **Versioning / Event Ordering**
    - Apply update only if event version is newer
- **Cache-based Dedup**
    - Use Redis for fast lookup with TTL

---

**Processing Flow**

1. Receive message
2. Check `messageId` in dedup store
3. If exists → ignore
4. Else → process + persist result + store `messageId`

---

**Exactly-once vs Idempotency**

- Exactly-once delivery → hard, expensive
- Idempotent consumer → practical alternative → ensures _exactly-once effect_

---

**Failure Scenarios**

- Crash after processing but before saving `messageId` → duplicate processing risk
    - Fix → **atomic transaction** (process + save id together)
- Out-of-order messages
    - Fix → version check / timestamp validation

---

**Best Practices**

- Keep `messageId` globally unique (UUID)
- Use DB unique constraints for strong guarantee
- Make business logic idempotent wherever possible
- Combine with retry + backoff

---

**Interview Punchlines**

- “Handles duplicates at consumer side, not broker side”
- “Guarantees exactly-once effect over at-least-once delivery”
- “Implemented via dedup store, idempotent writes, or versioning”
