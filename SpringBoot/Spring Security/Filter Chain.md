Chain-of-responsibility pattern that processes HTTP requests before they reach the controller.
# What it is
A sequence of Servlet `Filter`s executed in order for every incoming request.

In [[SpringBoot/Spring Boot]] → built on Servlet API filter mechanism.

# Execution Flow
Client → Filter1 → Filter2 → Filter3 → [[DispatcherServlet]] → Controller
Response flows back through same chain in reverse order.

# Core interface

```java
public interface Filter {
    void doFilter(
        ServletRequest request,
        ServletResponse response,
        FilterChain chain
    );
}
```
`chain.doFilter()` → passes control to next filter.

# Custom Filter Example
```java
@Component
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(
        ServletRequest request,
        ServletResponse response,
        FilterChain chain
    ) throws IOException, ServletException {

        long start = System.currentTimeMillis();
        chain.doFilter(request, response);
        System.out.println("Time: " + (System.currentTimeMillis() - start));
    }
}
```
# Ordering Filters
```java
@Order(1)
@Component
class AuthFilter implements Filter {}
```

Lower order → higher priority.

Or register explicitly:
```java
@Bean
public FilterRegistrationBean<AuthFilter> filter() {
    FilterRegistrationBean<AuthFilter> bean = new FilterRegistrationBean<>();
    bean.setFilter(new AuthFilter());
    bean.setOrder(1);
    return bean;
}
```
# Spring Security Filter Chain
Security uses its own internal filter chain (`DelegatingFilterProxy`)
All authentication, authorization, CSRF handled inside this chain.

Important → Security filters execute before controller logic.

# Filters vs Interceptors
Filter

- Servlet level
- Works before DispatcherServlet
- Can modify request/response

Interceptor

- Spring MVC level
- Works after DispatcherServlet
- Handler-specific logic

# When to use Filter
- Logging
- Authentication (low-level)
- CORS
- Compression
- Request wrapping

# Senior insights

- Always call `chain.doFilter()` unless intentionally blocking
- Avoid heavy blocking logic inside filters
- Be careful with request/response wrapping
- Order matters critically in security scenarios

# 2–5 min revision summary

Filter Chain = servlet-level request processing pipeline.
Implements chain-of-responsibility.
Executes before controller.
Order defines execution priority.
Spring Security heavily relies on filter chain mechanism.
