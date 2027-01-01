# 1️⃣ Lambda Expressions (Biggest Change)
Enables **functional programming style**.
- Reduce boilerplate of anonymous classes
- Support Stream API
- Enable functional interfaces
- [[Functional Interfaces & Lambda Internals]]
```java
List<String> names = List.of("A","B","C");

names.forEach(n -> System.out.println(n));
```
## Interview Points
- Lambdas are compiled to **invokedynamic**
- Backed by **functional interfaces**
- Can capture effectively final variables

# 2️⃣ Functional Interfaces
Interface with **exactly one abstract method**.

Common ones:

- `Predicate<T>`
- `Function<T,R>`
- `Consumer<T>`
- `Supplier<T>`
```java
Function<String, Integer> len = s -> s.length();
```

Custom:
```java
@FunctionalInterface
interface Calculator {
    int apply(int a, int b);
}
```

---

# 3️⃣ Stream API (Game Changer)
Declarative data processing pipeline.
**Internal iteration + lazy evaluation**
```java
List<Integer> result =
    List.of(1,2,3,4)
        .stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * 2)
        .toList();
```
[[Stream API Internals]]
- Lazy (intermediate ops)
- Terminal operation required
- Supports parallelism
## Parallel Stream
```java
list.parallelStream().forEach(System.out::println);
```
⚠ Interview Warning:

- Avoid parallel stream in IO tasks
- Uses common [[ForkJoinPool]]
- Risk of thread starvation
# 4️⃣ Default & Static Methods in Interface
Backward compatibility feature.
```java
interface A {
    default void show() {
        System.out.println("Hello");
    }
}
```
Why?
- Evolve interfaces without breaking implementations
- Enabled Stream API enhancements
# 5️⃣ Optional
Container to avoid `NullPointerException`. [[Optional – Proper Usage & Pitfalls]]
```java
Optional<String> name = Optional.ofNullable(getName());
name.ifPresent(System.out::println);
```
⚠ Senior Interview Insight:
- Not for fields
- Not for serialization
- Not replacement for null everywhere
- Mainly return type utility
# 6️⃣ New Date & Time API (`java.time`)
Replaced flawed `Date` & `Calendar`.

Core classes:

- `LocalDate`
- `LocalTime`
- `LocalDateTime`
- `ZonedDateTime`
- `Instant`

`LocalDate today = LocalDate.now();`

Key Features:
- Immutable
- Thread-safe
- Clear timezone handling
# 7️⃣ Method References
Cleaner lambda alternative.
`list.forEach(System.out::println);`

Types:
- Static: `Class::method`
- Instance: `object::method`
- Constructor: `Class::new`
# 8️⃣ CompletableFuture
Modern async programming.[[CompletableFutures]] [[CompletableFuture Execution Model]]
```java
CompletableFuture.supplyAsync(() -> fetch())
                 .thenApply(data -> transform(data));
```
Interview angle:
- Non-blocking pipelines
- [[ForkJoinPool]] by default
- Supports chaining
- [[Exception Handling|Exception handling]] via `handle()`
# 9️⃣ Nashorn JavaScript Engine
- Run JavaScript inside JVM
- Deprecated later

# 🔟 JVM & Internal Enhancements
- PermGen removed → Metaspace
- Better GC tuning
- `invokedynamic` improvements
- Type [[Annotations|annotations]]
- Repeating annotations
- [[JVM Internals]]

# 🔥 Most Asked Senior Interview Questions
## Why were default methods introduced?
To allow interface evolution without breaking existing implementations.
## Why is Stream API lazy?
To enable pipeline optimization and short-circuiting.
## Difference: Collection vs Stream?
Collection → data structure
Stream → data processing pipeline

## Why Optional is not Serializable?
Designed as return-type wrapper, not domain model field.
## Why parallelStream can be dangerous in backend apps?
Uses common ForkJoinPool → may block request threads → thread starvation.

## ❓ Can default method be private?
Java 8 → No
Java 9+ → private methods allowed in interfaces

## ❓ Can default method access instance variables?
No. Interfaces cannot have instance state.

## ❓ Does default method affect performance?
No significant overhead. Compiled similar to virtual methods.

## ❓ Are default methods part of multiple inheritance?
Yes — but Java avoids state inheritance, only behavior inheritance.

# 🎯 If Interviewer Asks: “What changed fundamentally in Java 8?”

> Java 8 introduced functional programming to Java via lambdas, functional interfaces, and Stream API. It modernized concurrency with [[CompletableFuture]] and fixed date/time API issues, while improving [[JVM Internals|JVM internals]] like Metaspace.
