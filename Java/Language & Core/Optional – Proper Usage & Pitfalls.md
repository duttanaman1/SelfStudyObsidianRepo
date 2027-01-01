# 1️⃣ What is `Optional`?
`Optional<T>` → Container object that may or may not contain a non-null value.
Introduced in **[[Java 8]]** to reduce `NullPointerException` and make null handling explicit.

# 2️⃣ Correct Usage (Best Practices)

## 1. Use as **Return Type Only**

✔ Correct → Method return type
❌ Wrong → Field, parameter, DTO, entity
```java
public Optional<User> findUserById(String id) {
    return Optional.ofNullable(userMap.get(id));
}public Optional<User> findUserById(String id) {
    return Optional.ofNullable(userMap.get(id));
}
```

- Signals absence explicitly
- Forces caller to handle missing case

## 2. Use `ofNullable()` Safely

`Optional<String> name = Optional.ofNullable(getName());`

⚠ `Optional.of(null)` → throws `NullPointerException`

## 3. Prefer `orElseGet()` Over `orElse()` (Performance Trap)

```java
// BAD (expensive call always executed)
userOpt.orElse(loadDefaultUser());

// GOOD (lazy execution)
userOpt.orElseGet(() -> loadDefaultUser());
userOpt.orElse(loadDefaultUser());// BAD (expensive call always executed)
// GOOD (lazy execution)
userOpt.orElseGet(() -> loadDefaultUser());
```
Interview Trap:

- `orElse()` eagerly evaluates argument.
- `orElseGet()` lazily executes supplier.

## 4. Use `map()` Instead of `isPresent()`

```java
if (userOpt.isPresent()) {
    return userOpt.get().getName();
}
return "Unknown";

return userOpt
        .map(User::getName)
        .orElse("Unknown");
```

## 5. Use `flatMap()` When Mapping to Optional

`Optional<String> email =     userOpt.flatMap(User::getEmailOptional);`

Why:
- Prevents `Optional<Optional<T>>`

# 3️⃣ Advanced Interview Scenarios

## Optional Chaining
```java
String city =
    Optional.ofNullable(order)
            .map(Order::getUser)
            .map(User::getAddress)
            .map(Address::getCity)
            .orElse("NA");
```
Safe deep traversal without nested null checks.

## Combining Optional with Streams
```java
List<String> names = users.stream()
        .map(User::getMiddleNameOptional)
        .flatMap(Optional::stream)  // Java 9+
        .toList();
```
Introduced in **Java 9**
`Optional::stream` → converts present value to Stream, empty to empty stream.

---

# 4️⃣ Major Pitfalls (Very Important)

## ❌ 1. Never Use Optional as Field

`class User {     Optional<String> middleName;  // WRONG }`

Why wrong:
- Serialization issues
- JPA problems
- Extra object overhead
- Not meant for state modeling

Use:
`private String middleName;  // allow null internally`

## ❌ 2. Never Use Optional in Method Parameters

`// BAD public void updateUser(Optional<String> name)`

Why:
- Caller confusion
- Null Optional possible
- Ugly API

Instead:
`public void updateUser(String name)`

Let caller decide Optional handling.

## ❌ 3. Don’t Call `get()` Blindly

`userOpt.get();  // dangerous`

Equivalent to:

`if (value == null) throw NoSuchElementException;`

Senior Interview Rule:

> `get()` means you failed to design properly.

## ❌ 4. Optional is Not a Replacement for Every Null
Bad usage:
`Optional<List<String>> list; Optional<Integer> count;`

Optional is mainly for:
- Repository layer
- Lookup methods
- Parsing operations

Not for:
- Collections
- Primitives (prefer OptionalInt, OptionalLong)

## ❌ 5. Overusing Optional in Internal Code
Inside private methods, simple null checks may be clearer.

Optional is:
- API design tool
- Not internal performance tool

# 5️⃣ Performance Considerations
- Extra object allocation
- Not ideal for high-frequency loops
- Not recommended in hot paths

Example bad usage:

`for (int i = 0; i < 1_000_000; i++) {     Optional.of(i); }`

Creates 1M objects unnecessarily.

---

# 6️⃣ Optional vs Null (Senior Comparison)

|Null|Optional|
|---|---|
|Implicit absence|Explicit absence|
|Runtime NPE|Compile-time handling|
|No guidance|Forces handling|
|Lightweight|Slight overhead|

# 7️⃣ When NOT to Use Optional
❌ In DTO
❌ In Entity
❌ In Setter
❌ In Constructor
❌ In Collections
❌ In High-performance loops

✔ In public API return type
✔ In repository lookup
✔ In parsing results## 1️⃣ What is `Optional`?
`Optional<T>` → Container object that may or may not contain a non-null value.
Introduced in **[[Java 8]]** to reduce `NullPointerException` and make null handling explicit.

# 8️⃣ Tricky Senior-Level Interview Questions

## Q1: Why Optional is not Serializable?
It wasn’t designed as data model.
It’s an API return type tool.

## Q2: Why Optional should not be used in JPA Entity?
- ORM frameworks expect concrete fields
- Lazy loading proxies break
- Reflection-based frameworks struggle

## Q3: Difference Between `orElse()` and `orElseGet()`?

| orElse           | orElseGet              |
| ---------------- | ---------------------- |
| Eager            | Lazy                   |
| Always executes  | Executes only if empty |
| Performance trap | Preferred              |

## Q4: Can Optional contain null?
No.

`Optional.ofNullable(null)` → empty Optional
`Optional.of(null)` → throws NPE#### 8️⃣ Tricky Senior-Level [[Interview Questions Java|Interview Questions]]
