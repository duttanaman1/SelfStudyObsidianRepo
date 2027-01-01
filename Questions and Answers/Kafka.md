---
tags:
  - linker-exclude
---
# 1. What are Topic, Partition, Offset, and Consumer Group in Kafka?

Topic:

- Logical stream/category of events

Partition:

- Physical split of topic for parallelism
- Each partition is an ordered log

Offset:

- Unique position of record within a partition

Consumer Group:

- Group of consumers sharing work
- Each partition assigned to only one consumer in group

Senior insight:
Partition = unit of parallelism; offset = unit of ordering and replay.

# 2. How does partitioning affect scalability and ordering?

- More partitions → higher parallelism
- Ordering guaranteed only within a partition

producer.send(new ProducerRecord<>("topic", key, value));

Same key → same partition → ordering preserved.

Senior insight:
Choose partition key carefully—affects both load distribution and ordering guarantees.

# 3. What are producer acks settings and their trade-offs?

acks=0:

- Fire and forget
- No guarantee

acks=1:

- Leader acknowledges
- Risk of data loss

acks=all:

- All replicas acknowledge
- Strong durability

Senior insight:
acks=all + replication factor ≥ 3 is standard for production.

# 4. What is an idempotent producer?

Ensures no duplicate messages on retries.

enable.idempotence=true

Guarantees:

- Exactly-once per partition (no duplicates)

Senior insight:
Idempotence is default in modern Kafka—always keep it enabled.

# 5. What is Kafka transactional API?

Allows atomic writes across:

- Multiple partitions
- Kafka topics

producer.beginTransaction();
producer.send(...);
producer.commitTransaction();

Senior insight:
Used for end-to-end exactly-once processing (producer + consumer coordination).

# 6. What are consumer delivery semantics?

At-most-once:

- No duplicates
- Possible data loss

At-least-once:

- No data loss
- Possible duplicates

Exactly-once:

- No loss, no duplicates (with transactional support)

Senior insight:
Most systems use at-least-once + idempotent processing.

# 7. How does at-least-once processing work?

Flow:

1. Read message
2. Process
3. Commit offset

If crash before commit → message reprocessed

Senior insight:
Processing must be idempotent to handle duplicates.

# 8. What is manual offset commit and why use it?

Gives control over when offsets are committed.

consumer.commitSync();

Use cases:

- Commit only after successful processing

Senior insight:
Auto-commit can lead to data loss or duplication.

# 9. What is the difference between commitSync and commitAsync?

commitSync:

- Blocking
- Reliable

commitAsync:

- Non-blocking
- Faster but may lose commit on failure

Senior insight:
Use async for throughput, sync for critical checkpoints.

# 10. What is consumer rebalancing?

When partitions are reassigned due to:

- Consumer join/leave
- Failure

Impact:

- Temporary pause in consumption

Senior insight:
Frequent rebalances hurt performance.

# 11. What is CooperativeStickyAssignor?

Improved partition assignment strategy.

- Minimizes partition movement
- Supports incremental rebalancing

Senior insight:
Reduces downtime during rebalances—preferred over eager strategies.

# 12. What are compacted topics?

Log compaction retains only latest value per key.

cleanup.policy=compact

Use cases:

- User profile updates
- Configuration storage

Senior insight:
Compacted topics act like distributed key-value store.

# 13. What is the Dead Letter Queue (DLQ) pattern?

Failed messages are sent to a separate topic.

Flow:

- Processing fails → send to DLQ
- Later analysis/reprocessing

Senior insight:
Prevents blocking main pipeline due to bad messages.

# 14. When should you use DLQ?

- Irrecoverable errors
- Data validation failures

Avoid for:

- Temporary failures (use retry instead)

Senior insight:
DLQ is for isolation, not retry.

# 15. What is Kafka Streams?

Library for stream processing on Kafka.

Features:

- Stateful processing
- Windowing
- Exactly-once support

stream.mapValues(v -> transform(v));

Senior insight:
Streams = processing layer, not just messaging.

# 16. How is Kafka Streams different from Consumer API?

Consumer API:

- Low-level
- Manual control

Kafka Streams:

- High-level DSL
- Built-in state management

Senior insight:
Streams reduces boilerplate but adds abstraction.

# 17. What is offset lag and why does it matter?

Lag:

- Difference between latest offset and consumed offset

Indicates:

- Consumer delay

Senior insight:
High lag = bottleneck in processing.

# 18. How do you scale Kafka consumers?

- Increase partitions
- Add more consumers in group

Constraint:

- Consumers ≤ partitions for full utilization

Senior insight:
Partitions define maximum parallelism.

# 19. What are common Kafka pitfalls?

- Too few partitions
- Large messages
- Ignoring idempotency
- Frequent rebalances

Senior insight:
Kafka is simple conceptually but tricky operationally.

# 20. What are best practices for Kafka design?

- Use proper partition keys
- Enable idempotence
- Monitor lag
- Handle retries + DLQ
- Tune batch sizes and linger.ms

Senior insight:
Kafka systems fail due to poor data modeling and error handling, not infrastructure.
