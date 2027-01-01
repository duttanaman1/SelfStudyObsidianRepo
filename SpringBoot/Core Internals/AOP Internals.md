Core idea → **Spring AOP is proxy-based, runtime weaving using method interception.**
It is **not compile-time weaving** (unless using full AspectJ).

# 1️⃣ High-Level Flow
When Spring sees:
```java
@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.app.service.*.*(..))")
    public void log() {
        System.out.println("Before method");
    }
}
```
Spring does:
1. Detect `@Aspect`
2. Parse pointcut expressions
3. Create Advisor objects
4. Wrap target bean in a proxy
5. Apply interceptors at runtime

# 2️⃣ Core Building Blocks
## 🔹 Aspect
Class annotated with `@Aspect`.
## 🔹 Advice
What to execute (`@Before`, `@After`, `@Around`, etc.)
## 🔹 Pointcut
Where to execute (method matching expression)
## 🔹 Join Point
Method execution (Spring supports only method execution join points)
## 🔹 Advisor
Internal Spring object = **Pointcut + Advice**
# 3️⃣ Proxy Creation (Most Important Part)
Spring AOP works using **proxies**.
Two types:

|Proxy Type|When Used|
|---|---|
|JDK Dynamic Proxy|Target implements interface|
|CGLIB Proxy|No interface present|

## 🔹 JDK Dynamic Proxy
- Uses `java.lang.reflect.Proxy`
- Creates proxy for interfaces only
- Calls go through `InvocationHandler`
Flow:
`Client → Proxy → InvocationHandler → Advice → Target`
## 🔹 CGLIB Proxy
- Creates subclass at runtime
- Overrides methods
- Uses method interception
Flow:
`Client → Subclass Proxy → MethodInterceptor → Advice → Target`

# 4️⃣ What Happens at Runtime
Suppose:
```java
@Service
public class PaymentService {
    public void pay() {}
}
```
With AOP:
Spring actually registers:
`PaymentService$$EnhancerBySpringCGLIB`

When you call:
`paymentService.pay();`

Actual call chain:
`Proxy.pay()    ↓ Interceptor chain    ↓ Before advice    ↓ Target method    ↓ After advice`
# 5️⃣ Internal Infrastructure Classes (Interview Depth)

- `AnnotationAwareAspectJAutoProxyCreator`
- `ProxyFactory`
- `AdvisedSupport`
- `MethodInterceptor`
- `Advisor`
- `ReflectiveMethodInvocation`
## 🔥 AutoProxyCreator (Very Important)
`AnnotationAwareAspectJAutoProxyCreator`:
- BeanPostProcessor
- Runs after bean creation
- Wraps eligible beans with proxy
- Decides proxy type (JDK or CGLIB)

# 6️⃣ Advice Execution Order
If multiple aspects:
- Ordered via `@Order`
- Lower value = higher precedence

Execution stack:
```java
Around (outermost)
   Before
      Target
   AfterReturning
Around (after proceed)
```

# 7️⃣ Around Advice Internals
```java
@Around("execution(* *(..))")
public Object log(ProceedingJoinPoint pjp) throws Throwable {
    System.out.println("Before");
    Object result = pjp.proceed();
    System.out.println("After");
    return result;
}
```
Internally:
- `ProceedingJoinPoint.proceed()` triggers next interceptor in chain
- Eventually calls target method

Chain Pattern used internally.

# 8️⃣ Self Invocation Problem (Classic Interview Question)
```java
public void methodA() {
    methodB();  // AOP NOT applied
}
```
Because:

- Call happens inside same class
- Proxy not involved
- Direct method call bypasses proxy

Solution:
- Inject self proxy (`this.methodB()`)
- Or use full AspectJ weaving

# 9️⃣ Limitations of Spring AOP
- Only method execution join points
- No field interception
- No constructor interception
- Proxy-based only

Full AspectJ supports those.
# 🔟 Performance Perspective
- Small overhead per method call
- Mostly negligible
- Heavy use of Around advice increases stack depth

# 1️⃣1️⃣ Real Interview Short Answer

> Spring AOP is proxy-based runtime weaving where Spring wraps target beans with JDK or CGLIB proxies and applies a chain of interceptors derived from Advisor objects.

# 1️⃣2️⃣ Spring Boot AOP Enablement
`@EnableAspectJAutoProxy`
Boot auto-enables it when `spring-boot-starter-aop` is added.

# 1️⃣3️⃣ Deep Internal Flow (Advanced)
1. `@Aspect` detected
2. Parsed by `AspectJAnnotationAutoProxyCreator`
3. Advisors created
4. During bean post-processing:
    - Check if bean matches any pointcut
    - If yes → create proxy
5. Proxy holds interceptor chain
6. Each method call goes through chain

# 🎯 Senior Interview Rapid-Fire

Q: When is proxy created?
→ During BeanPostProcessor phase.

Q: Why final methods not advised?
→ CGLIB cannot override final methods.

Q: Why private methods not advised?
→ Not visible to proxy.

Q: Difference between JDK and CGLIB?
→ Interface vs subclass-based proxy.
