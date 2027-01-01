# 1. What is the difference between Filter, Interceptor, and AOP in Spring?

They operate at different layers of request processing.

Filter (Servlet level):

- Part of servlet container
- Runs before Spring MVC
- Works on raw request/response

public class LoggingFilter implements Filter {
    public void doFilter(...) { /* pre/post processing */ }
}

Interceptor (Spring MVC level):

- Works after DispatcherServlet
- Handler-specific (controller level)
- Can access handler info

public class MyInterceptor implements HandlerInterceptor {
    public boolean preHandle(...) { return true; }
}

AOP (method level):

- Cross-cutting concerns at business logic level
- Works via proxies

@Around("execution(* com.app.service.*.*(..))")

Senior insight:

- Filter → request/response transformation (auth, logging)
- Interceptor → request lifecycle control (auth, metrics)
- AOP → business logic cross-cutting (transactions, auditing)

# 2. When should you use Filter vs Interceptor vs AOP?

Use Filter when:

- Need to modify request/response globally
- Work outside Spring (e.g., encoding, CORS)

Use Interceptor when:

- Need controller-level logic
- Access handler mapping

Use AOP when:

- Apply logic across services
- No dependency on HTTP layer

Senior insight:
Choose based on _layer_, not convenience—mixing layers leads to tight coupling.

# 3. What is @ControllerAdvice and how does it work?

Provides global exception handling and cross-cutting logic for controllers.

@ControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException.class)  
    public ResponseEntity<String> handle(Exception ex) {  
        return ResponseEntity.status(500).body("Error");  
    }  
}

Applies to all controllers.

Senior insight:
Centralizes error handling → avoids duplication and ensures consistent API responses.

# 4. How does exception resolution flow work in Spring MVC?

Flow:

1. Controller throws exception
2. HandlerExceptionResolver chain invoked
3. @ExceptionHandler methods checked
4. Default resolvers if not handled

Senior insight:
Custom @ControllerAdvice overrides default behavior—be careful not to swallow important exceptions.

# 5. What are best practices for global exception handling?

- Return structured error responses (code, message, traceId)
- Avoid exposing internal details
- Handle specific exceptions first

record ErrorResponse(String code, String message) {}

Senior insight:
Exception handling is part of API contract, not just error logging.

# 6. What is Spring WebFlux and how is it different from Spring MVC?

WebFlux is reactive, non-blocking framework.

Spring MVC:

- Blocking
- Thread-per-request

WebFlux:

- Non-blocking
- Event-loop model

Senior insight:
WebFlux is designed for high concurrency with fewer threads.

# 7. What are Mono and Flux?

Mono:

- Represents 0 or 1 element

Flux:

- Represents 0 to N elements (stream)

Mono<String> mono = Mono.just("A");
Flux<Integer> flux = Flux.range(1, 10);

Senior insight:
Mono = single async result, Flux = async stream.

# 8. How does backpressure work in WebFlux?

Backpressure allows consumer to control data rate.

Mechanism:

- Subscriber requests N items
- Publisher emits only requested amount

flux.subscribe(new BaseSubscriber<>() {
    protected void hookOnSubscribe(Subscription s) {
        request(1);
    }
});

Senior insight:
Prevents overwhelming slow consumers → critical in streaming systems.

# 9. What are Schedulers in WebFlux?

Schedulers control execution threads.

Common:

- parallel() → CPU-bound
- boundedElastic() → blocking tasks
- single()

Mono.fromCallable(() -> blockingCall())
    .subscribeOn(Schedulers.boundedElastic());

Senior insight:
Never block event-loop threads → always offload blocking work.

# 10. What happens if you block in WebFlux?

Blocking call:

- Freezes event-loop thread
- Reduces throughput drastically

Example mistake:

Thread.sleep(1000); // bad

Senior insight:
One blocked thread in event-loop = many requests stalled.

# 11. What is the thread model difference between Servlet and WebFlux?

Servlet (Spring MVC):

- Thread-per-request
- Each request occupies a thread until completion

WebFlux:

- Few event-loop threads
- Non-blocking, async processing

Senior insight:
Servlet scales with threads; WebFlux scales with events.

# 12. When should you use WebFlux over Spring MVC?

Use WebFlux when:

- High concurrency (thousands of requests)
- I/O-bound operations (DB, APIs)
- Streaming data

Avoid when:

- Mostly CPU-bound
- Blocking libraries dominate

Senior insight:
Reactive only helps if the entire stack is non-blocking.

# 13. Can you mix blocking and reactive code?

Yes, but blocking must be offloaded.

Mono.fromCallable(() -> blocking())
    .subscribeOn(Schedulers.boundedElastic());

Senior insight:
Mixing improperly defeats purpose of reactive model.

# 14. What is functional routing in WebFlux?

Alternative to annotation-based controllers.

RouterFunction<ServerResponse> route =
    route(GET("/hello"), req -> ok().bodyValue("Hello"));

Senior insight:
Functional style is more flexible, but less common in enterprise apps.

# 15. How does request processing work in WebFlux?

Flow:

1. Request received on event-loop
2. Routed to handler
3. Returns Mono/Flux
4. Response written asynchronously

Senior insight:
Everything is non-blocking pipeline.

# 16. What are common pitfalls in WebFlux?

- Blocking calls
- Incorrect scheduler usage
- Ignoring backpressure
- Mixing imperative + reactive poorly

Senior insight:
Reactive complexity is high—discipline required.

# 17. How do you debug reactive pipelines?

Tools:

- log()
- doOnNext()
- checkpoint()

flux.log().subscribe();

Senior insight:
Debugging is harder due to async flow—instrument early.

# 18. What is cold vs hot publisher?

Cold:

- Starts on subscription
- Each subscriber gets fresh data

Hot:

- Emits regardless of subscribers

Senior insight:
Cold = typical API calls; Hot = real-time streams.

# 19. How does error handling work in WebFlux?

Operators:

- onErrorReturn
- onErrorResume

mono.onErrorResume(ex -> Mono.just("fallback"));

Senior insight:
Errors are part of stream, not exceptions thrown up the stack.

# 20. What are best practices for choosing between MVC and WebFlux?

- MVC for simplicity and blocking workloads
- WebFlux for high concurrency + non-blocking stack
- Avoid premature reactive adoption

Senior insight:
Reactive is not “better”—it’s a different trade-off between complexity and scalability.
