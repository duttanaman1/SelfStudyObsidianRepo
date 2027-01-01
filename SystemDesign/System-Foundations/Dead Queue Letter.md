**Dead Letter Queue (DLQ)** — queue where messages are moved after failing processing multiple times, instead of retrying forever

# **Why it exists**

- Prevents infinite retry loops → failing messages don’t block queue throughput
- Isolates bad messages → lets system continue processing valid ones
- Enables debugging → store failure context for later analysis

# **How message reaches DLQ**

- Consumer fails processing → exception / timeout
- Retry policy exhausted → max retry count hit
- Explicit rejection → consumer marks message as unprocessable

**Typical flow**

```java
Producer → Main Queue → Consumer
                      ↓ (fail)
                 Retry (N times)
                      ↓ (still fail)
                     DLQ
```

**Configuration (example: Apache Kafka)**

- No native DLQ → implemented using separate topic
- Consumer catches failure → publishes to `topic.DLQ`

```java
try {
    process(message);
} catch (Exception e) {
    kafkaTemplate.send("order.DLQ", message);
}
```

**Configuration (example: Amazon SQS)**

- Native DLQ support via redrive policy
- `maxReceiveCount` → after N receives, message moved to DLQ

# **What to store in DLQ**

- Original payload
- Error reason / stack trace
- Metadata → timestamp, retry count, partition, offset

# **How to handle DLQ messages**

- Fix + replay → reprocess after bug fix
- Manual inspection → data issue, schema mismatch
- Drop → if truly invalid

# **Common pitfalls**

- Blind replay → causes same failure loop again
- No monitoring → DLQ silently grows
- Missing context → debugging becomes hard

# **Interview angle**

- DLQ = reliability + fault isolation mechanism in async systems
- Always combine with retry strategy (exponential backoff + max retries)
- Critical in event-driven systems like Kafka, SQS, RabbitMQ
