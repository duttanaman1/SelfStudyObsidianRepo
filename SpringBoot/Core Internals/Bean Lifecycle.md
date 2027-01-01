Core idea → **Spring manages bean creation, [[Dependency Injection|dependency injection]], initialization, and destruction through a well-defined lifecycle pipeline.**

---

# 1️⃣ Complete Lifecycle Flow (Singleton Bean)
```java
1. Instantiate bean
2. Populate properties (DI)
3. Set *Aware interfaces
4. BeanPostProcessor (before init)
5. @PostConstruct
6. InitializingBean.afterPropertiesSet()
7. Custom init-method
8. BeanPostProcessor (after init)
   → Bean ready to use
9. @PreDestroy
10. DisposableBean.destroy()
11. Custom destroy-method
```
# 2️⃣ Step-by-Step Explanation
## 1️⃣ Instantiation
Spring creates object using:
- Constructor injection
- Reflection
```java
@Component
public class UserService {
    public UserService() {}
}
```
## 2️⃣ Dependency Injection
- Setter injection
- Field injection
- Constructor injection
```java
@Autowired
private UserRepository repo;
```
## 3️⃣ Aware Interfaces (Infrastructure Injection)
If bean implements:
- `BeanNameAware`
- `BeanFactoryAware`
- `ApplicationContextAware`

Spring injects container-level objects.
```java
public class MyBean implements ApplicationContextAware {

    public void setApplicationContext(ApplicationContext ctx) {
        this.ctx = ctx;
    }
}
```
## 4️⃣ BeanPostProcessor (Before Init)
Spring calls:
```java
postProcessBeforeInitialization()
```
Used for:
- @PostConstruct handling
- Proxy wrapping preparation
## 5️⃣ @PostConstruct
```java
@PostConstruct
public void init() {
    System.out.println("Initialized");
}
```
Runs after dependencies injected.
## 6️⃣ InitializingBean
```java
public class MyBean implements InitializingBean {

    public void afterPropertiesSet() {
        // initialization logic
    }
}
```
## 7️⃣ Custom init-method
```java
@Bean(initMethod = "customInit")
public MyBean myBean() {
    return new MyBean();
}
```
## 8️⃣ BeanPostProcessor (After Init)
```java
postProcessAfterInitialization()
```
This is where:
- AOP proxies are created
- Transactional proxies applied
- Bean gets wrapped

Important: Returned object may NOT be original bean (proxy instead).
# 🔥 Destruction Phase
Only applies to:
- Singleton beans
- When context is closed
## 9️⃣ @PreDestroy
```java
@PreDestroy
public void cleanup() {}
```
## 🔟 DisposableBean
```java
public class MyBean implements DisposableBean {
    public void destroy() {}
}
```
## 1️⃣1️⃣ Custom destroy-method
```java
@Bean(destroyMethod = "close")
```
# 3️⃣ Lifecycle with AOP (Advanced Insight)
Actual order when AOP involved:
```java
Original bean created
↓
Dependencies injected
↓
Before-init BPP
↓
Init methods
↓
After-init BPP
↓
Proxy created
↓
Bean reference replaced with proxy
```

Meaning:
Injected reference = Proxy, not actual bean.

# 4️⃣ Important Interview Scenarios
## 🔹 When is proxy created?
→ During `postProcessAfterInitialization()`.
## 🔹 Why @PostConstruct runs on original bean?
Because proxy not created yet.

## 🔹 Why @PreDestroy may not run?
If:
- Prototype scope
- JVM shutdown without closing context
## 🔹 What about prototype beans?
- Created
- Initialized
- No destruction managed by container

# 5️⃣ Bean Lifecycle vs Bean Definition Lifecycle
Two phases:
## Bean Definition Phase
- Parsing configuration
- Creating BeanDefinition objects
## Bean Instance Phase
- Actual object creation
- Injection + initialization

Important for senior interviews.

# 6️⃣ Infrastructure Classes Involved

- `DefaultListableBeanFactory`
- `AbstractAutowireCapableBeanFactory`
- `BeanPostProcessor`
- `InstantiationAwareBeanPostProcessor`
- `CommonAnnotationBeanPostProcessor`

---

# 7️⃣ Order of Initialization Methods (Very Important)
If all exist:
```java
@PostConstruct
↓
afterPropertiesSet()
↓
custom init-method
```

# 8️⃣ Real Senior Interview Short Answer

> Spring bean lifecycle consists of instantiation, [[Dependency Injection|dependency injection]], aware callbacks, pre-initialization processing, initialization callbacks, post-initialization processing (where proxies may be applied), and finally destruction callbacks when the context closes.
# 9️⃣ Classic Tricky Questions
## Q: Why final methods not proxied?
→ CGLIB cannot override final methods.
## Q: Why self-invocation bypasses AOP?
→ Internal method call does not go through proxy. Need self invokation using `this`.
## Q: Which interface allows modifying bean before instantiation?
→ `InstantiationAwareBeanPostProcessor`.
