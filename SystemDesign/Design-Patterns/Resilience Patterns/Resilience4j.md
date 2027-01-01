Lightweight fault-tolerance library providing resilience patterns via functional decorators.
# What it is
A modular resilience library (successor to Hystrix) integrated with [[SpringBoot/Spring Boot]] for protecting remote calls.
# Why it exists
- Fail fast under dependency failure
- Control retries and timeouts
- Isolate resources
- Prevent cascading failures
# Core Modules
- CircuitBreaker → fail fast on high failure rate
- Retry → retry failed calls with backoff
- RateLimiter → limit request rate
- Bulkhead → isolate concurrent calls
- TimeLimiter → enforce timeouts
# Spring Boot usage (annotation-based)

```java
@CircuitBreaker(name = "payment", fallbackMethod = "fallback")
@Retry(name = "payment")
@TimeLimiter(name = "payment")
public CompletableFuture<String> call() {
    return CompletableFuture.supplyAsync(() -> externalCall());
}

public CompletableFuture<String> fallback(Exception ex) {
    return CompletableFuture.completedFuture("fallback");
}
```
# Configuration example
```java
resilience4j:
  circuitbreaker:
    instances:
      payment:
        slidingWindowSize: 10
        failureRateThreshold: 50
  retry:
    instances:
      payment:
        maxAttempts: 3
```
# How it works internally

- Uses functional decorators
- Wraps method calls with proxy (Spring AOP)
- Maintains metrics via sliding window
- Emits events for monitoring

# Bulkhead types
Semaphore bulkhead
- Limits concurrent calls

Thread-pool bulkhead
- Isolates calls in separate thread pool

# Senior insights
- Always combine TimeLimiter with CircuitBreaker
- Retry without timeout → thread exhaustion
- Avoid infinite retries
- Monitor metrics to tune thresholds
- High-cardinality metrics can overload monitoring

# Common mistake
Blocking call inside async TimeLimiter → defeats purpose.

# When to use

- Microservice-to-microservice HTTP calls
- External APIs
- Slow database dependencies
- High-latency networks

# 2–5 min revision summary

Resilience4j = modular resilience library for Spring.
Provides CircuitBreaker, Retry, RateLimiter, Bulkhead, TimeLimiter.
Annotation-based or functional style.
Protects systems from cascading failures.
Must configure thresholds and timeouts properly for production stability.
