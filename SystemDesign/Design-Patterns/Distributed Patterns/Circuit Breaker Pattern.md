— wraps a remote call and stops sending requests to a failing dependency, giving it time to recover instead of letting failures cascade.
# The Problem it solves
```
Order Svc → Payment Svc (slow / down)

Without CB:
- Threads pile up waiting for Payment Svc timeout
- Order Svc thread pool exhausts
- Order Svc goes down too  ← cascading failure
```
# States

```
        failures > threshold
CLOSED ────────────────────→ OPEN
  ↑                            │
  │       half-open succeeds   │ wait (reset timeout)
  └──────── HALF-OPEN ←────────┘
                │
                │ half-open fails
                └──────────────→ OPEN
```

|State|Behaviour|
|---|---|
|**CLOSED**|Requests flow normally, failures counted|
|**OPEN**|Requests fail immediately (no call made), fallback returned|
|**HALF-OPEN**|Limited requests allowed through to test recovery|

# Key Configuration Parameters

|Parameter|Meaning|Typical Value|
|---|---|---|
|`failureRateThreshold`|% failures to trip to OPEN|50%|
|`slowCallRateThreshold`|% slow calls to trip to OPEN|80%|
|`slowCallDurationThreshold`|What counts as slow|2s|
|`waitDurationInOpenState`|How long to stay OPEN|30s|
|`permittedCallsInHalfOpenState`|Test calls in HALF-OPEN|5|
|`slidingWindowSize`|Number of calls evaluated|10–100|

# Implementation — Resilience4j
```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)
    .waitDurationInOpenState(Duration.ofSeconds(30))
    .permittedNumberOfCallsInHalfOpenState(5)
    .slidingWindowSize(20)
    .build();

CircuitBreaker cb = CircuitBreakerRegistry
    .of(config)
    .circuitBreaker("paymentService");

// Wrap the call
Supplier<PaymentResponse> supplier = CircuitBreaker
    .decorateSupplier(cb, () -> paymentClient.charge(request));

// Execute with fallback
PaymentResponse response = Try.ofSupplier(supplier)
    .recover(CallNotPermittedException.class, 
             ex -> fallbackResponse())   // OPEN state fallback
    .recover(Exception.class, 
             ex -> fallbackResponse())   // actual failure fallback
    .get();
```

# Spring Boot — annotation style
```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
public PaymentResponse charge(PaymentRequest req) {
    return paymentClient.charge(req);
}

public PaymentResponse paymentFallback(PaymentRequest req, Exception ex) {
    log.warn("Payment service unavailable, using fallback", ex);
    return PaymentResponse.pending(req.getOrderId());  // deferred processing
}
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        sliding-window-size: 20
        permitted-number-of-calls-in-half-open-state: 5
```
# Sliding Window Types

|Type|How failures counted|
|---|---|
|**Count-based**|Last N calls|
|**Time-based**|Calls in last N seconds|
- Count-based → predictable, simpler
- Time-based → better under variable load
# Fallback Strategies

|Strategy|When to use|
|---|---|
|Return cached data|Read operations, stale ok|
|Return default/empty response|Non-critical data|
|Queue for retry later|Write operations (outbox)|
|Fail fast with error|Critical path, no safe default|
```java
public PaymentResponse paymentFallback(PaymentRequest req, Exception ex) {
    // Option 1: cached last known response
    return cache.get(req.getOrderId());
    
    // Option 2: queue for async retry
    retryQueue.offer(req);
    return PaymentResponse.pending(req.getOrderId());
}
```

# CB + Retry — ordering matters
```java
// CORRECT: Retry inside CB — retries count as calls within same CB window
CircuitBreaker cb = ...;
Retry retry = Retry.ofDefaults("paymentRetry");

Supplier<PaymentResponse> supplier = Decorators
    .ofSupplier(() -> paymentClient.charge(request))
    .withCircuitBreaker(cb)   // outer
    .withRetry(retry)         // inner — retries before CB sees failure
    .decorate();
```

```
Call fails
  → Retry attempts (2–3 times)
  → All retries fail → CB counts as 1 failure
  → CB threshold hit → OPEN → no more calls
```
- Retry without CB → retries hammer a dead service
- CB without Retry → single transient failure trips breaker too fast
# What CB does NOT solve

|Problem|Right tool|
|---|---|
|Slow consumers overwhelming a queue|Backpressure / rate limiting|
|Timeout on single call|Timeout config (separate concern)|
|Retry storms|Exponential backoff + jitter|
|Load spike|Rate limiter / bulkhead|
# Full Resilience Stack (layered)
```
Incoming Request
      ↓
[Rate Limiter]        ← cap requests per second
      ↓
[Bulkhead]            ← isolate thread pool per dependency
      ↓
[Circuit Breaker]     ← stop calls to failing dependency
      ↓
[Retry + Backoff]     ← handle transient failures
      ↓
[Timeout]             ← don't wait forever
      ↓
Remote Service
```
# Architecture — CB in Microservices

```
[Order Svc]
    │
    ├─── CB: paymentService ──→ [Payment Svc] (may be OPEN)
    │         fallback: queue
    │
    ├─── CB: inventoryService ─→ [Inventory Svc]
    │         fallback: cached stock
    │
    └─── CB: notificationService → [Notification Svc]
              fallback: skip (non-critical)
```

- Each downstream dependency gets its own CB instance
- Failures in one don't affect others (bulkhead)


# Monitoring — what to track

|Metric|Alert when|
|---|---|
|CB state = OPEN|Immediately|
|Failure rate|Trending toward threshold|
|Slow call rate|Above 70%|
|Fallback invocation rate|Sustained high|

- [[Resilience4j]] exposes [[Micrometer|Micrometer]] metrics → [[Prometheus]] + [[Grafana]] out of the box

> **Interview takeaway:** [[Circuit Breaker|Circuit breaker]] prevents cascading failures by failing fast when a dependency is unhealthy — always pair it with a meaningful fallback, wrap retry inside CB not outside, and give each downstream dependency its own CB instance.
