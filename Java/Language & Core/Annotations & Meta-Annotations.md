# Annotations (Java)

- **Annotation** → Metadata attached to code elements; does not change program logic directly.
- **Compile-time usage** → Used by compiler, tools, or frameworks for validation/code generation.
- **Runtime usage** → Read via Reflection; drives framework behavior (Spring, Hibernate, etc.).
- **Custom annotation** → User-defined metadata using `@interface`.
- **Marker annotation** → No fields; presence itself conveys meaning (e.g., `@Override`).
- **Single-value annotation** → One attribute named `value()`; allows shorthand usage.
- **Multi-value annotation** → Multiple attributes defined inside annotation.
- **Default values** → Annotation attributes can have default values using `default`.
- **Retention policy** → Controls lifecycle of annotation (SOURCE, CLASS, RUNTIME).
- **Target element** → Restricts where annotation can be applied (method, field, type, etc.).
- **Reflection access** → `Class.getAnnotations()` used when retention is RUNTIME.
- **Repeatable annotation** → Same annotation applied multiple times on same element (Java 8+).

---

# Built-in Important Annotations (Interview Relevant)

- **`@Override`** → Compile-time check ensuring method overrides parent method.
- **`@Deprecated`** → Marks API as obsolete; generates compile warning.
- **`@SuppressWarnings`** → Suppresses specific compiler warnings.
- **`@FunctionalInterface`** → Ensures interface has exactly one abstract method.

---

# Meta-Annotations (Annotations on Annotations)

- **Meta-annotation** → Annotation that defines behavior of another annotation.

## Core Meta-Annotations

- **`@Target`** → Defines where annotation can be used (ElementType).
- **`@Retention`** → Defines annotation visibility lifecycle (SOURCE/CLASS/RUNTIME).
- **`@Documented`** → Includes annotation in Javadoc.
- **`@Inherited`** → Allows subclass to inherit annotation from superclass (only for class-level).
- **`@Repeatable`** → Allows multiple instances of same annotation on element.

---

# Retention Policies (Very Common Interview Question)

- **SOURCE** → Discarded after compilation; used for static analysis.
- **CLASS** → Stored in bytecode; not available at runtime via reflection.
- **RUNTIME** → Available at runtime; required for frameworks like Spring.

---

# Common Interview Traps

- `@Inherited` does NOT work on methods/fields — only class level.
- Default retention is **CLASS**, not RUNTIME.
- Annotations cannot extend other annotations.
- Annotation attributes cannot be null.
- Allowed attribute types → primitives, String, Class, enum, annotation, array of these.

___

``` java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecution {
    String value() default "DEFAULT";
}
```

@Target → Restricts usage to methods.
@Retention(RUNTIME) → Required for reflection.
value() → Single attribute with default.

# Reading Annotation via Reflection (Runtime)

``` java
Method method = PaymentService.class
        .getMethod("process");

if (method.isAnnotationPresent(LogExecution.class)) {
    LogExecution log = method.getAnnotation(LogExecution.class);
    System.out.println(log.value());
}
```

- Works only if Retention = RUNTIME.
- Used heavily in Spring, Hibernate, JUnit.
# 4️⃣ Marker Annotation

``` java
public @interface Audit {}
```

Usage:

``` java
@Audit 
public void updateUser() {}
```

- No attributes.
- Presence itself has meaning.

---

# 5️⃣ Single Value Annotation (Shorthand)

```java
public @interface Role { String value(); }

@Role("ADMIN") public class AdminService {}
```

- Attribute must be named `value()` to allow shorthand.
- Otherwise must use `@Role(value = "ADMIN")`.

---

# 6️⃣ Multi-Value Annotation

``` java
public @interface CacheConfig {
    String cacheName();
    int ttl() default 60;
}

@CacheConfig(cacheName = "users", ttl = 120)
public class UserService {}
```
