# ☕ Core Java

## What is the internal working of HashMap? How does it handle collisions? When does treeification happen (LinkedList → TreeNode at threshold 8)?
- Think of it as multiple buckets (array); key is converted to a number (hash) to decide which bucket it goes into
- If two keys land in same bucket (collision), they form a chain (LinkedList)
- If chain grows too big (≥ 8) and map is large enough (≥ 64 buckets), it converts into a Red-Black Tree for faster search
- When map gets ~75% full, it resizes (doubles buckets) and redistributes entries
- Average operations are O(1), but too many collisions degrade performance (O(n) → O(log n) after treeification)

## ArrayList vs LinkedList — internal structure, time complexities, when to use which?
- **Internal structure**
    - ArrayList → dynamic array (contiguous memory)
    - LinkedList → doubly linked nodes (prev + next pointers)
- **Access time**
    - ArrayList → O(1) (direct index access)
    - LinkedList → O(n) (traverse from head/tail)
- **Insert/Delete**
    - ArrayList → O(n) (shifting elements)
    - LinkedList → O(1) (pointer change, if node known)
- **Memory & cache**
    - ArrayList → less memory, cache-friendly
    - LinkedList → more memory (extra pointers), poor cache locality
- **When to use**
    - ArrayList → read-heavy, frequent access by index
    - LinkedList → frequent insert/delete in middle, less random access usage

## What are the new features introduced in Java 8? (Streams, Lambdas, Optional, default methods, Functional interfaces)
- **Lambda expressions** → write functions inline (`(a,b) -> a+b`), removes boilerplate, enables functional style
- **Streams API** → process collections declaratively (`filter/map/reduce`), supports lazy + parallel processing
- **Functional interfaces** → single abstract method interfaces (e.g., `Runnable`, `Comparator`), backbone for lambdas
- **Default & static methods in interfaces** → add method implementations in interfaces without breaking existing code
- **Optional** → container to avoid null checks, reduces `NullPointerException` (`Optional.ofNullable(x).orElse(...)`)

## What is the difference between Comparable and Comparator?
- **Purpose**
    - Comparable → defines _natural/default sorting_ inside the class
    - Comparator → defines _custom/external sorting_ outside the class
- **Method**
    - Comparable → `compareTo(T o)`
    - Comparator → `compare(T o1, T o2)`
- **Location**
    - Comparable → implemented by the class itself
    - Comparator → separate class / lambda
- **Flexibility**
    - Comparable → only one sorting logic
    - Comparator → multiple sorting strategies possible
- **Usage**
    - Comparable → `Collections.sort(list)`
    - Comparator → `Collections.sort(list, comparator)` or `list.sort(...)`
```java
// Comparable
class Emp implements Comparable<Emp> {
    public int compareTo(Emp e) { return this.id - e.id; }
}

// Comparator
Comparator<Emp> byName = (a, b) -> a.name.compareTo(b.name);
```

## Explain volatile, synchronized, and ReentrantLock. When would you choose one over the other?
- **volatile** → guarantees _visibility only_ (one thread’s update is immediately visible to others), no locking, no atomicity → use for simple flags/state (`stop = true`)
- **synchronized** → provides _mutual exclusion + visibility_ via intrinsic lock (monitor), blocks threads → use for simple critical sections and when simplicity/readability matters
- **ReentrantLock** → explicit lock with _advanced control_ (tryLock, fairness, interruptible, timeout), same guarantees as synchronized → use in complex concurrency scenarios
- **Performance/behavior**
    - volatile → fastest, no blocking, but unsafe for compound ops (`count++`)
    - synchronized → blocking, JVM optimized, simpler but less flexible
    - ReentrantLock → slightly more overhead but more scalable/control
- **When to choose**
    - volatile → only visibility needed, no race condition risk
    - synchronized → basic thread safety, low complexity
    - ReentrantLock → need fine-grained control (timeouts, deadlock handling, multiple conditions)

## What is the difference between String, StringBuilder, and StringBuffer?
- **Mutability**
    - String → immutable (new object on every change)
    - StringBuilder / StringBuffer → mutable (modify same object)
- **Thread safety**
    - String → safe due to immutability
    - StringBuilder → not thread-safe (no synchronization)
    - StringBuffer → thread-safe (methods synchronized)
- **Performance**
    - String → slow for frequent changes (creates new objects)
    - StringBuilder → fastest (no locking)
    - StringBuffer → slower than Builder (locking overhead)
- **Use case**
    - String → constants, read-heavy, rarely modified
    - StringBuilder → single-threaded string manipulation (loops, concat)
    - StringBuffer → multi-threaded scenarios needing safe mutation
```java
// String
String s = "a";
s = s + "b"; // creates new object

// StringBuilder
StringBuilder sb = new StringBuilder("a");
sb.append("b"); // same object

// StringBuffer
StringBuffer sbf = new StringBuffer("a");
sbf.append("b"); // same object, thread-safe
```

## Explain the Java Memory Model — heap, stack, metaspace, GC generations.
- **Stack (per thread)** → stores method calls, local variables, references; fast LIFO memory, automatically freed when method ends
- **Heap (shared)** → stores all objects/instances; managed by GC, main area where memory issues (OOM, leaks) happen
- **Metaspace** → stores class metadata (class structure, methods), replaced PermGen; grows dynamically using native memory
- **GC Generations** → Heap split into Young (Eden + Survivor) and Old; short-lived objects die in Young (minor GC), long-lived move to Old (major/full GC)
- **Flow (how it works)** → objects created in Eden → survive → move to Survivor → promoted to Old → GC cleans unreachable objects using reachability analysis, optimizing for short-lived object patterns

## What are functional interfaces? Name a few from java.util.function.
- Interface with **exactly one abstract method (SAM)** → can be used with lambdas; may have multiple default/static methods
- Enables **functional programming style** (pass behavior as parameter)
- **Common from java.util.function**
    - `Function<T,R>` → takes input, returns output (`T → R`)
    - `Predicate<T>` → returns boolean (used in filtering)
    - `Consumer<T>` → takes input, no return (side effects)
    - `Supplier<T>` → no input, returns value
    - `UnaryOperator<T>` → `T → T` (same type transform)
    - `BinaryOperator<T>` → `(T,T) → T`

## What is the difference between parallelStream() and stream()? When should you avoid parallelStream()?
- **Execution**
    - `stream()` → sequential, single thread
    - `parallelStream()` → splits data, runs on multiple threads (ForkJoinPool)
- **Performance**
    - `stream()` → predictable, low overhead
    - `parallelStream()` → faster only for large, CPU-heavy, independent tasks (otherwise overhead can hurt)
- **Ordering & side effects**
    - `stream()` → maintains order
    - `parallelStream()` → order not guaranteed (unless forced), unsafe with shared mutable state
- **When to avoid `parallelStream()`**
    - Small datasets (thread overhead > benefit)
    - I/O or blocking tasks (threads get wasted)
    - Shared mutable state / side effects (race conditions)
    - Strict ordering required
    - Limited CPU / already multi-threaded system (thread contention)

## How does CompletableFuture work? How is it different from Future?
- **Core idea**
    - Future → placeholder for async result, but _blocking get()_ and no chaining
    - CompletableFuture → non-blocking, composable async pipeline (callbacks + chaining)
- **How CompletableFuture works**
    - Runs tasks asynchronously (default **ForkJoinPool**) → once result ready, triggers dependent stages (`thenApply`, `thenAccept`, etc.)
    - Supports chaining + combining multiple tasks + manual completion
- **Capabilities**
    - Future → check done, cancel, blocking `get()`
    - CompletableFuture → chaining, parallel composition (`allOf/anyOf`), exception handling (`exceptionally`), non-blocking callbacks
- **Threading**
    - Future → typically tied to executor task
    - CompletableFuture → flexible (sync, async, custom executor)
- **When to use**
    - Future → simple async + blocking acceptable
    - CompletableFuture → complex workflows, parallel APIs, reactive-style programming
```java
// CompletableFuture
CompletableFuture.supplyAsync(() -> "Hello")
    .thenApply(s -> s + " World")
    .thenAccept(System.out::println);

// Future (blocking)
Future<String> f = executor.submit(() -> "Hello");
String result = f.get(); // blocks
```

# 🌱 Spring Core / Spring Boot
## What happens when springboot application starts?
- **Entry point** → `main()` calls `SpringApplication.run()` which bootstraps the framework and detects app type (web/non-web)
- **Environment setup** → loads configs (`application.properties/yaml`), profiles, and prepares Environment (property resolution)
- **Context creation** → creates and initializes **ApplicationContext** (IoC container)
- **Auto-configuration** → based on classpath + configs, Spring auto-configures beans (via `@EnableAutoConfiguration`)
- **Component scanning & bean creation** → scans packages, creates beans, injects dependencies, applies AOP/proxies
- **Embedded server start** → starts server like Tomcat (for web apps) and maps controllers
- **Lifecycle callbacks** → runs `CommandLineRunner` / `ApplicationRunner`, app is ready to serve requests

## What does @SpringBootApplication do internally?
**@SpringBootApplication** is a meta-annotation that bundles three core behaviors: **@Configuration** (marks the class as a source of bean definitions, like Java-based config), **@EnableAutoConfiguration** (triggers Spring Boot’s auto-config to create beans based on classpath + properties via conditional configs), and **@ComponentScan** (scans the current package and sub-packages to detect `@Component`, `@Service`, `@Repository`, `@Controller` and register them as beans), so in one annotation it sets up configuration, automatic bean wiring, and package scanning to bootstrap the application with minimal manual setup.

## Explain how Spring Boot's auto-configuration works. How would you disable a specific auto-configuration?
- **How it works**
    - Uses **@EnableAutoConfiguration** → loads config classes from `META-INF/spring.factories` (or `AutoConfiguration.imports` in newer versions)
    - Each auto-config class is guarded by **conditional annotations** like `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`
    - Based on classpath + existing beans + properties → Spring decides whether to create/configure beans (e.g., if JDBC driver present → configure DataSource)
- **Key idea**
    - “Configure only if needed and not already defined” → avoids overriding user-defined beans
- **Disable specific auto-configuration**
    - Using annotation and application.properties
```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
```
```java
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

## What is the difference between @Component, @Service, @Repository, and @Controller?
- **Core idea**
    - All are **stereotypes of @Component** → used for component scanning and bean creation; difference is mainly semantic + some extra behavior
- **@Component**
    - Generic bean, no specific role → used when class doesn’t fit other stereotypes
- **@Service**
    - Represents **business logic layer** → adds clarity for service-level operations (no extra behavior by default, but used for AOP, transactions)
- **@Repository**
    - Represents **data access layer (DAO)** → adds **exception translation** (converts DB exceptions to Spring’s DataAccessException hierarchy)
- **@Controller**
    - Represents **web layer (MVC)** → handles HTTP requests, returns views (use `@RestController` for REST APIs)
- **When to use**
    - @Component → utility/helper
    - @Service → business logic
    - @Repository → DB interaction
    - @Controller → request handling layer

## What is the difference between @Controller and @RestController?
- **Core difference**
    - `@Controller` → returns **view (HTML/JSP)** by default
    - `@RestController` → returns **data (JSON/XML)** directly
- **How it works**
    - `@Controller` → needs `@ResponseBody` on methods to return JSON
    - `@RestController` → internally = `@Controller + @ResponseBody` (applied to all methods)
- **Use case**
    - `@Controller` → traditional MVC apps (UI rendering)
    - `@RestController` → REST APIs (microservices/backend)
```java
// Controller (view)
@Controller
class MyController {
    @GetMapping("/home")
    public String home() {
        return "home"; // resolves to view
    }
}

// RestController (JSON)
@RestController
class MyRestController {
    @GetMapping("/data")
    public String data() {
        return "Hello"; // returned as response body
    }
}
```
## What are the types of Dependency Injection in Spring? Which is preferred and why?
**Dependency Injection in Spring Framework**
- **Types**
    - **Constructor Injection** → dependencies passed via constructor (object created fully initialized)
    - **Setter Injection** → dependencies set via setters (optional / changeable later)
    - **Field Injection** → directly inject into fields using `@Autowired` (no constructor/setter)
- **Preferred: Constructor Injection**
    - Ensures **immutability + mandatory dependencies enforced at compile time**
    - Easier to **unit test (no reflection/mocking issues)**
    - Prevents partially initialized objects → safer design
- **When others are used**
    - Setter → optional dependencies / reconfiguration
    - Field → quick/legacy code (not recommended in production-grade design)
```java
// Constructor Injection (preferred)
@Service
class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

## What is an IoC container? Difference between BeanFactory and ApplicationContext?
**Inversion of Control container in Spring Framework** = core container that **creates, wires, and manages beans** (objects) instead of you doing `new`, handling lifecycle + dependency injection.

- **BeanFactory vs ApplicationContext**
    - **BeanFactory** → basic IoC container, **lazy initialization** (creates beans only when requested), minimal features
    - **ApplicationContext** → advanced container (extends BeanFactory), **eager initialization** (creates singletons at startup), production-ready
- **Extra features in ApplicationContext**
    - AOP support, event publishing, internationalization (i18n), resource loading, environment/property support
- **When to use**
    - BeanFactory → rarely used (memory-constrained or very simple cases)
    - ApplicationContext → standard choice in almost all real applications

## What is the Bean lifecycle in Spring? Explain @PostConstruct and @PreDestroy.
**Spring Bean Lifecycle**
- **Lifecycle flow**
    - Bean instantiated → dependencies injected → **@PostConstruct** runs → bean ready for use → on shutdown **@PreDestroy** runs → bean destroyed
- **@PostConstruct**
    - Runs **after dependency injection** → used for initialization logic (e.g., open connections, pre-load data)
- **@PreDestroy**
    - Runs **before bean destruction** → used for cleanup (e.g., close resources, release connections)
```java
@Component
class MyBean {

    @PostConstruct
    public void init() {
        System.out.println("Bean initialized");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean destroyed");
    }
}
```
## What are Spring Profiles? How do you activate a profile?
**Spring Profiles** let you define **environment-specific configurations** (e.g., dev/test/prod) so only the relevant beans/configs are loaded at runtime.

- **How it works**
    - Use `@Profile("dev")` on beans/config classes → loaded only when that profile is active
    - Different configs per env (DB, cache, logging, etc.)

## How do you manage configurations across environments (dev/staging/prod)? (application-{profile}.properties, Spring Cloud Config)
- **Local profile-based configs**
    - Use `application-{profile}.properties/yaml` (e.g., `application-dev.yml`, `application-prod.yml`) → Spring loads based on active profile
    - Common config in `application.yml`, overrides in profile files
- **Activation**
    - `spring.profiles.active=dev` (or env variable / command line) → switches environment without code change
- **Centralized config (Spring Cloud Config)**
    - External config server stores configs (Git, etc.) → multiple services fetch configs at startup
    - Enables **dynamic updates, versioning, centralized management**
- **Best practice (prod-grade)**
    - Use profiles for basic separation
    - Use config server for microservices/distributed systems
    - Keep secrets external (env vars / vault), not in code
- **Why this approach**
    - Clean separation of environments, scalable config management, avoids hardcoding and redeployments for config changes
## What is @ConfigurationProperties? How does it differ from @Value?
- **Core difference**
    - `@ConfigurationProperties` → **binds group of properties to a POJO (type-safe, structured)**
    - `@Value` → **injects single property value (string-based, manual parsing)**
- **Usage style**
    - `@ConfigurationProperties` → clean, scalable for large configs (supports nested objects, lists)
    - `@Value` → quick, good for 1–2 values
- **Type safety & validation**
    - `@ConfigurationProperties` → supports strong typing + validation (`@Validated`)
    - `@Value` → no type safety (conversion at runtime)
- **Maintainability**
    - `@ConfigurationProperties` → centralized config mapping, easy to manage
    - `@Value` → scattered across classes, harder to maintain at scale

## What is Spring Boot Actuator? Which endpoints are commonly used in production?
**Spring Boot Actuator** provides **production-ready monitoring & management endpoints** to inspect app health, metrics, configs, and runtime behavior over HTTP/JMX.

- **Common production endpoints**
    - `/actuator/health` → app + dependencies status (used by load balancers/k8s probes)
    - `/actuator/metrics` → JVM, CPU, memory, request metrics (integrates with monitoring tools)
    - `/actuator/info` → app metadata (version, build)
    - `/actuator/env` → environment properties (debugging config issues)
    - `/actuator/loggers` → view/change log levels at runtime
    - `/actuator/threaddump` → thread state analysis (debugging deadlocks)
    - `/actuator/httptrace` (or `/httpexchanges`) → recent HTTP requests
- **Production note**
    - Secure endpoints (Spring Security), expose only required ones (`management.endpoints.web.exposure.include`) to avoid leaking sensitive data

## How do you implement a custom health check using Actuator?
- Create a bean implementing **`HealthIndicator`** → override `health()` to return status (`UP/DOWN`) based on your logic (DB/API/cache check)
- Spring auto-detects it and exposes under `/actuator/health` as a named component
```java
@Component
public class MyHealthCheck implements HealthIndicator {
    @Override
    public Health health() {
        if (isServiceHealthy()) {
            return Health.up().withDetail("service", "OK").build();
        } else {
            return Health.down().withDetail("service", "Not reachable").build();
        }
    }
}
```
## What is lazy initialization in Spring Boot? When would you use it?
**Lazy Initialization in Spring Boot** means beans are **created only when first requested** instead of at startup (default eager); enabled via `@Lazy` on a bean or globally (`spring.main.lazy-initialization=true`).
- **Why use it**
    - Faster startup time (heavy beans like DB clients, external integrations created only when needed)
    - Useful in large apps or microservices where not all beans are always used
- **Trade-offs**
    - First request may be slower (bean creation happens then)
    - Can delay failure detection (errors appear at runtime, not startup)
- **When to use**
    - Optional/rarely used features, expensive initialization, improving startup performance (not for critical core beans)
## How do you optimize Spring Boot startup time in production?
- **Lazy initialization** → enable (`spring.main.lazy-initialization=true`) to defer heavy bean creation
- **Reduce auto-configuration** → exclude unused auto-configs to avoid unnecessary bean loading
- **Classpath cleanup** → remove unused dependencies (auto-config triggers based on classpath)
- **Use functional/config optimization** → prefer `@ConfigurationProperties` over scattered `@Value`, avoid excessive reflection-heavy configs
- **Switch to faster server/runtime** → use lighter setups (e.g., tune Tomcat threads, consider native image with GraalVM for extreme cases)
- **Parallel bean initialization** → Spring Boot 2.4+ supports parallel startup (improves large app startup)
- **Profile-based loading** → load only required beans/configs per environment
- **Avoid heavy work in init** → keep `@PostConstruct` / startup runners lightweight
- **Principal insight**
    - Biggest gains come from **reducing what gets initialized**, not just making initialization faster

## Explain @Scheduled. What is the difference between fixedRate and fixedDelay?
**@Scheduled** is used to run methods **periodically in background** (enable via `@EnableScheduling`), typically for jobs like cleanup, polling, batch tasks.

- **fixedRate vs fixedDelay**
    - `fixedRate` → runs at a **constant interval from start time** (next execution doesn’t wait for previous to finish → can overlap if task is slow)
    - `fixedDelay` → runs **after previous execution completes + delay** (no overlap, safer for dependent tasks)
```java
@Scheduled(fixedRate = 5000)  // every 5 sec from start
public void task1() {}

@Scheduled(fixedDelay = 5000) // 5 sec after previous finishes
public void task2() {}
```
## How does @Async work? What is the underlying thread pool? How do you configure it?
**@Async** runs a method **in a separate thread** via a proxy (enable with `@EnableAsync`), so the caller returns immediately (optionally with `Future/CompletableFuture`).

- **Underlying thread pool**
    - By default uses **SimpleAsyncTaskExecutor** → creates new threads (no real pooling, not ideal for prod)
    - If a `TaskExecutor` bean exists → Spring uses that instead (recommended)
```java
@Configuration
@EnableAsync
class AsyncConfig {

    @Bean("customExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(5);
        ex.setMaxPoolSize(10);
        ex.setQueueCapacity(100);
        ex.setThreadNamePrefix("async-");
        ex.initialize();
        return ex;
    }
}
```
```java
@Async("customExecutor")
public CompletableFuture<String> task() {
    return CompletableFuture.completedFuture("done");
}
```
**Key points**
- Works only on **public methods via Spring proxy (no self-invocation)**
- Avoid blocking calls inside async (wastes threads)
- Always define a proper thread pool in production to control concurrency

## What is @Retryable? How do you configure exponential backoff?
**@Retryable** automatically **retries a failed method** (e.g., transient network/DB errors) based on configured rules; enable via `@EnableRetry`, and Spring wraps the method with a proxy to re-invoke on specified exceptions.

- **Basic usage**
``` java
@Retryable(value = RuntimeException.class, maxAttempts = 3)
public void callService() {
    // retry on failure
}
```

- **Exponential backoff config**
``` java
@Retryable(
  value = RuntimeException.class,
  maxAttempts = 5,
  backoff = @Backoff(delay = 1000, multiplier = 2)
)
```
- delay = initial wait (1s) → then 2s → 4s → 8s… (exponential growth)
- **Optional recovery**
```java
@Recover
public void recover(RuntimeException ex) {
    // fallback logic after retries exhausted
}
```
- **When to use**
    - Transient failures (timeouts, network glitches), not for permanent errors (validation, logic bugs)

# 🗄️ JPA / Hibernate

## What is the difference between JPA and Hibernate?
- JPA → **specification (interface/standard)** for ORM
    - Hibernate → **implementation** of JPA (actual engine that does the work)
- **Role**
    - JPA → defines APIs like `EntityManager`, annotations (`@Entity`, `@Id`)
    - Hibernate → provides internal logic (SQL generation, caching, dirty checking)
- **Portability**
    - JPA → vendor-independent (can switch implementations like EclipseLink)
    - Hibernate → vendor-specific features (not portable if used directly)
- **Usage**
    - Typically use JPA APIs → Hibernate runs underneath as default provider in Spring Boot
- **Key insight**
    - Think: **JPA = contract, Hibernate = implementation**

## Explain the N+1 problem. How do you solve it? (@EntityGraph, JOIN FETCH, batch fetching)
- **What happens**
    - 1 query fetches parent list, then **N additional queries** fetch each child → total = N+1 queries → major performance issue
- **Example**
    - Fetch 100 Orders → 1 query
    - Access `order.getItems()` → 100 more queries
- **How to solve**
    - **JOIN FETCH** → fetch parent + child in **single query**
```java
@Query("SELECT o FROM Order o JOIN FETCH o.items")
```

- **@EntityGraph** → declaratively define fetch plan (cleaner, reusable)
```java
@EntityGraph(attributePaths = "items")List<Order> findAll();
```
- **Batch fetching** → fetch children in **chunks** instead of one-by-one (`@BatchSize(size = 10)`)
- **Key insight**
    - Problem is not LAZY itself, but **uncontrolled lazy loading** → fix by controlling fetch strategy explicitly

## What is the difference between FetchType.LAZY and FetchType.EAGER? Which is preferred?
- **Core behavior**
    - LAZY → loads relation **only when accessed** (uses proxy)
    - EAGER → loads relation **immediately with parent query**
- **Performance impact**
    - LAZY → avoids unnecessary data, better for large graphs
    - EAGER → can load huge object graphs → performance + memory issues
- **Query behavior**
    - LAZY → may trigger extra queries (can lead to N+1 if misused)
    - EAGER → often uses joins or additional queries automatically
- **Default usage**
    - Many-to-One → EAGER (default, but often overridden)
    - One-to-Many → LAZY (default)
- **Which is preferred?**
    - **LAZY** → gives control, avoids over-fetching; combine with JOIN FETCH / EntityGraph when needed.

## What are the Hibernate caching levels? (First-level cache = session, Second-level cache = shared, Query cache)
**Hibernate caching levels**
- **First-level cache (Session cache)**
    - Enabled by default, tied to **Session/EntityManager**
    - Same entity fetched multiple times in a transaction → returned from cache (no DB hit)
- **Second-level cache (Shared cache)**
    - Shared across sessions, needs config (Ehcache/Redis, etc.)
    - Stores entities globally → reduces repeated DB access across transactions
- **Query cache**
    - Caches **query results (IDs)**, not actual entities
    - Works with second-level cache → fetches entities from there
- **Key insight**
    - 1st level = always on, per transaction
    - 2nd level = optional, cross-transaction optimization
    - Query cache = for repeated identical queries, but must be used carefully (stale data risk)

## What are pessimistic vs optimistic locking? How do you implement optimistic locking in JPA? (@Version)
**Pessimistic Locking vs Optimistic Locking (in JPA)**
- **Core difference**
    - Pessimistic → **locks the row in DB** (others blocked) → safe but reduces concurrency
    - Optimistic → **no lock**, assumes low conflict → checks version before update
- **Behavior**
    - Pessimistic → uses DB locks (`SELECT ... FOR UPDATE`) → prevents concurrent writes
    - Optimistic → if another update happens → **version mismatch → exception**
- **When to use**
    - Pessimistic → high conflict scenarios, critical consistency
    - Optimistic → high read, low conflict systems (most scalable choice)
- **Optimistic locking implementation**

```java
@Entity
class Product {
    @Id
    private Long id;

    @Version
    private int version; // auto-managed by JPA
}
```
- On update → JPA adds `WHERE version = ?` → if rows updated = 0 → conflict → throws exception
- **Key insight**
    - Optimistic locking = **detect + fail + retry**, not prevent upfront → better performance in distributed systems
## What are transaction isolation levels? (READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE)
**Transaction Isolation Level**
- **READ_UNCOMMITTED** → allows **dirty reads** (can read uncommitted changes), fastest but unsafe
- **READ_COMMITTED** → prevents dirty reads, but **non-repeatable reads** can happen (most common default)
- **REPEATABLE_READ** → same row read multiple times gives same data, but **phantom reads** can still occur
- **SERIALIZABLE** → highest isolation, behaves like sequential execution, prevents all anomalies but **slowest**
- **Anomalies mapping**
    - Dirty read → only in READ_UNCOMMITTED
    - Non-repeatable read → prevented from REPEATABLE_READ
    - Phantom read → only prevented in SERIALIZABLE
- **Key insight**
    - Higher isolation = more consistency but less performance → choose based on business need (balance correctness vs throughput)
## How does @Transactional work internally (proxy-based AOP)? What happens if you call a @Transactional method from within the same class?
**@Transactional (proxy-based AOP in Spring Framework)**
- **How it works**
    - Spring creates a **proxy** around your bean → intercepts method calls
    - On method entry → starts transaction (via `PlatformTransactionManager`)
    - On success → commit; on exception → rollback (based on rules)
- **Important behavior**
    - Works only when method is called **through the proxy** (external call via Spring context)
- **Self-invocation issue**
    - Calling a `@Transactional` method **from same class** → bypasses proxy → **no transaction applied**
    - Because it’s a direct method call, not going through Spring AOP layer
- **How to fix**
    - Call from another bean OR inject self proxy (`@Autowired private MyService self; self.method()`)
- **Key insight**
    - `@Transactional` is not magic → it’s **AOP interception**, so proxy boundaries define whether transaction works or not
## What are the transaction propagation types? (REQUIRED, REQUIRES_NEW, NESTED, etc.)
**Transaction Propagation in @Transactional**
- **REQUIRED (default)** → join existing transaction or create new → most common
- **REQUIRES_NEW** → always **suspends current** and starts new transaction → independent commit/rollback
- **NESTED** → runs inside existing transaction with **savepoint** → can rollback partially (DB must support it)
- **SUPPORTS** → runs with transaction if exists, else non-transactional
- **NOT_SUPPORTED** → suspends transaction, runs **without transaction**
- **MANDATORY** → must have existing transaction, else throws exception
- **NEVER** → must NOT have transaction, else throws exception
- **Key insight**
    - REQUIRED = default workflow
    - REQUIRES_NEW = isolation for critical ops (audit/logging)
    - NESTED = partial rollback within same transaction
## What is the difference between save(), persist(), merge(), and saveOrUpdate() in Hibernate?
**Hibernate — `save()` vs `persist()` vs `merge()` vs `saveOrUpdate()`**

- **save()**
    - Inserts new entity, **returns generated ID**
    - Works even outside transaction (may hit DB early) → Hibernate-specific
- **persist() (JPA)**
    - Makes entity **managed**, insert happens at flush/commit
    - No return value, strictly follows JPA lifecycle rules
- **merge()**
    - Used for **detached objects** → copies state into a managed entity and returns it
    - Original object stays detached → always use returned reference
- **saveOrUpdate()**
    - Decides **insert or update** based on entity state (id presence)
    - Hibernate-specific, can cause unintended updates if state unclear
- **Key insight**
    - `persist()` → new entity (JPA standard)
    - `merge()` → detached → managed copy
    - `save()` / `saveOrUpdate()` → Hibernate-specific, less preferred in modern JPA-based apps
## How is Hibernate chosen as default JPA implementation by Spring Boot? (via spring-boot-starter-data-jpa)
**Spring Boot picks Hibernate as default via spring-boot-starter-data-jpa**

- The starter **brings Hibernate on classpath** (along with JPA APIs + required libs)
- Spring Boot’s **auto-configuration (`HibernateJpaAutoConfiguration`)** detects Hibernate using `@ConditionalOnClass`
- It auto-configures **EntityManagerFactory + TransactionManager** using Hibernate as provider
- No explicit config needed → **classpath decides the implementation**
- If another JPA provider is added (e.g., EclipseLink) and configured, it can replace Hibernate
- **Key insight**
    - Spring Boot doesn’t “hardcode” Hibernate → it’s **auto-selected based on dependencies present**

# 🔗 Microservices & Architecture

## How do you implement service discovery in microservices? (Eureka, Consul)
**Service discovery in microservices** = services **register themselves + discover others dynamically** instead of hardcoding URLs, using a registry like **Eureka** or **Consul**.

- **How it works**
    - Service starts → **registers** with registry (IP, port, health)
    - Consumer service → queries registry to **discover instances**
    - Client-side load balancing (e.g., Ribbon/WebClient) picks one instance
- **Two patterns**
    - Client-side → client calls registry directly (Eureka common)
    - Server-side → use gateway/load balancer (Consul + Envoy)
- **Implementation (Spring Boot + Eureka)**
    - Add dependency + enable:
```java
@EnableEurekaClient
```

- Configure registry URL:
```java
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
```
- **Key insight**
    - Enables **dynamic scaling, fault tolerance, no hardcoded endpoints** → critical for cloud-native systems
## What is the Circuit Breaker pattern? How do you implement it with Resilience4j?
**Circuit Breaker Pattern** prevents cascading failures by **stopping calls to a failing service** and failing fast; it has states **CLOSED (normal) → OPEN (fail fast after threshold) → HALF_OPEN (test recovery)**.
- **Implement with Resilience4j**

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
public String callService() {
    return restTemplate.getForObject("http://service/api", String.class);
}

public String fallback(Exception ex) {
    return "fallback response";
}
```
- **Key insight**
    - Protects system from repeated failures, improves resilience, and gives time for downstream service recovery
## What is the difference between API Gateway and Load Balancer?
- API Gateway → **entry point for clients**, handles routing + cross-cutting concerns
    - Load Balancer → **distributes traffic** across multiple instances of same service
- **Functionality**
    - API Gateway → authentication, rate limiting, logging, request transformation, aggregation
    - Load Balancer → only routes requests (round-robin, least connections, etc.)
- **Scope**
    - API Gateway → works at **application/API level** (service-to-service orchestration)
    - Load Balancer → works at **network level** (instance-level distribution)
- **Usage together**
    - Client → API Gateway → Load Balancer → Service instances
- **Key insight**
    - API Gateway = **smart router + policy enforcement**
    - Load Balancer = **traffic distributor**
## Explain the Saga pattern for distributed transactions. (Choreography vs Orchestration)
**Saga Pattern** manages **multi-service transactions without a global lock** by splitting them into steps, each with a **local transaction + compensating action** (rollback step if something fails).
- **Choreography (event-driven)**
    - Services **react to events** (no central controller) → each step publishes event for next
    - Pros → loosely coupled, scalable
    - Cons → hard to track flow, complex debugging
- **Orchestration (central control)**
    - A central **orchestrator** calls each service in sequence and triggers compensations
    - Pros → clear flow, easier control/debugging
    - Cons → tighter coupling, single point of control
- **Example flow**
    - Order → Payment → Inventory
    - If Inventory fails → trigger compensation (refund payment, cancel order)
- **Key insight**
    - Saga = **eventual consistency + compensation instead of rollback** → essential for microservices where ACID across services isn’t feasible
## How do you handle distributed tracing across microservices? (Spring Cloud Sleuth + Zipkin/Jaeger)
**Distributed tracing** tracks a request across services using **traceId/spanId** so you can follow latency and failures end-to-end; in Spring you use **Spring Cloud Sleuth** to auto-generate/propagate IDs (via HTTP headers) and export spans to a backend like **Zipkin** or **Jaeger**.
- **How it works**
    - Incoming request → Sleuth creates **traceId** + first **span**
    - Each service call → new span created, IDs propagated via headers
    - All spans collected → sent to Zipkin/Jaeger → visualized as trace graph
- **Setup (Spring Boot)**
    - Add dependencies: `spring-cloud-starter-sleuth`, `zipkin-reporter`
- **Key benefits**
    - End-to-end request visibility
    - Identify bottlenecks, failures, latency spikes
- **Key insight**
    - Logs alone aren’t enough → tracing gives **causal chain of requests across services**
## What is the difference between synchronous and asynchronous inter-service communication?
- **Core behavior**
    - Synchronous → caller **waits for response** (blocking, request-response)
    - Asynchronous → caller **does not wait** (non-blocking, event/message-based)
- **Coupling**
    - Synchronous → tightly coupled (both services must be up)
    - Asynchronous → loosely coupled (producer doesn’t depend on consumer availability)
- **Failure handling**
    - Synchronous → failures propagate immediately (timeouts, retries needed)
    - Asynchronous → failures handled via retries, queues, dead-letter topics
- **Examples**
    - Synchronous → REST/gRPC calls
    - Asynchronous → messaging (Kafka, RabbitMQ)
- **When to use**
    - Synchronous → real-time response needed (user requests)
    - Asynchronous → background processing, high scalability, resilience
- **Key insight**
    - Sync = simplicity + immediacy
    - Async = scalability + fault tolerance (preferred for distributed systems at scale)
## How do you implement API versioning? (URI, header, parameter-based versioning)
**API Versioning strategies**
- **URI versioning** → version in path (`/v1/users`, `/v2/users`) → simplest, most visible, easy routing
- **Header versioning** → version in header (`Accept: application/vnd.app.v1+json`) → clean URLs, more RESTful, harder to test/debug
- **Parameter versioning** → version as query param (`/users?version=1`) → easy to implement, but less clean
- **When to use**
    - URI → most common in production (clarity + tooling support)
    - Header → preferred in strict REST designs
    - Parameter → quick/simple cases
- **Best practices**
    - Keep backward compatibility where possible
    - Version only when breaking changes
    - Deprecate old versions gradually
- **Key insight**
    - Versioning = **contract evolution strategy**, not just URL change → focus on minimizing breaking changes
## How do you implement rate limiting in Spring Boot? (Spring Cloud Gateway filters, Bucket4j, Redis)
**Rate limiting in Spring Boot** = control request rate per client to prevent abuse and protect services.

- **Using Spring Cloud Gateway (recommended at edge)**
    - Built-in **Redis rate limiter** (token bucket) → scalable, distributed
- **Using Bucket4j (service-level)**
    - In-memory or distributed (via Redis) token bucket

```java
Bucket bucket = Bucket4j.builder()
    .addLimit(Bandwidth.simple(10, Duration.ofSeconds(1)))
    .build();

if (bucket.tryConsume(1)) {
    // allow
} else {
    // reject (429)
}
```
**Key insight**

- Gateway-level = centralized control
- Service-level = fine-grained control
- Use Redis for **distributed consistency** in scaled systemss
## What is multi-tenancy? How do you implement it (schema-per-tenant vs DB-per-tenant)?
**Multi-tenancy** = a single application serves multiple customers (tenants) with **data isolation per tenant**.

- **DB-per-tenant**
    - Separate database for each tenant → **strongest isolation, easy backup/security**
    - Cons → higher cost, harder to manage at scale
- **Schema-per-tenant**
    - Same DB, separate schemas → **good balance of isolation vs cost**
    - Cons → schema management/migrations more complex
- **Shared DB (table-level, extra)**
    - Same tables, tenant_id column → cheapest, most scalable
    - Cons → weakest isolation, risk of data leakage if not handled carefully
- **Implementation (Spring Boot + Hibernate)**
    - Use Hibernate multi-tenancy support (`DATABASE`, `SCHEMA`, `DISCRIMINATOR`)
    - Resolve tenant at runtime (header/JWT) → route to correct DB/schema

# 📨 Kafka / Messaging

What is the role of a message broker in microservices? Kafka vs RabbitMQ — when to use which?
What is a Kafka topic, partition, consumer group, and offset?
How does @KafkaListener work? How do you handle consumer failures?
What is at-least-once vs exactly-once delivery in Kafka?
How do you implement event-driven microservices using Spring Kafka?

🔐 Spring Security

How does Spring Security's filter chain work?
How do you implement JWT-based authentication in Spring Boot?
What is the difference between authentication and authorization?
How do you implement OAuth2 / SSO with Spring Security?
What is the difference between @PreAuthorize, @Secured, and @RolesAllowed?
How do you secure REST APIs with method-level security?

⚙️ Performance, Design & System Design

What are common performance bottlenecks in Spring Boot apps? How do you diagnose them?
How do you implement caching with @Cacheable? How do you integrate Redis as a cache?
How do you configure HikariCP connection pool? What are the key parameters to tune?
How do you do remote debugging of a Spring Boot app running in production/Docker?
What is AOP in Spring? What are @Aspect, @Before, @After, @Around?
How do you implement global exception handling? (@ControllerAdvice, @ExceptionHandler)
Explain the SOLID principles with a Spring example.
What design patterns are used in Spring internally? (Factory, Singleton, Proxy, Template Method, Observer)

🐳 DevOps / Deployment (commonly asked at senior level)

How do you containerize a Spring Boot app with Docker?
What is the difference between a JAR and a WAR deployment? When would you still use WAR?
How do you pass environment variables / secrets securely to a Spring Boot app in Kubernetes?
What is a Spring Boot health probe? How does Kubernetes use liveness/readiness probes with Actuator?

How do you achieve locking? Pessimistic vs optimistic? Isolation levels? How does Spring Boot manage the first-level cache?

Events in Spring Boot — what are Application Events, how do you publish and listen to them?
JVM internals, GC types, Kafka consumer groups, DB indexing
know the proxy mechanism behind @Transactional and @Async.

circuit breaker
Saga
DB locking questions

Java Concurrency & Multithreading (heavily tested at senior level)

What is the difference between Runnable and Callable? When would you use each?
What is volatile in Java? Does it guarantee atomicity? What does it guarantee?
What is the difference between synchronized and ReentrantLock? When would you prefer one over the other?
What is a deadlock? How do you detect and prevent it in production?
What is CountDownLatch vs CyclicBarrier? Give a real use case for each.
What is the difference between CompletableFuture.join() and .get()? Which is better and why?
Explain ExecutorService — what thread pool types are available? (newFixedThreadPool, newCachedThreadPool, newScheduledThreadPool)
What are daemon threads? How do they differ from user threads and when are they used?
What is shallow copy vs deep copy vs lazy copy in Java?
What happens when an exception is silently swallowed inside a thread? How would you detect it in production?
What is ThreadLocal? What are its risks, especially with thread pools?

☕ Modern Java — Java 17 & 21 (increasingly asked in 2025-26)

What are Sealed Classes in Java 17? How do they work and what problem do they solve?
What are Java Records? How are they different from regular POJOs? Can Records be used as JPA entities? Why or why not?
What is Pattern Matching for switch in Java 21? How does it improve over instanceof checks?
What are Virtual Threads (Project Loom, Java 21)? How are they different from platform threads?
When should you prefer CompletableFuture over Virtual Threads?
What are Scoped Values in Java 21? How are they better than ThreadLocal — especially with virtual threads?
What are Sequenced Collections in Java 21? Which interfaces does it introduce?
What are Text Blocks in Java? What problems do they solve?
What is Structured Concurrency (Java 21)? How does StructuredTaskScope help prevent thread leaks?
What is the Foreign Function & Memory API? What does it replace (JNI) and why?
What is Record Patterns in Java 21? How do they allow nested deconstruction?

🌱 Spring Core Internals (Baeldung-sourced, deep theory)

What is the difference between BeanFactory and ApplicationContext? When does each instantiate beans?
Are Singleton beans thread-safe? Why or why not? What's your approach to make them safe?
What is the full Spring Bean lifecycle? Name all the callback hooks in order. (@PostConstruct, InitializingBean, DisposableBean, @PreDestroy)
What is the difference between @Component and @Bean? When would you use @Bean over @Component?
What is Weaving in Spring AOP? What are the types of AOP weaving (compile-time, load-time, runtime)?
What are Aspect, Advice, Pointcut, and JoinPoint in Spring AOP? Give a real example.
What is the difference between Dependency Injection (DI) and Dependency Inversion Principle (DIP)?
What is @Qualifier? When is it needed and how does it interact with @Autowired?
What are the different autowiring modes in Spring? (byName, byType, constructor, no)
What is the default database connection pool in Spring Boot? (HikariCP) What are the key parameters to configure?
What is a Prototype bean under high load (e.g., 1000+ simultaneous requests)? What happens — does Spring create 1000 instances?
What is the difference between JpaRepository, CrudRepository, and PagingAndSortingRepository?
What is Spring DAO? What exception translation does it provide?
What are the design patterns used internally by Spring? (Singleton, Factory, Proxy, Template Method, Front Controller, DAO, Adapter)

🔐 Security — Deep Theory

Explain the internal flow of OAuth 2.0 / JWT — from token generation to validation on every request.
What is a Refresh Token? Why is it separate from the access token? How do you implement refresh token rotation?
What is the difference between Role and Permission/Authority in Spring Security?
Do internal microservice-to-microservice calls need token validation? What are the trade-offs?
How do you prevent CSRF attacks in a REST API? Is it even necessary for stateless JWT-based APIs?
What is the new SecurityFilterChain bean approach in Spring Boot 3 (vs the old WebSecurityConfigurerAdapter)?

🌐 Spring Boot 3 Specific (new — 2025-26 interviews asking this)

What are the major breaking changes from Spring Boot 2 to Spring Boot 3? (javax.* → jakarta.*)
What is GraalVM Native Image support in Spring Boot 3? What are the benefits and limitations?
What is Ahead-of-Time (AOT) Compilation in Spring Boot 3?
How do you use Java Records as DTOs in Spring Boot 3 REST APIs? What annotation caveats apply?
What is Micrometer in Spring Boot? How does it relate to Actuator and how do you integrate it with Prometheus/Grafana?
How do you configure Spring Security with JWT in Spring Boot 3 — what changed vs Spring Boot 2?

⚡ Reactive Programming (asked at senior level, even if you're not using it)

What is Reactive Programming? What are its 4 key characteristics from the Reactive Manifesto? (Responsive, Resilient, Elastic, Message-driven)
What is Spring WebFlux? How is it different from Spring MVC?
What are Mono and Flux? How do they implement Publisher?
What is back pressure in reactive streams?
What are the disadvantages of using reactive streams? Why is it difficult to debug?
Can you use Spring MVC and WebFlux together in the same Spring Boot application?

☁️ Cloud, Kubernetes & AWS (asked in senior rounds in India)

How do you identify if a Kubernetes Pod has failed? What are common reasons?
What is a Kubernetes ConfigMap? How do you use it in a Spring Boot app?
How do you capture thread dumps and heap dumps from a running Java service in production?
How do you analyse a heap dump to identify memory leaks? (tools: VisualVM, MAT)
What is the difference between AWS DMS vs AWS MGN for on-prem to AWS migration?
What is AWS Fargate? How does it differ from EC2-based ECS?
How do you handle peak traffic spikes using AWS services? (ALB, Auto Scaling, SQS for buffering)

📐 System Design Scenarios (common in senior rounds)

Design a Payment System supporting UPI + Credit Card — what design patterns would you choose?
How would you build a real-time dashboard with concurrent data updates from multiple microservices?
How do you configure two different databases in a single Spring Boot application?
An API is slow in production — walk me through your systematic troubleshooting approach.
What is the Richardson Maturity Model? What is HATEOAS and when should you implement it?
What is the difference between SRE (Site Reliability Engineering) and DevOps?

🧩 Java Internals & JVM (Baeldung-sourced, deep theory)

Is Java pass-by-value or pass-by-reference? Explain with an object example.
What is the String Pool? Why is String immutable and what are the JVM-level benefits?
What is static vs dynamic binding in Java? Which applies to overloading vs overriding?
What is JIT (Just-in-Time) Compiler? How does it differ from the regular Java compiler?
What is Reflection in Java? What are the security risks? How does Java 9's module system restrict it?
What are the three types of ClassLoaders? (Bootstrap, Extension, System) What is the delegation model?
What is the purpose of the Serializable interface? What is serialVersionUID?
What are the Java access modifiers and their visibility scope? (private, default, protected, public)

💡 Bonus — Real Interview Scenarios from JPMorgan/Senior Engineer Experiences (Jan 2026)

"Prototype bean — what happens under 1000+ concurrent requests?" — Does Spring create 1000 instances?
"Do internal service calls need JWT validation?" — Discuss Zero Trust vs internal trust approaches.
"Why does LSP (Liskov Substitution Principle) matter even when SRP, OCP, and ISP are satisfied?"
"Facade pattern — give a real example from your project."
"What is eventual consistency and how does it play a role in the Saga pattern?"
"What is a Fixed Price vs T&M (Time & Material) model?" (surprisingly common at senior/lead level)
"How would you introduce yourself as a Tech Lead to a new client?"

🔥 Hot Topics to Nail in 2026 Indian Interviews

Virtual Threads vs traditional thread pools (candidates who know this stand out)
Spring Boot 2 → 3 migration (javax → jakarta) — many teams in India are mid-migration
Records as DTOs and whether they can be JPA entities (trick question — Records are final, no lazy loading)
SecurityFilterChain bean (new security style) — many still using the deprecated adapter
Testcontainers — replacing H2 in-memory DB for tests
