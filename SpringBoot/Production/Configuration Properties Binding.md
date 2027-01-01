**Unique idea**
Type-safe mapping of external configuration → strongly typed POJOs instead of scattered `@Value`.

# What it is

Binds properties from `application.yml` / `application.properties` into a class using `@ConfigurationProperties`.

# Why it exists

- Avoid string-based `@Value`
- Centralized config model
- Nested + structured configuration support
- Better validation

# Basic example

`application.yml`
```java
app:
  name: payment-service
  timeout: 5000
```

Binding class
```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    private int timeout;
    // getters/setters
}
```
Enable binding

`@EnableConfigurationProperties(AppProperties.class)`

Or (preferred)

`@ConfigurationPropertiesScan`

# How it works internally

- Spring Boot reads Environment
- Uses `Binder` API
- Performs relaxed binding
- Registers bean in ApplicationContext

Relaxed binding

- `app.timeout`
- `app-timeout`
- `app_timeout`
    All map correctly.

# Constructor binding (recommended for immutability)
```java
@ConfigurationProperties(prefix = "app")
public record AppProperties(String name, int timeout) {}
```

Immutable → safer in concurrent systems.

# Validation support
```java
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProperties {

    @NotBlank
    private String name;

    @Min(1000)
    private int timeout;
}
```
Fails fast at startup if invalid.

# Advanced features

Nested properties
```java
app:
  security:
    enabled: true
```
```java
public class AppProperties {
    private Security security;

    public static class Security {
        private boolean enabled;
    }
}
```
Collections
```java
app:
  servers:
    - host1
    - host2
```

```java
private List<String> servers;
```

# `@Value` vs `@ConfigurationProperties`

`@Value`

- String-based
- Scattered
- No structure
- Hard to test

`@ConfigurationProperties`

- Type-safe
- Structured
- Validatable
- Clean separation

Senior choice → always prefer configuration binding for grouped configs.

# Common mistakes
- Forgetting to register with `@ConfigurationPropertiesScan`
- Using mutable config in multi-threaded services
- Putting business logic inside properties class
# Interview angles

- Backed by [[SpringBoot/Spring Boot]] Binder API
- Supports hierarchical configs
- Relaxed binding reduces naming friction
- Ideal for microservice config segregation

# 2–5 min revision summary

ConfigurationProperties = type-safe, structured config binding.
Uses Binder API + relaxed naming rules.
Prefer constructor/record binding for immutability.
Supports validation, nested objects, collections.
Better than `@Value` for anything non-trivial.
