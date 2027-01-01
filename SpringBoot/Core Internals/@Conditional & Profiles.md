# 1️⃣ `@Conditional`
Registers a bean **only if a custom condition matches** at runtime.

```java
@Target({ TYPE, METHOD })
@Retention(RUNTIME)
@Conditional(MyCondition.class)
public @interface Conditional {}
```
# 🔹 How It Works Internally

- Spring calls `Condition.matches(...)`
- If `true` → bean definition registered
- If `false` → bean skipped (not even created)

```java
public class MyCondition implements Condition {

    @Override
    public boolean matches(ConditionContext context,
                           AnnotatedTypeMetadata metadata) {

        String os = context.getEnvironment().getProperty("os.name");
        return os.contains("Windows");
    }
}
```
Usage:

```java
@Bean
@Conditional(MyCondition.class)
public DataSource windowsDataSource() {
    return new HikariDataSource();
}
```
# 🔥 Important Interview Points
- Evaluated **during context initialization**
- Happens at **bean definition phase**, not bean creation phase
- Multiple conditions → all must match (logical AND)
- Used heavily inside [[SpringBoot/Spring Boot]] auto-configuration

---

# 🔹 Spring Boot Common Conditional Variants

These are built on top of `@Conditional`:

- `@ConditionalOnProperty`
- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnBean`
- `@ConditionalOnExpression`

```java
@Bean
@ConditionalOnProperty(name = "app.cache.enabled", havingValue = "true")
public CacheManager cacheManager() {
    return new RedisCacheManager();
}
```
# 🧠 Senior-Level Insight
- Enables **feature toggling**
- Enables **environment-specific configuration**
- Used for **auto-config modular design**
- Prevents unnecessary bean loading → improves startup performance
# 2️⃣ `@Profile`
Registers beans only when a specific Spring profile is active.
```java
@Profile("dev")
@Bean
public DataSource devDataSource() {
    return new H2DataSource();
}
```
# 🔹 Activating Profiles
## application.properties
`spring.profiles.active=dev`
## JVM argument
`-Dspring.profiles.active=prod`
## Programmatically
`SpringApplication.setAdditionalProfiles("dev");`
# 🔥 Multiple Profiles
`@Profile({"dev", "qa"})`

`@Profile("dev & cloud") @Profile("!prod")`
# 🔥 Profile on Class
```java
@Configuration
@Profile("prod")
public class ProdConfig {
}
```
Entire config loaded only if profile matches.

## 🧠 Senior Interview Explanation (Short Version)

- `@Profile` is a **specialized conditional** based on environment profile.
- `@Conditional` is the **core extensible mechanism** used by [[SpringBoot/Spring Boot]].
- Boot auto-configuration is powered by `@Conditional`.
# ⚠️ Common Pitfalls
- Profile mismatch → bean not created → `NoSuchBeanDefinitionException`
- Forgetting default profile → unexpected beans loaded
- Using `@ConditionalOnMissingBean` incorrectly → bean override issues
- Overusing profiles → configuration sprawl
# 🚀 Real-World Pattern
## Feature Toggle Pattern
```java
@Bean
@ConditionalOnProperty(name = "feature.new.payment", havingValue = "true")
public PaymentService newPaymentService() {
    return new StripePaymentService();
}
```
This is how large systems roll out incremental features safely.
# 🔥 Advanced Interview Question
**Q: When is @Conditional evaluated?**
Answer:
- During `ConfigurationClassPostProcessor`
- Before bean instantiation
- While parsing configuration metadata
