[[Interview Questions Java]]
- What is IoC in Spring?
    Inversion of Control means container manages object lifecycle and dependencies.
    Objects don’t create dependencies; container injects them.
    
- What is [[Dependency Injection]]?
    Mechanism where dependencies are provided externally.
    Promotes loose coupling and testability.
    
- Constructor vs Field injection?
    Constructor injection ensures immutability and mandatory dependencies.
    Field injection breaks testability and hides dependencies.
    
- What is ApplicationContext?
    Spring container responsible for [[Bean Lifecycle|bean lifecycle]] and configuration.
    Extends BeanFactory with advanced features like events and AOP.
    
- BeanFactory vs ApplicationContext?
    BeanFactory is basic container.
    ApplicationContext adds AOP, i18n, event propagation, eager initialization.
    
- What is Bean lifecycle?
    Instantiate → Populate → BeanNameAware → PostConstruct → Ready → PreDestroy.
    Custom hooks via BeanPostProcessor.
    
- What is BeanPostProcessor?
    Allows modification of bean before/after initialization.
    Used heavily in AOP and proxy creation.
    
- What is @Configuration?
    Indicates class defines bean definitions.
    Processed by CGLIB to maintain singleton semantics.
    
- Why @Configuration classes are proxied?
    To ensure internal @Bean calls return managed singleton beans.
    Prevents new instance creation.
    
- What is @ComponentScan?
    Scans packages for stereotype annotations.
    Registers them as beans.
    
- What is stereotype annotations?
    @Component, @Service, @Repository, @Controller.
    Semantic markers for role classification.
    
- What is difference between @Component and @Bean?
    @Component is class-level auto-detection.
    @Bean is method-level explicit bean creation.
    
- What is scope of bean?
    Singleton (default), Prototype, Request, Session.
    Singleton is per container, not JVM.
    
- Is Spring singleton thread-safe?
    No by default.
    Thread safety depends on bean design.
    
- What is circular dependency?
    Two beans depend on each other.
    Constructor injection fails; field injection may succeed.
    
- Why constructor injection fails circular dependency?
    Because object cannot be created without full dependency resolution.
    
- What is @Primary?
    Marks preferred bean when multiple candidates exist.
    
- What is @Qualifier?
    Specifies exact bean to inject among multiple candidates.
    
- What is @Lazy?
    Delays bean initialization until first usage.
    
- What is Spring AOP?
    Proxy-based aspect-oriented programming.
    Used for cross-cutting concerns like logging, transactions.
    
- JDK proxy vs CGLIB?
    JDK uses interface-based proxy.
    CGLIB subclasses concrete class.
    
- When does Spring use CGLIB?
    When no interface is present or proxyTargetClass=true.
    
- What is self-invocation problem in AOP?
    Internal method call bypasses proxy.
    Advice not applied.
    
- What is @Transactional?
    Declarative transaction management annotation.
    Implemented via AOP proxy.
    
- Why @Transactional fails on private method?
    Proxy cannot intercept private methods.
    
- What is propagation in transactions?
    Defines behavior when transaction exists.
    Example: REQUIRED, REQUIRES_NEW.
    
- Difference between REQUIRED and REQUIRES_NEW?
    REQUIRED joins existing transaction.
    REQUIRES_NEW suspends and creates new one.
    
- What is isolation level?
    Defines visibility of transaction changes.
    Examples: READ_COMMITTED, SERIALIZABLE.
    
- What is rollback rule in Spring?
    By default rolls back on RuntimeException only.
    Checked exceptions don’t trigger rollback unless configured.
    
- Why @Transactional not working?
    Likely missing proxy (same class call), wrong visibility, or missing @EnableTransactionManagement.

31. What is @SpringBootApplication?
    Combination of @Configuration, [[@EnableAutoConfiguration]], @ComponentScan.
    Acts as primary bootstrap annotation.
    
32. What is AutoConfiguration?
    Spring Boot automatically configures beans based on classpath and properties.
    Driven by conditional annotations.
    
33. How does AutoConfiguration work internally?
    Uses spring.factories / AutoConfiguration.imports.
    Conditional classes activate based on environment and classpath.
    
34. What is @Conditional?
    Controls bean creation based on conditions.
    Used heavily in auto-config.
    
35. What is @ConditionalOnMissingBean?
    Creates bean only if no existing bean of same type exists.
    Allows override flexibility.
    
36. What is Spring Boot starter?
    Dependency descriptor bundling related libraries.
    Reduces manual dependency management.
    
37. What is embedded container in Boot?
    Tomcat, Jetty, Undertow embedded in application.
    No external server required.
    
38. How does Spring Boot externalized configuration work?
    Supports properties from application.yml, env vars, system props.
    Has defined priority order.
    
39. What is @ConfigurationProperties?
    Binds hierarchical properties to POJO.
    Type-safe configuration binding.
    
40. @Value vs @ConfigurationProperties?
    @Value for single property injection.
    @ConfigurationProperties for bulk structured config.
    
41. What is Actuator?
    Production-ready monitoring endpoints.
    Exposes health, metrics, info, env.
    
42. How to secure Actuator endpoints?
    Integrate with Spring Security.
    Restrict via management.endpoints.web.exposure.include.
    
43. What is Spring MVC DispatcherServlet?
    Front controller handling all HTTP requests.
    Delegates to handler mappings and adapters.
    
44. What is HandlerMapping?
    Maps HTTP request to controller method.
    Uses annotations like @RequestMapping.
    
45. What is HandlerAdapter?
    Executes controller method.
    Abstracts different controller types.
    
46. What is HttpMessageConverter?
    Converts request/response body to/from Java objects.
    E.g., JSON via Jackson.
    
47. How does content negotiation work?
    Based on Accept header, path extension, or parameter.
    Selects appropriate message converter.
    
48. What is difference between @RestController and @Controller?
    @RestController = @Controller + @ResponseBody.
    Returns JSON by default.
    
49. What is @ResponseBody?
    Writes method return directly to HTTP response body.
    
50. What is @ControllerAdvice?
    Global exception and binding handler.
    Applies cross-cutting MVC logic.
    
51. What is @ExceptionHandler?
    Handles specific exceptions in controller or globally.
    
52. How does validation work in Spring?
    Uses JSR-380 (Bean Validation).
    Triggered via @Valid annotation.
    
53. What is BindingResult?
    Holds validation errors.
    Must follow @Valid parameter.
    
54. What is Spring Data JPA?
    Abstraction over JPA repositories.
    Reduces boilerplate CRUD code.
    
55. What is JpaRepository?
    Extends PagingAndSortingRepository.
    Adds batch and flush operations.
    
56. What is derived query method?
    Query inferred from method name.
    Example: findByEmailAndStatus.
    
57. What is N+1 problem in JPA?
    One query loads parent, N queries load children.
    Caused by lazy relationships.
    
58. How to solve N+1 problem?
    Use fetch join, EntityGraph, or batch fetching.
    
59. What is first-level cache in Hibernate?
    Session-level cache.
    Automatically enabled per transaction.
    
60. What is second-level cache?
    Shared cache across sessions.
    Requires explicit configuration.

Spring + Spring Boot (61–90)

61. What is LazyInitializationException?
    Accessing lazy relation outside transaction.
    Session already closed.
    
62. Open Session In View — good or bad?
    Keeps session open during view rendering.
    Convenient but hides performance issues.
    
63. What is @EntityGraph?
    Specifies eager fetching dynamically.
    Avoids modifying entity mapping.
    
64. What is optimistic locking?
    Uses version field to detect concurrent updates.
    
65. What is pessimistic locking?
    Database-level lock on rows.
    Prevents concurrent modification.
    
66. What is @Version?
    Enables optimistic locking using version column.
    
67. What is transaction synchronization?
    Coordinates transaction lifecycle with resource management.
    
68. What is PlatformTransactionManager?
    Core abstraction managing transactions.
    
69. Difference between DataSourceTransactionManager and JpaTransactionManager?
    One manages JDBC directly.
    Other integrates with JPA EntityManager.
    
70. What is reactive Spring WebFlux?
    Non-blocking reactive web framework.
    Uses Project Reactor.
    
71. MVC vs WebFlux?
    MVC is blocking, thread-per-request.
    WebFlux is non-blocking, event-loop model.
    
72. When not to use WebFlux?
    If backend is blocking (JPA/JDBC).
    No benefit without non-blocking stack.
    
73. What is Mono and Flux?
    Mono = 0/1 async result.
    Flux = 0..N async stream.
    
74. What is backpressure in Reactor?
    Consumer controls producer rate.
    Prevents overload.
    
75. What is filter vs interceptor?
    Filter at servlet level.
    Interceptor at Spring MVC level.
    
76. What is OncePerRequestFilter?
    Ensures filter executes once per request lifecycle.
    
77. What is Spring Security filter chain?
    Chain of filters handling authentication and authorization.
    
78. How does authentication work in Spring Security?
    AuthenticationManager validates credentials.
    Stores result in SecurityContext.
    
79. What is SecurityContext?
    Holds Authentication object per thread.
    
80. What is CSRF protection?
    Prevents cross-site request forgery using token validation.
    
81. What is stateless authentication?
    No server session; token-based (JWT).
    Scales better.
    
82. What is method-level security?
    Authorization at method level via @PreAuthorize.
    
83. What is password encoding?
    Uses BCryptPasswordEncoder to hash passwords.
    
84. Why not store plain passwords?
    Security risk if DB compromised.
    
85. What is CORS?
    Cross-Origin Resource Sharing policy enforcement.
    
86. How to enable CORS globally?
    Use WebMvcConfigurer or @CrossOrigin.
    
87. What is profile in Spring?
    Environment-specific bean activation.
    
88. What is @Profile?
    Activates bean only for specific profile.
    
89. What is CommandLineRunner?
    Runs logic after application startup.
    
90. What is ApplicationRunner?
    Similar to CommandLineRunner but supports arguments abstraction.

Spring + Spring Boot (91–120)

91. What is DevTools?
    Auto-restart and live reload for development.
    
92. What is Spring Boot fat jar?
    Executable jar containing dependencies.
    
93. What is layered jar?
    Optimized Docker layering for caching.
    
94. What is graceful shutdown?
    Waits for in-flight requests before termination.
    
95. How does Boot manage logging?
    Uses Logback by default.
    
96. What is logging level hierarchy?
    TRACE < DEBUG < INFO < WARN < ERROR.
    
97. What is custom auto-configuration?
    Create conditional configuration module.
    
98. How to override auto-configured bean?
    Define custom bean of same type.
    
99. What is @Import?
    Imports additional configuration classes.
    
100. What is @Enable* annotation pattern?
    Meta-annotation that imports configuration.
    
101. What is BeanFactoryPostProcessor?
    Modifies bean definitions before instantiation.
    
102. What is difference from BeanPostProcessor?
    BeanFactoryPostProcessor works on definitions.
    BeanPostProcessor works on instances.
    
103. What is prototype scope limitation?
    Container doesn’t manage full lifecycle after creation.
    
104. What is request scope bean injection issue?
    Injecting into singleton requires proxy mode.
    
105. What is scoped proxy?
    Proxy that resolves actual scoped bean at runtime.
    
106. What is @RefreshScope?
    Allows runtime refresh of bean properties.
    
107. What is Spring Cloud Config?
    Centralized configuration server.
    
108. What is Circuit Breaker?
    Prevents cascading failures.
    Implemented via Resilience4j.
    
109. What is Retry mechanism?
    Retries failed calls with backoff strategy.
    
110. What is bulkhead pattern?
    Isolates resources to limit failure impact.
    
111. What is Spring Boot test slice?
    Loads partial context (e.g., @WebMvcTest).
    
112. What is @MockBean?
    Replaces bean in test context with mock.
    
113. What is TestRestTemplate?
    Simplified REST client for integration tests.
    
114. What is HikariCP?
    Default high-performance JDBC connection pool.
    
115. What is connection leak?
    Connection not returned to pool.
    
116. How to detect slow queries?
    Enable SQL logging and metrics.
    
117. What is Flyway?
    Database migration tool.
    
118. What is Liquibase?
    Alternative DB migration framework.
    
119. What is actuator health indicator?
    Reports subsystem health status.
    
120. What is liveness vs readiness probe?
    Liveness checks app alive.
    Readiness checks app ready to serve traffic.

Spring + Spring Boot (121–150)

121. What is AOT in Spring Boot 3?
    Ahead-of-time processing for native image.
    
122. What is GraalVM native image?
    Compiles app into native executable.
    Fast startup, low memory.
    
123. What is problem with reflection in native image?
    Requires explicit configuration.
    
124. What is dependency management in Boot?
    Managed via spring-boot-dependencies BOM.
    
125. What is layered architecture in Spring app?
    Controller → Service → Repository separation.
    
126. What is DTO pattern?
    Separate API model from entity model.
    
127. Why not expose JPA entities directly?
    Leads to lazy issues and tight coupling.
    
128. What is MapStruct?
    Compile-time DTO mapper.
    
129. What is transactional boundary best practice?
    Place @Transactional at service layer.
    
130. What is readOnly transaction?
    Optimizes for read operations; may skip dirty checking.
    
131. What is propagation SUPPORTS?
    Joins if exists, otherwise non-transactional.
    
132. What is NEVER propagation?
    Fails if transaction exists.
    
133. What is MANDATORY propagation?
    Requires existing transaction.
    
134. What is difference between @RestControllerAdvice and @ControllerAdvice?
    RestControllerAdvice automatically applies @ResponseBody.
    
135. What is problem with large application context?
    Slow startup and memory overhead.
    
136. How to reduce startup time?
    Lazy initialization and remove unused auto-config.
    
137. What is conditional bean loading?
    Beans created only if conditions satisfied.
    
138. What is BeanDefinition?
    Metadata describing bean configuration.
    
139. What is environment abstraction?
    Access to property sources and profiles.
    
140. What is WebClient?
    Reactive non-blocking HTTP client.
    
141. RestTemplate status?
    Deprecated for new development.
    
142. What is blocking call in reactive app?
    Calling JDBC or Thread.sleep blocks event loop.
    
143. What is [[SpringBoot/Spring Boot]] banner?
    Startup ASCII banner; cosmetic feature.
    
144. What is [[Actuator|actuator]] metrics backend?
    [[Micrometer|Micrometer]] abstraction for monitoring systems.
    
145. What is tracing integration?
    [[Distributed Tracing|Distributed tracing]] via Sleuth / Micrometer Tracing.
    
146. What is context propagation in async calls?
    Passing security/logging context across threads.
    
147. What is ThreadPool[[TaskExecutor]]?
    Spring abstraction over ThreadPoolExecutor.
    
148. What is [[@Async]]?
    Runs method asynchronously using executor.
    
149. Why @Async fails sometimes?
    Self-invocation bypasses proxy.
    
150. Most common Spring Boot production mistake?
    Improper transaction boundaries and blocking calls under load.
