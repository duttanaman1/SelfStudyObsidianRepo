Pluggable health checks that expose application readiness and liveness via [[Actuator]].

# What it is

Components implementing `HealthIndicator` that report service health to `/actuator/health`.

# Why it matters

- Used by Kubernetes probes
- Enables load balancer routing decisions
- Detects dependency failures early

# Built-in indicators (auto-configured)

- `DataSourceHealthIndicator` → DB connectivity
- `DiskSpaceHealthIndicator` → disk threshold
- `RedisHealthIndicator` → Redis ping
- `MongoHealthIndicator` → Mongo connection
- `PingHealthIndicator` → simple UP

Auto-enabled when dependency present.

# Custom Health Indicator

```java
@Component
public class PaymentHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        if (paymentGatewayAvailable()) {
            return Health.up().build();
        }
        return Health.down()
                     .withDetail("reason", "Gateway unreachable")
                     .build();
    }
}
```
# Health endpoint
```java
management:
  endpoints:
    web:
      exposure:
        include: health
```

Access
`/actuator/health`

# Liveness vs Readiness (Boot 2.3+)

Liveness → is app running?
Readiness → can app serve traffic?

Kubernetes mapping:

- Liveness probe → restart container
- Readiness probe → remove from load balancer

Enable probes:
```java
management:
  endpoint:
    health:
      probes:
        enabled: true
```
# Health status values

- UP
- DOWN
- OUT_OF_SERVICE
- UNKNOWN

Spring aggregates multiple indicators → worst status wins.

# Senior insights
- Don’t put heavy logic in health checks
- Health checks must be fast and non-blocking
- Separate readiness from deep dependency checks
- Avoid cascading failures from slow probes

# Common mistake
Using DB check in liveness → causes restart loops during DB outage.

Correct approach
- Liveness → internal JVM state
- Readiness → external dependency checks

# 2–5 min revision summary

HealthIndicators = pluggable health checks exposed via Actuator.
Auto-configured for common dependencies.
Supports custom indicators.
Separate liveness vs readiness for Kubernetes.
Fast, lightweight, dependency-aware design required.
