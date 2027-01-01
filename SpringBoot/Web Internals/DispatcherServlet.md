Front Controller of Spring MVC — central entry point that routes every HTTP request to the correct handler.
# What it is

A Servlet that coordinates request handling workflow in Spring MVC.

Registered automatically in [[SpringBoot/Spring Boot]] when `spring-boot-starter-web` is present.

# Request Flow

Client → DispatcherServlet → HandlerMapping → Controller → Service → Response → ViewResolver (if MVC view) → Client

# Core Responsibilities

- Receives all HTTP requests
- Finds matching controller via `HandlerMapping`
- Invokes handler using `HandlerAdapter`
- Handles exceptions via `HandlerExceptionResolver`
- Resolves views via `ViewResolver`
- Writes response

# Internal Components

- `HandlerMapping` → maps URL to controller
- `HandlerAdapter` → invokes controller method
- `HandlerInterceptor` → pre/post processing
- `ViewResolver` → resolves view templates
- `HandlerExceptionResolver` → [[Exception Handling|exception handling]]

# Simplified Internal Flow
```java
doDispatch(request, response)
  → getHandler()
  → getHandlerAdapter()
  → applyPreHandle()
  → invokeHandler()
  → applyPostHandle()
  → processDispatchResult()
```

# In REST APIs
ViewResolver not used.
Response body written via `HttpMessageConverter` (JSON/XML).

# Spring Boot Auto Configuration
Auto-configured by Spring Boot via MVC auto-config.
No manual servlet registration needed.

# DispatcherServlet vs WebFlux
Spring MVC → DispatcherServlet (Servlet API, blocking)
Spring [[WebFlux]] → DispatcherHandler (reactive, non-blocking)

# Senior insights
- It is stateless and thread-safe
- Heavy customization possible via MVC config
- Central point for request lifecycle debugging
- Interceptors run inside DispatcherServlet, filters run outside

# Common mistake
Confusing filters with interceptors — filters execute before DispatcherServlet.
# 2–5 min revision summary

DispatcherServlet = Front Controller of Spring MVC.
Handles routing, execution, exception handling, and response resolution.
Delegates to HandlerMapping + HandlerAdapter.
Auto-configured in Spring Boot.
Core of request processing lifecycle.
