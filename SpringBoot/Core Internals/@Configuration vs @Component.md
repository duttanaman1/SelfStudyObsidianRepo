# 1️⃣ `@Component`
Generic stereotype annotation → registers a class as a Spring bean.
`@Component public class EmailService { }`

Used for
- Service classes
- Utility classes
- Helpers
- Any singleton bean
# 🔹 How It Works
- Picked up via **component scanning**
- Registered as bean definition
- No special proxying behavior
- Normal singleton lifecycle
# 2️⃣ `@Configuration`
Specialized `@Component` used for **Java-based bean configuration**.
```java
@Configuration
public class AppConfig {

    @Bean
    public UserService userService() {
        return new UserService(repo());
    }

    @Bean
    public UserRepository repo() {
        return new UserRepository();
    }
}
```
# 🔥 The Real Difference (Very Important)
`@Configuration` classes are **CGLIB proxied**.

Spring enhances the class at runtime to:
- Intercept `@Bean` method calls
- Ensure **singleton consistency**
- Prevent duplicate bean creation

## Example Without Proxy (Using @Component)
```java
@Component
public class AppConfig {

    @Bean
    public UserService userService() {
        return new UserService(repo());
    }

    @Bean
    public UserRepository repo() {
        return new UserRepository();
    }
}
```

Here:
- `repo()` inside `userService()` is a **direct method call**
- It creates a **new object**
- Breaks singleton guarantee
## With `@Configuration`
Spring generates something like:
```java
class AppConfig$$EnhancerBySpringCGLIB extends AppConfig {

    @Override
    public UserRepository repo() {
        return context.getBean("repo");
    }
}
```

- Calling `repo()` returns container-managed singleton
- No duplicate instances
- Proper dependency wiring

# 🔥 Interview Table

|Feature|`@Component`|`@Configuration`|
|---|---|---|
|Bean registration|✅ Yes|✅ Yes|
|Component scanning|✅|✅|
|Supports `@Bean` methods|⚠️ Yes (lite mode)|✅ Yes (full mode)|
|CGLIB proxy|❌ No|✅ Yes|
|Singleton guarantee for internal calls|❌ No|✅ Yes|
|Used for configuration classes|❌ Not recommended|✅ Yes|
# 🧠 Senior-Level Explanation (Short Version)

> `@Configuration` is a specialized `@Component` that enables CGLIB proxying to enforce singleton semantics across `@Bean` method calls.

# ⚠️ Important Constraints
Because of CGLIB:
- Class must not be `final`
- Methods must not be `final`
- Should not be `private`

Otherwise → proxy can't override methods.

# 🚀 When To Use What
## Use `@Component` when:
- Writing service/repository classes
- No `@Bean` factory methods
## Use `@Configuration` when:
- Defining `@Bean` methods
- Creating manual configuration
- Writing library configuration
- Writing auto-configuration

# 🔥 Advanced Interview Question
## Q: Can I use @Component instead of @Configuration?
Yes, but:
- You lose method interception
- You risk multiple bean instantiations
- It runs in lite mode

## Q: How to disable proxying explicitly?
`@Configuration(proxyBeanMethods = false)`

Used in [[SpringBoot/Spring Boot]] for performance optimization.[^1]
This switches to **lite mode intentionally**.
# 🎯 One-Line Interview Answer

- `@Component` → registers bean.
- `@Configuration` → registers bean + enables CGLIB proxy to maintain singleton behavior across `@Bean` method calls.

[^1]: Spring treats the configuration class in **lite mode**, meaning it does **not generate a CGLIB subclass** to intercept `@Bean` method calls.

	In normal (full) mode, Spring creates a CGLIB proxy of the `@Configuration` class so that when one `@Bean` method calls another, the call is intercepted and redirected to the container to ensure singleton semantics. That interception involves runtime subclass generation, method overriding, reflection, and extra method dispatch layers. Although lightweight, this still adds startup overhead and slightly increases memory footprint because every proxied configuration class results in an additional generated class.

	When `proxyBeanMethods = false` is used, Spring skips CGLIB enhancement entirely. The configuration class becomes a simple bean factory holder, and `@Bean` methods are treated as independent factories. There is:

	- No subclass generation
	- No method interception
	- No proxy method dispatch
	- Fewer reflection operations during startup

	This reduces:

	- Application startup time
	- Class generation overhead
	- Memory usage
	- Bean definition processing complexity

	Spring Boot heavily uses `proxyBeanMethods = false` in auto-configuration because most auto-config classes **do not call one `@Bean` method from another**. Since there’s no internal method call dependency, singleton enforcement via interception is unnecessary. Disabling proxying in such cases removes unnecessary runtime mechanics while preserving correct behavior.

	In short: disabling proxying improves performance because Spring avoids CGLIB subclass generation and method interception overhead during application startup, which makes configuration processing faster and lighter.
