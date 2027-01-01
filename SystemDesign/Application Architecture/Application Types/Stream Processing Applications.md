_Core idea → continuous, real-time processing of unbounded data streams with low latency + stateful computation_
# **Where it fits (mental model)**
- **Batch** → bounded, high latency, reprocess-friendly
- **Stream** → _unbounded, event-by-event, near real-time decisions_
- Hybrid → _Lambda / Kappa architectures_
# **Core Characteristics**
- **Unbounded data** → no “end”, needs windowing to make sense
- **Low latency** → ms–seconds processing, not hours
- **Stateful processing** → maintain aggregates across events
- **Event-time aware** → _not processing time_ → handles late data
- **Fault-tolerant** → replay + checkpointing
# **Architecture / Flow**
```java
Producers → Kafka (partitioned log) → Stream Processor → Sink (DB / Cache / API)
                          ↓
                    State Store (RocksDB / in-memory)
                          ↓
                    Checkpoints (S3 / HDFS)
```

- **[[SystemDesign/Kafka]]** → durable, replayable event log
- **Processor (Flink / [[SystemDesign/Kafka]] Streams / Spark Streaming)**
    - consumes → transforms → aggregates → emits
- **State store** → local state for fast reads
- **Checkpointing** → recovery from failures

# **Key Processing Patterns**
## **1. Stateless**
- Each event independent → _map, filter_
- Simple, horizontally scalable
```java
stream.filter(e -> e.amount > 1000)
      .map(e -> transform(e));
```
## **2. Stateful**
- Maintain context → counts, joins, aggregations
- Needs **state store + checkpointing**
```java
KTable<String, Long> counts =
  stream.groupByKey()
        .count();
```

- _Edge case_ → state size grows → needs compaction / TTL
## **3. Windowing**
- Convert infinite stream → finite chunks

Types:
- **Tumbling** → fixed, non-overlapping
- **Sliding** → overlapping windows
- **Session** → based on inactivity gaps

Events → [10:00–10:05] [10:05–10:10] → Aggregates
- _Late events_ → handled via **watermarks**
## **4. Stream Joins**
- **Stream–Stream** → requires window (otherwise infinite state)
- **Stream–Table** → enrich events (common pattern)

```java
stream.join(table, (event, ref) -> enrich(event, ref));
```
- _Trade-off_ → correctness vs latency (waiting for late data)

# **Delivery Semantics**

|Type|Meaning|Trade-off|
|---|---|---|
|**At-most-once**|no retries|data loss possible|
|**At-least-once**|retries allowed|duplicates|
|**Exactly-once**|no loss, no duplicates|_complex, slower_|
- Achieved via **[[Idempotency|idempotency]] + transactions + offset management**
# **Failure Handling**
- **Checkpoint restore** → resume from last consistent state
- **Replay from Kafka** → rebuild state
- **Backpressure** → slow consumer → upstream throttling
- **Poison messages** → send to DLQ

`Consumer → Processing ❌ → Retry → DLQ → Manual / Async Fix`

# Real-world Applications

- **Fraud detection** → real-time anomaly scoring
- **Real-time analytics** → dashboards (clickstreams, metrics)
- **Recommendation systems** → live personalization
- **Monitoring/alerting** → logs → alerts
- **Financial systems** → transaction processing

# **Trade-offs / Challenges**
- **State management** → large state → memory/disk pressure
- **Out-of-order events** → correctness complexity
- **Exactly-once** → expensive coordination
- **Debugging** → harder than batch (no fixed dataset)
- **Schema evolution** → breaking changes in streams
# **When to Use**
- Need **real-time decisions (< seconds)**
- Data is **continuous + high volume**
- Business impact of latency is high (fraud, trading, alerts)
# Avoid when:
- Can tolerate batch delay → simpler + cheaper
- Complex joins across large datasets → batch easier

# **Interview Hooks**
- “Handled late events using **event-time + watermarks** to avoid incorrect aggregates”
- “Used **stateful processing with RocksDB + checkpointing** for fault tolerance”
- “Designed **idempotent consumers** to achieve effectively exactly-once semantics”
- “Mitigated backpressure using **consumer lag monitoring + scaling partitions**”
