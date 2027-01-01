---
tags:
  - linker-exclude
---
# 1. What is observability and how is it different from monitoring?

Observability is the ability to understand internal system state using external signals (metrics, logs, traces).

Monitoring:

- Predefined dashboards and alerts

Observability:

- Ask new questions without code changes

Senior insight:
Monitoring tells you _something is wrong_; observability helps you understand _why_.

# 2. What are the three pillars of observability?

- Metrics → numeric time-series data
- Logs → discrete event records
- Traces → request flow across services

Senior insight:
Each pillar answers different questions—use them together, not in isolation.

# 3. What are metrics and why are they important?

Metrics are aggregated numeric values over time.

Examples:

- CPU usage
- Request count
- Latency

Senior insight:
Metrics are cheap to store and ideal for alerting and trend analysis.

# 4. How does Micrometer work in Spring Boot?

Micrometer is a metrics facade that integrates with monitoring systems.

Counter counter = registry.counter("requests.count");
counter.increment();

Exports to systems like Prometheus.

Senior insight:
Micrometer decouples application from monitoring backend.

# 5. How does Prometheus collect metrics?

- Pull-based model
- Scrapes `/actuator/prometheus` endpoint

scrape_configs:
  - job_name: app

Senior insight:
Pull model simplifies service discovery and avoids pushing complexity to apps.

# 6. What is Grafana and how is it used?

Visualization tool for metrics.

- Dashboards
- Alerts
- Query Prometheus data

Senior insight:
Grafana turns raw metrics into actionable insights.

# 7. What is tracing in distributed systems?

Tracing tracks a request across multiple services.

Helps:

- Identify bottlenecks
- Debug latency issues

Senior insight:
Tracing answers “where time was spent” across services.

# 8. What is a trace vs a span?

Trace:

- Entire request journey

Span:

- Single unit of work within trace

Trace
 ├── Span A
 ├── Span B

Senior insight:
Trace = tree; spans = nodes.

# 9. What is OpenTelemetry?

Standard for collecting telemetry data (metrics, logs, traces).

- Vendor-neutral
- Supports multiple exporters

Senior insight:
OpenTelemetry is becoming the default standard for observability.

# 10. What are Jaeger and Zipkin?

Distributed tracing systems.

- Jaeger → high-scale tracing
- Zipkin → simpler setup

Senior insight:
They store and visualize traces collected via OpenTelemetry.

# 11. How does trace context propagation work?

Uses headers:

traceparent: 00-<trace-id>-<span-id>-01

Each service:

- Reads context
- Creates child span

Senior insight:
Without propagation, traces break across services.

# 12. What is structured logging?

Logs in machine-readable format (JSON).

{"level":"INFO","userId":123,"action":"login"}

Benefits:

- Easy parsing
- Searchable

Senior insight:
Structured logs enable powerful querying in log systems.

# 13. What is correlation ID and why is it important?

Unique ID per request across services.

X-Correlation-ID: abc123

Used to:

- Trace logs across services

Senior insight:
Correlation ID is essential when tracing is not fully implemented.

# 14. How do you propagate correlation IDs?

- Add in incoming request
- Pass via headers to downstream services
- Include in logs

Senior insight:
Must be enforced consistently across all services.

# 15. What is log aggregation?

Centralizing logs from multiple services.

Tools:

- ELK stack (Elasticsearch, Logstash, Kibana)

Senior insight:
Without aggregation, debugging distributed systems is nearly impossible.

# 16. What is alerting in observability?

Triggers notifications when thresholds are breached.

Examples:

- High latency
- Error rate spike

Senior insight:
Alerts should be actionable, not noisy.

# 17. What are SLI, SLO, and SLA?

SLI (Service Level Indicator):

- Measurable metric (latency, error rate)

SLO (Service Level Objective):

- Target value (e.g., 99.9% uptime)

SLA (Service Level Agreement):

- Contract with penalties

Senior insight:
SLO drives engineering; SLA drives business commitments.

# 18. How do you define good SLIs?

Focus on:

- User experience
- Critical paths

Examples:

- Request success rate
- Response time

Senior insight:
Measure what users care about, not internal metrics.

# 19. What are common alerting mistakes?

- Too many alerts
- Alerting on symptoms, not causes
- No prioritization

Senior insight:
Alert fatigue is worse than no alerts.

# 20. What are best practices for observability?

- Instrument early
- Use correlation IDs
- Combine metrics, logs, traces
- Define meaningful SLOs
- Continuously refine dashboards

Senior insight:
Observability is not a tool—it’s a design principle embedded into the system.
