— finding the component in a system that limits overall throughput or increases latency beyond acceptable limits.
# Categories of Bottlenecks

| Layer                   | Common Bottleneck                                              |
| ----------------------- | -------------------------------------------------------------- |
| **CPU**                 | Heavy computation, serialisation, GC pressure                  |
| **Memory**              | Heap exhaustion, excessive object creation                     |
| **I/O**                 | Slow disk reads, unindexed DB queries                          |
| **Network**             | High latency calls, chatty APIs, large payloads                |
| **Concurrency**         | Lock contention, thread starvation, connection pool exhaustion |
| **External dependency** | Slow third-party API, single DB instance                       |
## Identification Techniques
### 1. Latency Breakdown (Distributed Tracing)
Trace a single request across all services — find which span eats the most time.
```
Request → [API GW: 2ms] → [Order Svc: 180ms] → [DB Query: 160ms] → [Response]
                                                      ↑ bottleneck
```
- Tools: **Jaeger**, **Zipkin**, **AWS X-Ray**, **OpenTelemetry**
- Look for: spans with high duration, sequential calls that could be parallel
### 2. Thread & Connection Pool Analysis
```java
// Check active vs idle threads at runtime
ThreadPoolExecutor executor = (ThreadPoolExecutor) threadPool;
System.out.println("Active: " + executor.getActiveCount());
System.out.println("Queue size: " + executor.getQueue().size());
System.out.println("Pool size: " + executor.getPoolSize());
```
- Queue building up → pool too small or tasks too slow
- All threads active → CPU or downstream bottleneck
### 3. Database Query Analysis
```sql
-- MySQL slow query log
SHOW VARIABLES LIKE 'slow_query_log';
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- log queries > 1 sec

-- Check missing indexes
EXPLAIN SELECT * FROM orders WHERE customer_id = 123;
-- "type: ALL" = full table scan = bottleneck
```
- High `rows_examined` vs `rows_returned` ratio → bad index
- Lock waits → `SHOW ENGINE INNODB STATUS`
### 4. USE Method (per resource)

| Metric          | Meaning                              |
| --------------- | ------------------------------------ |
| **Utilisation** | % time resource is busy              |
| **Saturation**  | Work queued because resource is full |
| **Errors**      | Failed operations                    |
Apply to: CPU, disk, network interface, DB connection pool.
```
CPU util 95% + queue growing → CPU bottleneck
DB connections maxed + timeouts → connection pool bottleneck
```
### 5. Little's Law (queuing theory)
```
L = λ × W

L = avg items in system
λ = arrival rate (requests/sec)
W = avg time per item (latency)
```
If latency (`W`) spikes but arrival rate (`λ`) is constant → system is accumulating work → bottleneck upstream.
### 6. Load Testing + Saturation Point
```
Throughput (RPS)
     |         ___
     |       /
     |      /   ← linear scale
     |     /
     |    /________  ← saturation point (bottleneck)
     |________________________
               Concurrent Users
```
- Tools: **[[Gatling]]**, **k6**, **JMeter**
- Find the inflection point where latency climbs sharply — that's your ceiling
### 7. Profiling (in-process)
```java
// Async-profiler or JFR (Java Flight Recorder)
// Start JFR from code
FlightRecorder.getFlightRecorder();
// or via JVM flag:
// -XX:StartFlightRecording=duration=60s,filename=recording.jfr
```
- Flame graphs → which method consumes most CPU time
- Heap dumps → which objects dominate memory
## Systematic Flow
```
Observe symptoms (high latency / errors / low throughput)
        ↓
Trace request path → find slowest span
        ↓
Drill into that layer (DB? Thread pool? Network?)
        ↓
Apply USE method on suspected resource
        ↓
Reproduce under load → confirm with profiler
        ↓
Fix → measure → verify improvement
```
## Quick Reference — Signal to Bottleneck

| Signal                     | Likely Bottleneck                      |
| -------------------------- | -------------------------------------- |
| High CPU, low throughput   | Compute-heavy task or GC               |
| DB query latency spikes    | Missing index or N+1 queries           |
| Thread pool queue growing  | Downstream slow or pool undersized     |
| Timeouts on external calls | Network or third-party dependency      |
| Memory grows + GC pauses   | Memory leak or large object allocation |
| Even load, high latency    | Serialised critical section / lock     |
> **Interview takeaway:** Always trace before you optimise — measure end-to-end latency per layer, apply USE method on the suspected resource, and confirm under realistic load; gut-feel optimisation without data is guesswork.
