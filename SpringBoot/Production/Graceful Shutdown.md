Stop accepting new requests, finish in-flight work, release resources safely — no abrupt termination.

# What it is

Controlled application shutdown mechanism that prevents request loss and resource corruption.

# Why it matters
- Avoid partial DB writes
- Prevent dropped HTTP requests
- Ensure clean thread pool + connection closure
- Critical in microservices + Kubernetes

# Default behavior (Boot 2.3+)

Enable via config:
```java
server:
  shutdown: graceful
```

Shutdown phase timeout:
```java
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

# How it works internally
- ApplicationContext receives shutdown signal
- Embedded server stops accepting new requests
- Waits for active requests to complete
- Lifecycle beans (`SmartLifecycle`) stopped in order
- Context closed

# Thread model impact

Spring MVC (Tomcat)

- Stops connector
- Waits for request threads

WebFlux (Netty)

- Stops event loop gracefully
- Completes active reactive pipelines

# Handling custom resources

Use `@PreDestroy`
```java
@PreDestroy
public void cleanup() {
    executor.shutdown();
}
```
Or implement `SmartLifecycle` for controlled stop order.

# Kubernetes integration

K8s sends SIGTERM

- Pod enters Terminating
- Spring begins graceful shutdown
- Must align with:

`terminationGracePeriodSeconds: 30`

Mismatch → container killed before shutdown completes.

# Critical Senior Insight

Graceful shutdown only works if:

- Long-running tasks are interruptible
- Thread pools are properly managed
- No infinite blocking calls

Bad example

- Blocking thread stuck on external API → shutdown waits forever

Fix
- Timeouts everywhere
- Proper executor shutdown
- Non-blocking I/O preferred

# Common mistakes

- Not enabling graceful mode
- Ignoring shutdown timeouts
- Forgetting to close custom executors
- Running blocking infinite loops

# Interview angles

- Difference between graceful vs immediate shutdown→ Graceful stops new traffic and finishes in-flight work, while immediate terminates the JVM instantly dropping active requests.
- How Tomcat handles connector stop→ Tomcat pauses the connector to stop new connections but allows existing request threads to complete before shutdown.
- Importance in rolling deployments→ Enables zero-downtime releases by draining traffic safely before replacing instances.
- Why [[Idempotency|idempotency]] still required→ Because retries from clients, load balancers, or network failures can still cause duplicate requests even with graceful shutdown.

# 2–5 min revision summary

Graceful shutdown = stop new traffic, finish current work, release resources.
Enable with `server.shutdown=graceful`.
Timeout controlled via lifecycle config.
Critical in Kubernetes rolling deployments.
Requires interruptible, well-managed threads to work correctly.
