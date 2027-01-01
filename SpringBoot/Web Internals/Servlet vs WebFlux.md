Servlet = thread-per-request blocking model; [[WebFlux]] = event-loop non-blocking reactive model.

# Servlet (Spring MVC)

Based on Servlet API (Tomcat/Jetty)

Execution model

- 1 request → 1 thread
- Thread blocks during I/O
- Uses blocking drivers (JDBC, RestTemplate)

Strengths

- Simple mental model
- Mature ecosystem
- Easier debugging
- Works well for CRUD + JPA apps

Limitation

- High concurrency → many threads → memory overhead
- Thread pool exhaustion under heavy I/O wait

Controller example

`@GetMapping("/users") public List<User> getUsers() {     return service.findAll(); // blocking }`

# WebFlux

Based on Reactive Streams (Netty by default)

Execution model

- Small event-loop thread pool
- Non-blocking I/O
- Async pipeline (`Mono`, `Flux`)
- Requires non-blocking drivers (R2DBC, WebClient)

Strengths

- High concurrency
- Efficient under I/O-heavy workloads
- Better resource utilization

Limitation

- Harder debugging
- Steeper learning curve
- Blocking calls break scalability

Controller example

`@GetMapping("/users") public Flux<User> getUsers() {     return service.findAll(); // non-blocking }`

# Core Differences

Thread model

- Servlet → thread-per-request
- WebFlux → event-loop

I/O

- Servlet → blocking
- WebFlux → non-blocking

Backpressure

- Servlet → no reactive backpressure
- WebFlux → supports backpressure

Driver requirement

- Servlet → JDBC
- WebFlux → R2DBC (for full benefit)

# Critical Senior Insight

WebFlux only scales if the entire stack is non-blocking.
Using JDBC inside WebFlux blocks event-loop → worse than MVC.

# When to choose

Choose Servlet if

- Traditional JPA stack
- Moderate traffic
- Simpler architecture

Choose WebFlux if

- High I/O latency
- Streaming APIs
- Gateway service
- 10k+ concurrent connections

# Interview trap

WebFlux ≠ automatically faster.
It improves scalability under I/O wait, not CPU-heavy tasks.

# 2–5 min revision summary

Servlet = blocking, thread-per-request, simple.
WebFlux = non-blocking, event-loop, reactive pipeline.
MVC good for standard CRUD apps.
WebFlux good for high-concurrency I/O-heavy systems.
Never mix blocking calls in reactive stack.
