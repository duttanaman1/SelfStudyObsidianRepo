Facade metrics library → decouples application metrics from monitoring backend.
# What it is

[[DevOps & Monitoring/Monitoring/Micrometer|Micrometer]] is a metrics instrumentation library integrated into [[SpringBoot/Spring Boot]] [[Actuator]].

# Why it exists

- Vendor-neutral metrics API
- Switch monitoring systems without code changes
- Production-ready observability

# Core concept

Write metrics once → export to [[Prometheus]], Datadog, CloudWatch, etc.

# Basic usage

Counter
```java
@Autowired
MeterRegistry registry;

public void process() {
    registry.counter("orders.processed").increment();
}
```

Timer

```java
Timer timer = registry.timer("orders.latency");
timer.record(() -> processOrder());
```
# Built-in Spring Boot metrics

With `spring-boot-starter-actuator`:

- HTTP request count
- JVM memory/GC
- Thread pools
- DB connection pool

Expose endpoint:
```java
management:
  endpoints:
    web:
      exposure:
        include: metrics,prometheus
```

# Key abstractions

- `MeterRegistry` → central metrics registry
- `Counter` → counts events
- `Timer` → latency measurement
- `Gauge` → current value
- `DistributionSummary` → tracks value distributions

# Backend integration example (Prometheus)
Add dependency → `/actuator/prometheus` exposed → Prometheus scrapes metrics.

# Senior insights
- [[DevOps & Monitoring/Monitoring/Micrometer|Micrometer]] is not a monitoring tool → it’s instrumentation
- Low overhead, but excessive tags cause cardinality explosion
- Avoid high-cardinality labels (e.g., userId)
- Metrics ≠ logs ≠ traces (three pillars of observability)

# Common mistakes
- Dynamic tag values
- Not defining SLIs (latency, error rate)
- Ignoring percentiles

# 2–5 min revision summary

Micrometer = metrics facade integrated with [[SpringBoot/Spring Boot]].
Uses MeterRegistry abstraction.
Supports Prometheus, Datadog, CloudWatch.
Provides counters, timers, gauges.
Avoid high-cardinality tags for production stability.
