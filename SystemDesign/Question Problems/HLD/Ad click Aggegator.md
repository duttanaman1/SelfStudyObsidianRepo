# Functional Requirements
1. Users can click on an ad and be redirected to the advertiser's website
2. Advertisers can query ad click metrics over time with a minimum granularity of 1 minute

**Below the line (out of scope):**
- Ad targeting
- Ad serving
- Cross device tracking
- Integration with offline marketing channels

# Non Functional Requirements
10M active ads and a peak of 10k clicks per second-> 100M clicks per day.
1. Scalable to support a peak of 10k clicks per second
2. Low latency analytics queries for advertisers (sub-second response time)
3. Fault tolerant and accurate data collection. We should not lose any click data.
4. As realtime as possible. Advertisers should be able to query data as soon as possible after the click.
5. Idempotent click tracking. We should not count the same click multiple times.

**Below the line (out of scope):**
- Fraud or spam detection
- Demographic and geo profiling of users
- Conversion tracking
# Core Entities
## System Interface
1. **Input**: Ad click data from users.
2. **Output**: Ad click metrics for advertisers.
## Data Flow
1. User clicks on an ad on a website.
2. The click is tracked and stored in the system.
3. The user is redirected to the advertiser's website.
4. Advertisers query the system for aggregated click metrics.

# High Level Design
## 1) Users can click on ads and be redirected to the target
**Ad Placement Service** is responsible for placing ads on the website and associating them with the correct redirect URL.
![[Pasted image 20260425231351.png]]

### Handle Redirect using a Redirect URL
Challenges:
- users could go to an advertiser's website without us knowing about it. This could lead to discrepancies in our click data and make it harder for advertisers to track the performance of their ads.
- users could grab the url off of the page and navigate to it directly, bypassing our click tracking entirely.
### Handle Redirect using a Server Side Redirect
user click on the ad, which will then send a request to our server. Our server can then track the click and respond with a redirect to the advertiser's website via a 302 (redirect) status code. This way, we can ensure that we track every click and provide a consistent experience for users and advertisers.

This approach also allows us to append additional tracking parameters to the URL, which can help the advertiser track the source of the click

Challenges: added complexity and ensure system can handle the additional load and respond quickly to the user's request.
## 2) Advertisers can query ad click metrics over time at 1 minute intervals
### Separate Analytics Database with Batch Processing
When a click comes in, we will store the raw event in our event database. Then, in batches, we can process the raw events and aggregate them into a separate database that is special optimized for querying.

When an advertiser wants to query metrics, we simply query this analytics database for the metrics that they need. This allows us to provide low latency queries since we did the expensive aggregation work in advance.

we'll need an event database that is optimized for lots of writes, so [[Database/Cassandra]].

In order to do the batch processing, we can use a tool like [Apache Spark](https://spark.apache.org/). Spark is a distributed computing engine that is optimized for these types of workflows and can handle the large volume of data that we will be processing.

> You might wonder why we're not using a [time series database](https://www.hellointerview.com/learn/system-design/deep-dives/time-series-databases) (TSDB) like InfluxDB or TimescaleDB here. TSDBs are great when your primary access pattern is "give me the values of metric X over time range Y" with relatively low cardinality. Our system has millions of ad IDs, and advertisers will eventually want to slice data by multiple dimensions (device type, geography, campaign, etc.). OLAP databases handle this high-cardinality, multi-dimensional querying much better. That said, if your interviewer's requirements are truly limited to simple time-range queries over a single metric, a TSDB is a perfectly reasonable choice to propose. Just be ready to discuss the trade-offs.

![[Pasted image 20260425232916.png]]
1. The ad click is sent to the click processor service.
2. The click processor service writes the event to our event store.
3. Every N minutes, a cron job kicks off a spark job that reads the events from the event store and aggregates them.
4. The aggregated data is stored in an OLAP database for querying.
5. Advertisers can query the OLAP database to get metrics on their ads.

**Challenges**
-  Batched processing job introduces a significant delay in the data pipeline. Advertisers will always be querying data that is at a couple minutes old
- If we get a sudden burst of clicks, the event store could see write pressure, and the next batch job has to process a much larger window of data, potentially causing it to run longer than the batch interval itself.
### Real time Analytics with Stream Processing
To address the latency and scalability issues, a stream for real-time processing. This system allows us to process events as they come in, rather than waiting for a batch job to run.
When a click comes in our click processing service will immediately write the event to a stream like [Kafka](https://kafka.apache.org/) or [Kinesis](https://aws.amazon.com/kinesis/). We then need a stream processor like [Flink](https://flink.apache.org/) or [Spark Streaming](https://spark.apache.org/streaming/) to read the events from the stream and aggregate them in real-time.
![[Pasted image 20260425233845.png]]
1. The click processor service writes the event to a stream like Kafka or Kinesis.
2. A stream processor like Flink or Spark Streaming reads the events from the stream and aggregates them in real-time.
3. The aggregated data is stored in our OLAP database for querying.
4. Advertisers can query the OLAP database to get metrics on their ads in near real-time.

# Deep Dive
## 1) How can we scale to support 10k clicks per second?
**Core idea:** horizontal scaling + partitioned streaming
- **Click Processor**
    - stateless service → scale horizontally behind LB
    - autoscaling based on CPU/memory
- **Stream (Kafka/Kinesis)**
    - partition = parallelism unit
    - shard by `AdId` → same ad events ordered, different ads parallel
- **Stream Processor (Flink)**
    - 1 job/task per shard → parallel aggregation
    - independent processing per partition
- **OLAP DB**
    - managed → auto-scale (Snowflake/BigQuery)
    - self-managed → shard by `AdvertiserId` → query locality

**Hot shard problem**
- popular ad → all traffic → 1 shard → bottleneck

**Fix**
- dynamic partition key → `AdId:0-N`
- split hot keys only
- merge during write (strip suffix + SUM upsert)
![[Pasted image 20260425234230.png]]

## 2) How can we ensure that we don't lose any click data?
**Core idea:** durable stream + replay > over-engineering

- **Stream durability**
    - replication across brokers/AZ
    - persistence enabled → replay possible
- **Retention**
    - keep data (e.g., 7 days) → recovery window
- **Checkpointing (Flink)**
    - saves state to storage (S3)
    - useful for large windows
- **Trade-off insight**
    - small windows → skip checkpointing
    - replay from stream cheaper than restoring state
## 3) **Reconciliation (Correctness vs Latency)**
**Core idea:** real-time + batch = accuracy

- dump raw events → data lake (S3)
- periodic batch (Spark) → recompute aggregates
- compare with stream output → fix mismatches

**Lambda architecture**

- speed layer → Flink (low latency)
- batch layer → Spark (source of truth)
**Write order (important)**

write to stream → then update cache

- avoids data loss
- duplicates handled later via reconciliation

**Cache**

- distributed (Redis Cluster)
- small size (~GB scale even at 100M/day)
- enable replication + persistence (RDB/AOF)

**Attack prevention**

- HMAC prevents fake impression IDs
- ensures `(ImpressionId, AdId)` integrity
## 4) Prevent Duplicate / Fraud Clicks (Idempotency)
**Impression-based [[Idempotency|idempotency]]**

**Flow**

- Ad service → generate **ImpressionId per render**
- sign `(ImpressionId + AdId)` using HMAC
- send to client
- On click:
    - verify signature
    - check cache:
        - exists → duplicate
        - not exists → process + store in cache

**Why before stream?**

- dedup must cross time windows
## 5) How can we ensure that advertisers can query metrics at low latency?
**Core idea:** pre-aggregation
- real-time aggregation → fast queries by default

**Problem**
- large time range queries (weeks/months)

**Solution**
- pre-aggregate tables (daily/weekly)
- cron/batch jobs populate them

**Trade-off**
- ↑ storage
- ↓ query latency
![[Pasted image 20260425234823.png]]
