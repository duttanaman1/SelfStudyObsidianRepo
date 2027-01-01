# What is Stream?

Stream → A sequence of elements supporting **functional-style operations** for bulk data processing.

> Not a data structure.
> It’s a pipeline over a source.

# 1️⃣ Basic Stream Pipeline
```java
List<String> names = List.of("Naman", "Amit", "Ravi");

List<String> result = names.stream()
        .filter(n -> n.startsWith("N"))
        .map(String::toUpperCase)
        .toList();
```

Pipeline stages:
1. Source
2. Intermediate operations
3. Terminal operation

# 2️⃣ Key Characteristics
- Lazy evaluation
- Functional style
- Internal iteration
- Can be parallel
- Single-use

# 3️⃣ Intermediate Operations (Lazy)

| Operation    | Purpose                                                                                                 |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| `filter()`   | Select elements                                                                                         |
| `map()`      | Transform                                                                                               |
| `flatMap()`  | Flatten nested streams                                                                                  |
| `sorted()`   | Sort                                                                                                    |
| `distinct()` | Remove duplicates                                                                                       |
| `peek()`     | Debugging                                                                                               |
| `boxed()`    | box each primitive value of the stream into the corresponding wrapper class (Integer, Double, and Long  |

```java
Stream.of(1, 2, 3).filter(n -> n > 1).map(n -> n * 2);
```

⚠ Nothing executes until terminal operation.

# 4️⃣ Terminal Operations (Triggers Execution)

|Operation|Purpose|
|---|---|
|`collect()`|Mutable reduction|
|`forEach()`|Consume elements|
|`reduce()`|Aggregate|
|`count()`|Count|
|`findFirst()`|Optional result|
|`anyMatch()`|Boolean check|

Example:
```java
int sum = Stream.of(1, 2, 3)
        .reduce(0, Integer::sum);
```

---

# 5️⃣ Lazy Evaluation (Important Interview Topic)
```java
Stream.of("A", "B", "C")
      .filter(s -> {
          System.out.println("Filtering " + s);
          return true;
      })
      .findFirst();
```

Only first element processed → short-circuiting.


# 6️⃣ map() vs flatMap()

## map()
```java
List<List<String>> list = ...
list.stream()
    .map(Collection::stream);
```

Result → `Stream<Stream<String>>`
## flatMap()
```java
list.stream()
    .flatMap(Collection::stream);
```

Result → `Stream<String>`
✔ Flattens nested structure
✔ Common interview trap

# 7️⃣ Collectors
```java
Map<Integer, List<String>> grouped =
        names.stream()
             .collect(Collectors.groupingBy(String::length));
```

Common collectors:

- `toList()`
- `toSet()`
- `groupingBy()`
- `partitioningBy()`
- `joining()`
- `mapping()`

# 8️⃣ Parallel Streams
```java
names.parallelStream()
     .map(String::toUpperCase)
     .toList();
```

Uses [[ForkJoinPool]].commonPool()

⚠ Not always faster.

When to use:
- Large dataset
- CPU-bound
- Stateless operations
- No shared mutable state

# 9️⃣ Stream vs Collection

|Collection|Stream|
|---|---|
|Stores data|Processes data|
|Eager|Lazy|
|External iteration|Internal iteration|
|Reusable|Single-use|

---

# 🔟 Performance Considerations
- Overhead vs simple loop
- Boxing cost (`Stream<Integer>` vs `IntStream`)
- Lambda allocation
- Avoid in tight loops

Prefer primitive streams:
```java
IntStream.range(1, 100)
         .sum();
```

# 1️⃣1️⃣ Common Pitfalls

## ❌ Reusing Stream
```java
Stream<String> s = names.stream();
s.count();
s.count(); // IllegalStateException
```
Stream is consumed once.

## ❌ Side Effects
```java
List<String> result = new ArrayList<>();

names.stream()
     .forEach(result::add); // Not functional style
```

Better:
`names.stream().toList();`

## ❌ Using Stream for Everything
Loop is sometimes clearer:

# 1️⃣2️⃣ Reduce vs Collect
## reduce()
Immutable reduction:
```java
int sum = Stream.of(1, 2, 3)
        .reduce(0, Integer::sum);
```
## collect()
Mutable reduction:
```java
List<String> list = names.stream()
        .collect(Collectors.toList());
```
# 1️⃣3️⃣ Advanced Example (Real Interview Style)

Find top 3 highest paid employees:
```java
employees.stream()
        .sorted(Comparator.comparing(Employee::getSalary).reversed())
        .limit(3)
        .toList();
```

# 🧠 Senior 1-liners

- Stream = declarative data processing pipeline.
- Lazy until terminal operation.
- Avoid side effects.
- `flatMap()` prevents nested streams.
- Parallel stream ≠ always faster.
- Prefer primitive streams to avoid boxing.
- Stream is single-use.
- Use collect for mutable reduction.
- Streams improve readability, not always performance.
