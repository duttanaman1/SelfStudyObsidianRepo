# 1. What is IoC in Spring and how does the container manage objects?

Inversion of Control means the container, not your code, controls object creation, wiring, and lifecycle. Dependencies are injected instead of being created manually.

Spring container:

- Scans/configures beans
- Resolves dependencies
- Manages lifecycle

@Component
class Service {
    private final Repo repo;

    @Autowired  
    Service(Repo repo) {  
        this.repo = repo;  
    }  
}

Senior insight:
IoC decouples construction from usage → enables testability, modularity, and easier configuration changes.

# 2. What is the difference between BeanFactory and ApplicationContext?

BeanFactory is the basic container:

- Lazy initialization
- Minimal features

ApplicationContext is a superset:

- Eager singleton initialization
- Supports AOP, events, i18n
- Integrates enterprise features

ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);

Senior insight:
Always use ApplicationContext in real applications; BeanFactory is mostly internal or for constrained environments.

# 3. What are different bean scopes in Spring?

Scopes define bean lifecycle and visibility.

Singleton (default):

- One instance per container

Prototype:

- New instance every injection/request

Request:

- One per HTTP request

Session:

- One per HTTP session

@Scope("prototype")
@Component
class MyBean {}

Senior insight:
Singleton beans must be stateless; stateful logic belongs to request/session scope.

# 4. What is the lifecycle of a Spring bean?

Lifecycle phases:

1. Instantiation
2. Dependency injection
3. Post-processing
4. Initialization
5. Usage
6. Destruction

Hooks:

- @PostConstruct → after dependency injection
- @PreDestroy → before destruction

@PostConstruct
void init() {}

@PreDestroy
void destroy() {}

Senior insight:
Initialization logic should not depend on external runtime state; keep it idempotent.

# 5. What is InitializingBean and when would you use it?

Provides afterPropertiesSet() for initialization callback.

class MyBean implements InitializingBean {
    public void afterPropertiesSet() {
        // init logic
    }
}

Alternative:

- @PostConstruct (preferred)

Senior insight:
Prefer annotations over interface coupling unless framework-level control is required.

# 6. What is the difference between @Autowired, @Qualifier, and @Primary?

@Autowired:

- Injects dependency by type

@Qualifier:

- Disambiguates when multiple beans exist

@Primary:

- Marks default bean among candidates

@Autowired
@Qualifier("mysqlRepo")
Repo repo;

Senior insight:
Use @Qualifier for explicitness; @Primary for sensible defaults.

# 7. How does Spring resolve dependency conflicts?

Resolution order:

1. Match by type
2. If multiple → check @Primary
3. If still multiple → match by @Qualifier
4. Else → exception

Senior insight:
Ambiguity should be resolved explicitly; relying on naming conventions can be fragile.

# 8. What is Spring Auto-Configuration and how does it work?

Auto-configuration automatically configures beans based on classpath and conditions.

Mechanism:

- spring.factories (Spring Boot 2) / AutoConfiguration.imports (Boot 3)
- @ConditionalOnClass, @ConditionalOnMissingBean

@ConditionalOnClass(DataSource.class)
@Configuration
class DataSourceAutoConfig {}

Senior insight:
Auto-config is convention over configuration; override only when necessary.

# 9. What is @ConditionalOnClass and why is it important?

It enables configuration only if a class is present.

@ConditionalOnClass(name = "javax.sql.DataSource")

Prevents:

- ClassNotFoundException
- Unnecessary bean creation

Senior insight:
This is how Spring Boot stays modular and lightweight.

# 10. How do you override auto-configuration?

Ways:

- Define your own bean (takes precedence)
- Use @ConditionalOnMissingBean
- Exclude auto-config

@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)

Senior insight:
Overriding is safer than modifying default config.

# 11. What is the difference between @Configuration and @Component?

@Configuration:

- Used for defining beans explicitly
- Methods annotated with @Bean
- CGLIB proxy ensures singleton behavior

@Component:

- Marks class for component scanning
- Auto-detected

@Configuration
class Config {
    @Bean
    MyBean bean() { return new MyBean(); }
}

Senior insight:
@Configuration ensures method-level bean lifecycle control; @Component is class-level.

# 12. Why does @Configuration use proxying?

Ensures:

- Singleton beans even when calling @Bean methods directly

@Bean
A a() { return new A(b()); }

Without proxy → new instance each call.

Senior insight:
Proxying preserves container semantics inside configuration classes.

# 13. What happens if you use @Component instead of @Configuration?

@Bean methods won’t be proxied.

Result:

- Multiple instances created
- Breaks singleton guarantees

Senior insight:
Use @Configuration when defining interdependent beans.

# 14. How does Spring handle circular dependencies?

For singleton beans:

- Uses early references (3-level cache)

Fails for:

- Constructor injection cycles

class A { A(B b) {} }
class B { B(A a) {} }

Senior insight:
Avoid circular dependencies; redesign instead of relying on Spring workaround.

# 15. What is dependency injection in Spring?

Types:

- Constructor (preferred)
- Setter
- Field

@Service
class S {
    private final Repo r;
    S(Repo r) { this.r = r; }
}

Senior insight:
Constructor injection ensures immutability and testability.

# 16. What are BeanPostProcessors?

Intercept bean lifecycle before/after initialization.

Used for:

- AOP proxies
- Custom logic

class MyProcessor implements BeanPostProcessor {}

Senior insight:
Core mechanism behind Spring magic (AOP, transactions).

# 17. What is lazy initialization of beans?

Bean created only when first requested.

@Lazy
@Component
class MyBean {}

Reduces startup time.

Senior insight:
Use selectively; lazy beans may cause runtime latency spikes.

# 18. What is eager initialization?

Default for singletons in ApplicationContext.

All beans created at startup.

Senior insight:
Helps fail-fast—errors detected during startup, not runtime.

# 19. What are common mistakes in Spring Core usage?

- Field injection (hard to test)
- Stateful singleton beans
- Overusing @Autowired without clarity
- Ignoring bean scope

Senior insight:
Spring doesn’t prevent bad design; discipline is required.

# 20. What are best practices for Spring Core design?

- Prefer constructor injection
- Keep beans stateless
- Use explicit qualifiers
- Avoid circular dependencies
- Leverage auto-config but understand it

Senior insight:
Spring is powerful, but clarity and control matter more than magic.
