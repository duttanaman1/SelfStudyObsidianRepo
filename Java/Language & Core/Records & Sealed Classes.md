# 🟢 1️⃣ Records
Introduced in preview in **Java 14**, finalized in **Java 16**

## What is a Record?
A **record** is a special class designed to model immutable data carriers.

### Core Idea
> Less boilerplate for immutable DTO-like classes.

## ✅ Example – Normal Class vs Record

### ❌ Traditional Class
```java
public class User {
    private final String name;
    private final int age;

    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String name() { return name; }
    public int age() { return age; }

    @Override
    public boolean equals(Object o) { ... }
    @Override
    public int hashCode() { ... }
    @Override
    public String toString() { ... }
}
```

### ✅ Record
```java
public record User(String name, int age) {}
```

Compiler automatically generates:

- constructor
- getters (name(), age())
- equals()
- hashCode()
- toString()

---

# 🔥 Record Characteristics

- Implicitly `final`
- Fields are `private final`
- Immutable by design
- Cannot extend another class
- Can implement interfaces
## Custom Constructor (Compact Constructor)
```java
public record User(String name, int age) {
    public User {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
    }
}
```
✔ Validation logic
✔ No field re-assignment allowed

## Adding Methods
```java
public record User(String name, int age) {
    public boolean isAdult() {
        return age >= 18;
    }
}
```

✔ Business logic allowed
✔ State mutation not allowed

# 🚫 Record Limitations
- No instance fields other than components
- No setters
- Not suitable for JPA entities
- No no-arg constructor

# 🟢 When To Use Records

✔ DTO
✔ API responses
✔ Immutable value objects
✔ Event payloads

❌ JPA Entities
❌ Mutable models
❌ Complex inheritance hierarchies

---

# 🧠 Senior 1-liners (Records)

- Record = transparent immutable data carrier.
- Boilerplate reduction with semantic intent.
- Better than Lombok for simple DTO.
- Not meant for rich domain modeling.
- State is fixed at construction time.

# 🟣 2️⃣ Sealed Classes
Introduced in preview in **Java 15**, finalized in **[[Java 17]]**

## What is a Sealed Class?
A **sealed class** restricts which classes can extend or implement it.

### Core Idea
> Controlled inheritance hierarchy.

## Example
```java
public sealed class Shape
        permits Circle, Rectangle {}

final class Circle extends Shape {}

final class Rectangle extends Shape {}
```

Only `Circle` and `Rectangle` can extend `Shape`.

# 🔥 Modifiers Used
Subclasses must be one of:

- `final`
- `sealed`
- `non-sealed`

Example:
```java
public sealed class Shape
        permits Circle, Rectangle {}

public final class Circle extends Shape {}

public non-sealed class Rectangle extends Shape {}
```

---

# 🟢 Why Sealed Classes?

- Better domain modeling
- Exhaustive [[Pattern Matching|pattern matching]]
- Prevent unwanted extensions
- Improve API control

---

# 🔥 With Switch (Pattern Matching)
```java
static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.length() * r.width();
    };
}
```

Compiler checks:
✔ All permitted subclasses handled
✔ No default needed (if exhaustive)

---

# 🟢 Sealed Interface Example
```java
public sealed interface Payment
        permits CardPayment, UpiPayment {}

record CardPayment(String cardNo) implements Payment {}
record UpiPayment(String upiId) implements Payment {}
```

Great for domain state modeling.

---

# 🚫 Sealed Class Restrictions
- All permitted classes must be in same module (or package in non-modular)
- Must explicitly declare permitted subclasses
- Not open for dynamic extension

# 🧠 Senior 1-liners (Sealed)
- Sealed = compile-time controlled polymorphism.
- Stronger domain constraints.
- Works best with [[Pattern Matching|pattern matching]] switch.
- Improves exhaustiveness checking.
- Prevents uncontrolled framework extension.

# 🔥 Records vs Sealed Classes

|Records|Sealed|
|---|---|
|Data modeling|Inheritance control|
|Immutable|Restrict subclassing|
|Replace DTO boilerplate|Replace open hierarchy|
|Final by default|Explicit permits list|

# 🎯 Combined Example (Powerful Pattern)
```java
public sealed interface Event
        permits UserCreated, UserDeleted {}

public record UserCreated(String id) implements Event {}
public record UserDeleted(String id) implements Event {}
```

✔ Closed event hierarchy
✔ Immutable events
✔ Exhaustive switch handling

# 🧠 Senior Design Insight
Records → model data
Sealed → model hierarchy boundaries

Together → algebraic data type–like modeling in Java.
