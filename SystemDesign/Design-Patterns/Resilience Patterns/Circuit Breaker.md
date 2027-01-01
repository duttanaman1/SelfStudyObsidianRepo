Fail fast when a dependency is unstable to prevent cascading failures.

# What it is

Resilience pattern that stops calling a failing service after a threshold and temporarily blocks further calls.

# Why needed
- Prevent thread exhaustion
- Avoid retry storms
- Protect downstream systems
- Improve system stability

# Core States
Closed
- Normal operation
- Failures counted

Open
- Calls blocked immediately
- Fallback executed

Half-Open
- Limited trial requests allowed
- If success → Closed
- If failure → Open again

# In Spring (Resilience4j)
Add dependency → [[SpringBoot/Spring Boot]] auto-configures.
```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
public String callPayment() {
    return restTemplate.getForObject(url, String.class);
}

public String fallback(Exception ex) {
    return "Payment service unavailable";
}
```
# Configuration
```java
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
```
# How it works internally
- Tracks recent call outcomes
- Computes failure rate over sliding window
- Opens circuit if threshold exceeded
- Timer controls transition to half-open

# Senior insights
- Circuit breaker ≠ retry
- Often combined with:
    - Retry
    - Timeout
    - Bulkhead
- Must define proper fallback
- Monitor state transitions with metrics
# Common mistakes
- Too small sliding window → unstable behavior
- No timeout → threads hang even with circuit breaker
- Fallback doing heavy blocking work

# When to use
- Remote service calls
- External APIs
- Database calls (in some cases)
- Inter-service HTTP communication

# 2–5 min revision summary

Circuit Breaker = fail-fast protection against unstable dependencies.
States: Closed → Open → Half-Open.
Implemented in Spring via [[Resilience4j]].
Prevents cascading failures.
Must combine with timeouts and proper fallback for real resilience.
