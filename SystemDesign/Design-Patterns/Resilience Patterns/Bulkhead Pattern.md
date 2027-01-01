— isolates resources (threads, connections) per dependency so one slow/failing service cannot exhaust shared resources and bring down the entire application.
# The Problem it solves
```
Without Bulkhead — shared thread pool (50 threads):

Order Svc calls:  Payment Svc + Inventory Svc + Notification Svc

Payment Svc goes slow →
  40 threads stuck waiting for Payment Svc →
  Inventory + Notification calls get 10 threads →
  Entire app degrades ❌
```

```
With Bulkhead — isolated pools:

Payment Svc     → 20 threads (maxed out, contained)
Inventory Svc   → 15 threads (unaffected ✅)
Notification    → 10 threads (unaffected ✅)
```
# Two Types

| Type                     | Mechanism                            | Use                                 |
| ------------------------ | ------------------------------------ | ----------------------------------- |
| **Thread Pool Bulkhead** | Separate thread pool per dependency  | I/O bound calls, blocking clients   |
| **Semaphore Bulkhead**   | Permit count limits concurrent calls | Non-blocking, reactive, lightweight |
# Thread Pool Bulkhead
```
[Request Thread]
      ↓
[Bulkhead Thread Pool: paymentService]  ← fixed size, dedicated
      ↓
[Payment Svc]
```
- Request thread submits task and waits (or gets rejected if pool full)
- Failure in payment pool → zero impact on inventory pool

```java
BulkheadConfig config = BulkheadConfig.custom()
    .maxConcurrentCalls(20)          // semaphore type
    .maxWaitDuration(Duration.ofMillis(100))
    .build();

// Thread pool type
ThreadPoolBulkheadConfig tpConfig = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(20)
    .coreThreadPoolSize(10)
    .queueCapacity(50)
    .keepAliveDuration(Duration.ofMillis(20))
    .build();

ThreadPoolBulkhead bulkhead = ThreadPoolBulkheadRegistry
    .of(tpConfig)
    .bulkhead("paymentService");
```
# Spring Boot — annotation style
```java
@Bulkhead(name = "paymentService", 
          type = Bulkhead.Type.THREADPOOL,
          fallbackMethod = "paymentFallback")
public CompletableFuture<PaymentResponse> charge(PaymentRequest req) {
    return CompletableFuture.supplyAsync(() -> paymentClient.charge(req));
}

public CompletableFuture<PaymentResponse> paymentFallback(
        PaymentRequest req, BulkheadFullException ex) {
    return CompletableFuture.completedFuture(
        PaymentResponse.rejected("Service busy"));
}
```
# Sizing the Bulkhead
```
Little's Law:
  Threads needed = RPS × avg_latency_seconds

Example:
  Payment Svc: 100 RPS, avg latency 200ms
  Threads = 100 × 0.2 = 20 threads

Add buffer (~20–30%):
  Pool size = 25 threads
  Queue = 50 (handle bursts)
```
- Too small → unnecessary rejections
- Too large → defeats isolation purpose

# Bulkhead + Circuit Breaker together
```java
Supplier<PaymentResponse> supplier = Decorators
    .ofSupplier(() -> paymentClient.charge(request))
    .withCircuitBreaker(circuitBreaker)   // stop calls when failing
    .withBulkhead(bulkhead)               // limit concurrency
    .withRetry(retry)                     // retry transient failures
    .decorate();
```

```
Request
  → Bulkhead (capacity check)
      → Circuit Breaker (health check)
          → Retry
              → Remote Call
```

- Bulkhead → controls **how many** calls
- [[Circuit Breaker]] → controls **whether** to call
- Retry → controls **how many times** on failure
# Architecture — per dependency isolation

```
[Order Service — 200 threads total]
         │
         ├── [Bulkhead: payment]     20 threads ──→ Payment Svc
         │        fallback: queue for retry
         │
         ├── [Bulkhead: inventory]   15 threads ──→ Inventory Svc
         │        fallback: cached stock
         │
         ├── [Bulkhead: notification] 10 threads ──→ Notification Svc
         │        fallback: skip (fire & forget)
         │
         └── [Remaining: 155 threads] ──→ internal work
```

# What to monitor

|Metric|Alert when|
|---|---|
|`bulkhead.available.concurrent.calls`|Near zero|
|`bulkhead.rejected.calls`|Rising trend|
|Queue depth (thread pool)|Consistently > 0|
|Active thread count|Consistently at max|
# When to use / avoid

|Use|Avoid|
|---|---|
|Multiple external dependencies|Single downstream only|
|One slow dep affecting others observed|Overhead not justified for low traffic|
|SLA isolation between features|Reactive stack (use semaphore instead)|
|Multi-tenant systems (isolate per tenant)||
> **Interview takeaway:** Bulkhead prevents one bad dependency from starving the rest — size pools using Little's Law, use thread pool bulkhead for blocking I/O and semaphore for reactive, and always combine with circuit breaker for full fault isolation.
