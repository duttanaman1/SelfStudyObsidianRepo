**Unique idea**
Blocking = thread waits for I/O → 1 request = 1 thread
Non-Blocking = thread released during I/O → few threads handle many requests

# What it is

Blocking → synchronous execution model used by Spring MVC
Non-Blocking → reactive, event-loop model used by Spring [[WebFlux]]

# Blocking in Spring (Spring MVC)
Built on Servlet API (Tomcat/Jetty)

Flow
- Request comes → thread assigned
- DB/API call → thread waits
- Response sent → thread released

Implication
- Thread tied to request lifecycle
- High concurrency → more threads needed
- Thread pool exhaustion risk

```java
@RestController
class UserController {

    @GetMapping("/user")
    public User getUser() {
        return userService.getUser(); // blocking DB call
    }
}
```

DB call blocks servlet thread.

When good

- CPU-heavy apps
- Moderate traffic
- Simpler mental model

# Non-Blocking in Spring (WebFlux)
Built on Reactive Streams + Netty (event loop)

Flow
- Request handled by event-loop thread
- I/O call initiated
- Thread released immediately
- Response emitted asynchronously

Implication
- Small thread pool
- High concurrency
- No thread-per-request model

Example
```java
@RestController
class UserController {

    @GetMapping("/user")
    public Mono<User> getUser() {
        return userService.getUser(); // non-blocking
    }
}
```
`Mono` represents async result without blocking thread.

# Internal difference
Spring MVC
- Servlet container
- Thread-per-request
- Uses blocking drivers (JDBC)

Spring [[WebFlux]]
- Reactive engine
- Event-loop (Netty)
- Requires non-blocking drivers (R2DBC, WebClient)

# Critical Senior Insight
Non-Blocking only helps if entire stack is non-blocking.
Blocking inside WebFlux (e.g., JDBC) → blocks event loop → worse than MVC.

Bad example
```java
Mono.fromCallable(() -> jdbcTemplate.query(...)) // blocks event loop
```
Fix
```java
.subscribeOn(Schedulers.boundedElastic()) // offload blocking work
```

# Performance trade-off

Blocking
- More threads
- Higher memory usage
- Simpler debugging

Non-Blocking
- Fewer threads
- Better scalability under I/O wait
- Harder debugging + stack traces

# When to choose
Choose MVC if

- CRUD app
- Traditional JPA
- No extreme concurrency needs

Choose WebFlux if
- High I/O latency
- Streaming APIs
- 10k+ concurrent connections
- [[Microservices]] gateway

# Interview angles

- WebFlux ≠ faster always
- Throughput gain comes from reducing thread waiting
- CPU-bound workloads don’t benefit much
- Mixing blocking + reactive is anti-pattern

# 2–5 min revision summary

Blocking → thread waits → simple → limited scalability by thread pool.
Non-Blocking → event loop → async pipeline → high concurrency.
MVC = Servlet + blocking stack.
WebFlux = Reactive + non-blocking stack.
Biggest mistake → blocking calls inside reactive pipeline.
