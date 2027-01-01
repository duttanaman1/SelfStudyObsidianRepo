# 1. How do Java Streams work internally and what is lazy evaluation?
Streams are pipelines of operations processed on-demand. Intermediate operations (map, filter) are lazy and do nothing until a terminal operation is invoked.

Execution model:
- Source → intermediate ops → terminal op
- Data flows element-by-element (not stage-by-stage)
```java
List<String> result = list.stream()
    .filter(s -> s.startsWith("A")) // lazy
    .map(String::toUpperCase) // lazy
    .toList(); // triggers execution
```

Lazy evaluation enables:
- Optimization (fusion of operations)
- Avoids unnecessary computation

Senior insight:
Think of streams as “query plans” executed only when needed, not immediate transformations.

# 2. What is short-circuiting in Streams?
Short-circuiting stops processing early when result is determined.

Examples:
- findFirst()
- anyMatch()
- limit()

boolean exists = list.stream()
    .anyMatch(x -> x > 100);

Processing stops as soon as condition is met.

Senior insight:
Short-circuiting + laziness = major performance win on large datasets.

# 3. What are pitfalls of parallel streams?

Parallel streams use ForkJoinPool.commonPool().

Problems:

- Thread contention
- Blocking operations (I/O) degrade performance
- Shared mutable state causes race conditions

list.parallelStream()
    .forEach(System.out::println);

Senior insight:
Parallel streams are good for CPU-bound, stateless operations—not I/O or synchronized code.

# 4. When should you avoid parallel streams?

Avoid when:

- Task is small (overhead > benefit)
- Involves I/O or blocking calls
- Requires ordering guarantees
- Uses shared mutable state

Senior insight:
Parallelism is not free; measure before using.

# 5. What is Optional and what problem does it solve?

Optional represents presence/absence of a value, avoiding null checks.

Optional<String> name = Optional.ofNullable(getName());

Encourages:

- Explicit handling of missing values
- Functional style

Senior insight:
Optional is for return types, not fields or parameters.

# 6. What are correct usage patterns for Optional?

Use:

- map → transform value
- flatMap → avoid nested Optionals
- orElse / orElseGet → default values

String val = optional
    .map(String::toUpperCase)
    .orElse("default");

Senior insight:
Prefer orElseGet when default is expensive.

# 7. What are common Optional anti-patterns?

- Using Optional in fields (adds overhead)
- Calling get() without check
- Wrapping everything in Optional unnecessarily

optional.get(); // unsafe

Senior insight:
Optional is not a replacement for every null—it’s for API clarity.

# 8. What are Records and why are they useful?

Records are immutable data carriers with auto-generated methods.

record User(String name, int age) {}

Generates:

- constructor
- getters
- equals/hashCode
- toString

Senior insight:
Use records for DTOs, not entities with behavior.

# 9. What are Sealed Classes and what problem do they solve?

Sealed classes restrict which classes can extend them.

sealed class Shape permits Circle, Rectangle {}

Ensures:

- Controlled hierarchy
- Better exhaustiveness checks

Senior insight:
Useful for domain modeling where type set is fixed.

# 10. What is Pattern Matching in Java?

Pattern matching simplifies type checks and casting.

if (obj instanceof String s) {
    System.out.println(s.length());
}

No explicit cast needed.

Senior insight:
Reduces boilerplate and improves readability.

# 11. How does pattern matching work with switch?

Switch supports type patterns and guards.

switch (obj) {
    case String s -> System.out.println(s);
    case Integer i -> System.out.println(i);
    default -> {}
}

Senior insight:
Combines polymorphism-like behavior without inheritance.

# 12. What is the var keyword and what are its limitations?

var enables local variable type inference.

var list = new ArrayList<String>();

Limitations:

- Only for local variables
- Cannot be null without context
- Type still static (not dynamic)

Senior insight:
Use var when type is obvious; avoid when it hurts readability.

# 13. When should you avoid using var?

Avoid when:

- Type is not obvious
- Reduces readability
- Complex generics involved

Senior insight:
Clarity > brevity in production code.

# 14. What are switch expressions and how are they different from switch statements?

Switch expressions return a value and avoid fall-through.

int result = switch (day) {
    case MONDAY -> 1;
    case TUESDAY -> 2;
    default -> 0;
};

No break needed.

Senior insight:
Switch becomes expression-oriented, aligning with functional style.

# 15. What are advantages of switch expressions?

- Concise syntax
- No fall-through bugs
- Exhaustiveness checks

Senior insight:
Safer and more predictable than traditional switch.

# 16. What are text blocks and when should you use them?

Text blocks allow multi-line strings using """.

String json = """
{
  "name": "John",
  "age": 30
}
""";

Removes need for escape characters.

Senior insight:
Great for JSON, SQL, XML—improves readability significantly.

# 17. How do Streams and Optional work together?

Optional can be converted to stream.

optional.stream()
    .map(String::toUpperCase)
    .forEach(System.out::println);

Senior insight:
Unifies API usage between collections and optional values.

# 18. What are best practices for Streams in production?

- Avoid side effects
- Prefer method references
- Use sequential streams by default
- Keep pipelines simple

Senior insight:
Streams are for transformation, not business logic orchestration.

# 19. How do records interact with immutability?

Records are shallowly immutable:

- Fields are final
- But contained objects may still be mutable

record Data(List<String> list) {}

Senior insight:
Immutability depends on field types, not just record keyword.

# 20. What are key improvements in Java 8–21 overall?

- Functional programming (Streams, Optional)
- Better concurrency (CompletableFuture, Virtual Threads)
- Data modeling (Records, Sealed Classes)
- Cleaner syntax (var, switch expressions, text blocks)

Senior insight:
Java evolved from verbose OOP → hybrid functional + modern concurrency model.
