# 1. What are Spring Boot Actuator endpoints and why are they important?

Actuator exposes production-ready endpoints for monitoring and managing applications.

Common endpoints:

- `/health` → application status
- `/metrics` → performance metrics
- `/env` → environment properties

management:
  endpoints:
    web:
      exposure:
        include: health,metrics,env

Senior insight:
Actuator turns your app into an observable system → critical for debugging, SRE, and production monitoring.

# 2. How does the /health endpoint work and how can you customize it?

/health aggregates multiple health indicators (DB, disk, etc.).

@Component
class CustomHealth implements HealthIndicator {
    public Health health() {
        return Health.up().withDetail("custom", "ok").build();
    }
}

Supports:

- UP, DOWN, OUT_OF_SERVICE

Senior insight:
Health should reflect _readiness_, not just liveness → integrate downstream dependencies carefully.

# 3. What is the difference between liveness and readiness probes?

Liveness:

- Is app alive?
- Restart if fails

Readiness:

- Is app ready to serve traffic?

Spring Boot supports:

- `/actuator/health/liveness`
- `/actuator/health/readiness`

Senior insight:
Misconfigured readiness → traffic routed to unhealthy instances.

# 4. How does /metrics work internally?

Backed by Micrometer, which collects metrics and exports to monitoring systems.

Examples:

- JVM memory
- GC stats
- HTTP requests

/actuator/metrics/jvm.memory.used

Senior insight:
Metrics are dimensional → tags (method, status) enable deep analysis.

# 5. How do you integrate Actuator with monitoring systems?

Common integrations:

- Prometheus
- Grafana

management:
  metrics:
    export:
      prometheus:
        enabled: true

Expose:

- `/actuator/prometheus`

Senior insight:
Metrics + dashboards = observability; logs alone are not enough.

# 6. What is /env endpoint and what are its risks?

Exposes environment properties.

/actuator/env

Risk:

- Sensitive data (passwords, tokens)

Mitigation:

management.endpoint.env.show-values=never

Senior insight:
Never expose env endpoint publicly without sanitization.

# 7. What is externalized configuration in Spring Boot?

Configuration is separated from code and can be overridden via multiple sources:

- application.yml
- environment variables
- command-line args

Priority:
CLI > env vars > config files

Senior insight:
Enables same artifact across environments (dev, staging, prod).

# 8. What is the difference between @Value and @ConfigurationProperties?

@Value:

- Injects single property
- SpEL support

@ConfigurationProperties:

- Binds group of properties
- Type-safe

@ConfigurationProperties(prefix = "app")
class AppConfig {
    private String name;
}

Senior insight:
Use @ConfigurationProperties for structured configs → cleaner and scalable.

# 9. What are Spring profiles and how do they work?

Profiles allow environment-specific configuration.

spring:
  profiles:
    active: prod

Files:

- application-dev.yml
- application-prod.yml

Senior insight:
Profiles isolate environment behavior without code changes.

# 10. How do you override configuration at runtime?

Ways:

- Environment variables
- Command-line args

java -jar app.jar --server.port=9090

Senior insight:
Critical for containerized deployments (Docker/K8s).

# 11. How does property binding work internally?

Spring:

- Reads config sources
- Converts values using converters
- Binds to fields via reflection

Supports:

- Relaxed binding (app.name vs APP_NAME)

Senior insight:
Binding errors can fail startup → good for fail-fast configs.

# 12. How do you validate configuration properties?

Use JSR-380 (Bean Validation).

@ConfigurationProperties(prefix = "app")
@Validated
class Config {
    @NotNull
    private String name;
}

Senior insight:
Prevents invalid config from reaching runtime.

# 13. What is embedded server in Spring Boot?

Spring Boot bundles server (Tomcat, Jetty, Undertow) inside app.

Default:

- Tomcat

server:
  port: 8080

Senior insight:
Removes need for external app servers → simplifies deployment.

# 14. How do you tune max threads in embedded Tomcat?

server:
  tomcat:
    threads:
      max: 200

Controls:

- Concurrent request handling

Senior insight:
Too high → context switching overhead; too low → request queuing.

# 15. What is connection timeout and how do you configure it?

Defines how long server waits for client connection.

server:
  connection-timeout: 5s

Senior insight:
Important for protecting against slow clients (slowloris attacks).

# 16. How do you handle high concurrency in Spring Boot?

Strategies:

- Tune thread pool
- Use async processing
- Use reactive stack if needed

Senior insight:
Servlet model = thread-per-request → scaling limited by threads.

# 17. What is graceful shutdown and why is it important?

Graceful shutdown allows in-flight requests to complete before stopping.

server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

Senior insight:
Critical in microservices → prevents request loss during deployments.

# 18. What happens internally during graceful shutdown?

Steps:

1. Stop accepting new requests
2. Wait for active requests to finish
3. Shutdown context

Senior insight:
Depends on load balancer removing instance before shutdown.

# 19. How do you ensure zero-downtime deployments?

Approach:

- Rolling deployments
- Readiness probes
- Graceful shutdown

Senior insight:
App + infra coordination required (Kubernetes, load balancer).

# 20. What are common mistakes with Spring Boot configuration?

- Hardcoding values
- Using @Value everywhere
- Exposing sensitive Actuator endpoints
- Ignoring validation

Senior insight:
Configuration is part of system design, not just setup.

# 21. What are best practices for production-ready Spring Boot apps?

- Enable Actuator with security
- Use structured configs
- Monitor metrics
- Tune thread pools
- Use graceful shutdown

Senior insight:
Production readiness = observability + resilience + controlled configuration.
