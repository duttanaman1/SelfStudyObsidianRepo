# Functional Interfaces
Interface with **exactly one abstract method (SAM)**, eligible for lambda implementation.
## @FunctionalInterface
Compile-time safeguard ensuring interface has only one abstract method.
# Core Functional Interfaces (Most Asked)

## Function<T, R>
T → R transformation; `apply()` performs mapping.
```java
import java.util.function.Function;
Function<String, Integer> lengthFn = String::length;
int len = lengthFn.apply("Naman"); // 5


List<String> names = List.of("Java", "Spring", "Kafka");
List<Integer> lengths = names.stream()
        .map(String::length)   // Function<T,R>
        .toList();
        
        
Function<String, String> trim = String::trim;
Function<String, String> upper = String::toUpperCase;

Function<String, String> trimAndUpper = trim.andThen(upper);
String result = trimAndUpper.apply("  java  "); // "JAVA"
```
## Consumer<T,>
Consumes T, returns void;
accept() performs side-effect.
```java
import java.util.function.Consumer;

Consumer<String> printer = System.out::println;
printer.accept("Hello");

Consumer<String> log = s -> System.out.println("Log: " + s);
Consumer<String> save = s -> System.out.println("Saving: " + s);

Consumer<String> combined = log.andThen(save);

combined.accept("Data");
```
## Supplier
Produces T without input; `get()` supplies value.
```java
import java.util.function.Supplier;

Supplier<Double> randomSupplier = Math::random;
double value = randomSupplier.get();

String value = Optional.ofNullable(null)
        .orElseGet(() -> "Default Value"); // Supplier
```
## Predicate<T,>
Boolean condition checker; `test()` returns true/false.
```java
import java.util.function.Predicate;

Predicate<Integer> isEven = n -> n % 2 == 0;
boolean result = isEven.test(4); // true

List<Integer> nums = List.of(1,2,3,4,5,6);
List<Integer> evens = nums.stream()
        .filter(n -> n % 2 == 0)  // Predicate
        .toList();
        
Predicate<String> startsWithJ = s -> s.startsWith("J");
Predicate<String> lengthGreaterThan3 = s -> s.length() > 3;
Predicate<String> combined =
        startsWithJ.and(lengthGreaterThan3);
boolean test = combined.test("Java"); // true
```
# Primitive Specializations
Avoid boxing overhead; e.g., `IntPredicate`, `LongSupplier`.

# Bi-Functional Interfaces
Two input parameters; e.g., `BiFunction<T,U,R>`.

# UnaryOperator / BinaryOperator
Specialized Function where input and output types are same.

# Custom Functional Interface
Used when domain-specific semantics required beyond generic ones.

# Lambda Expressions
## Lambda Expression
Anonymous function implementing functional interface.
Syntax:

`(parameters) -> expression`

## Method Reference
Shorthand lambda referencing existing method (`Class::methodName`).
Types:
- Static method reference
- Instance method reference
- Constructor reference

# Lambda Internals (Very Important for Senior Interviews)

## How Lambda Works Internally
Compiled using **invokedynamic** instruction (not anonymous class).
## invokedynamic
JVM instruction enabling runtime linkage of lambda implementation.

## Lambda vs Anonymous Class
Lambda:
- No separate `.class` file
- Doesn’t create new scope for `this`
- More memory efficient

Anonymous Class:

- Generates synthetic class
- Has its own `this`

## Lambda Object Creation
JVM uses **LambdaMetafactory** to dynamically create implementation.

## Capturing vs Non-Capturing Lambda
**Non-Capturing Lambda**
- No external variables referenced
- JVM may reuse single instance

**Capturing Lambda**
- Captures outer variable
- New instance created per invocation

## Functional Interface + Lambda Binding
Lambda doesn’t “belong” to interface; it’s converted to an implementation at runtime.

## Serialization of Lambda
Not serializable by default unless FI extends `Serializable`.

## Performance Consideration
Lambdas are lighter than anonymous classes due to dynamic invocation model.

# Stream API Relation (Interview Linkage)
Lambdas power functional-style APIs introduced in **Java 8**, especially Streams.

## Functional Composition
`andThen()` → sequential chaining
`compose()` → reverse chaining
`Predicate.and()/or()/negate()` → logical composition

# Lambda – Common Interview Edge Cases

## 1️⃣ Can a functional interface have multiple abstract methods?
❌ No — must have **exactly one abstract method (SAM)**.
```java
@FunctionalInterface
interface MyFI {
    void run();
    // void stop(); // ❌ compile error
}
```

## 2️⃣ Do default/static methods break Functional Interface contract?
❌ No — only abstract methods count.
```java
@FunctionalInterface
interface MyFI {
    void run();

    default void log() {}
    static void helper() {}
}
```

## 3️⃣ Do `Object` methods count as abstract methods?
❌ No — `equals`, `hashCode`, `toString` don’t break SAM rule.
``` java
@FunctionalInterface
interface MyFI {
    void run();
    boolean equals(Object o); // allowed
}
```

## 4️⃣ Can lambda throw checked exception?
❌ Only if FI method declares it.
```java
@FunctionalInterface
interface Task {
    void execute() throws Exception;
}

Task t = () -> { throw new Exception(); }; // ✅ allowed
```

## 5️⃣ What does “Effectively Final” mean?
Local variables used inside lambda must not be reassigned.
```java
int x = 10;

Runnable r = () -> System.out.println(x);

// x = 20; ❌ compile error
```
## 6️⃣ Does lambda create a new `this` reference?
❌ No — it uses enclosing class `this`.
```java
class Demo {
    void test() {
        Runnable r = () -> System.out.println(this); // refers to Demo
    }
}
```
Anonymous class:
```java
Runnable r = new Runnable() {
    public void run() {
        System.out.println(this); // refers to anonymous class
    }
};
```
## 7️⃣ Are lambdas serializable?
❌ Not by default.
```java
@FunctionalInterface
interface Task extends java.io.Serializable {
    void run();
}
```
## 8️⃣ Are lambdas lazily executed?
⚠ Depends on usage.
Streams → lazy
Direct invocation → immediate
```java
Stream.of(1,2,3)
      .filter(x -> x > 1); // not executed yet

.forEach(System.out::println); // terminal → executed
```

## 9️⃣ Capturing vs Non-Capturing Lambda
Non-capturing → JVM may reuse instance.
```java
Runnable r = () -> System.out.println("Hi");
```
Capturing → new instance per capture.
```java
int x = 10;
Runnable r = () -> System.out.println(x);
```
# 🔥 Tricky Senior-Level Lambda Internals Questions

## 1️⃣ How are lambdas implemented internally?

✔ Using `invokedynamic` (not anonymous classes).
✔ JVM uses `LambdaMetafactory` to generate implementation at runtime.

They do **NOT** generate separate `.class` files like anonymous classes.

## 2️⃣ Why is lambda more memory efficient than anonymous class?
Anonymous class:
- Creates new synthetic class
- Separate `.class` file
- Has its own `this`

Lambda:
- Uses dynamic bytecode generation
- No extra class file
- May reuse instance (non-capturing case)

## 3️⃣ Why must captured variables be effectively final?
Because lambda captures **value**, not variable reference.
Compiler copies variable into synthetic field.
If modification allowed → race conditions + inconsistent state.

## 4️⃣ Where is captured variable stored?
Inside generated lambda object as a private final field.
Conceptually like:
```java
class SyntheticLambda implements Runnable {
    private final int x;
    SyntheticLambda(int x) { this.x = x; }
}
```
## 5️⃣ Does lambda improve performance?
✔ Usually yes vs anonymous class
✔ Non-capturing lambdas may be singleton
✔ JIT can inline aggressively

But:
- Capturing lambdas allocate objects
- Overuse inside tight loops may cause GC pressure

## 6️⃣ Can lambda access instance variables?
✔ Yes — instance variables don’t need to be final.
```java
class Demo {
    int count = 0;

    void test() {
        Runnable r = () -> count++; // allowed
    }
}
```
Because instance variables live on heap, not stack.

## 7️⃣ What happens if two overloaded methods accept different FI types?
Ambiguous without type hint.
```java
void process(Function<String,String> f) {}
void process(Consumer<String> c) {}

process(s -> s.toUpperCase()); // ❓ ambiguous
```

Fix:
```java
process((Function<String,String>) s -> s.toUpperCase());
```
## 8️⃣ Difference between lambda and method reference internally?
No difference — method reference compiles to lambda form via `invokedynamic`.
```java
Function<String, Integer> f1 = s -> s.length();
Function<String, Integer> f2 = String::length;
```
Both use same runtime mechanism.

## 9️⃣ Why can’t lambda have multiple statements without braces?
Because:
- Single expression → implicit return
- Multiple → must use block + explicit return
```java
x -> x + 1        // implicit return
x -> { return x + 1; } // explicit
```

## 🔟 What is the biggest misunderstanding about lambdas?
They are NOT:
- Closures in full functional sense
- Anonymous classes
- Always zero-cost

They are:
- Lightweight runtime-generated objects
- Backed by `invokedynamic`
- Context-dependent in allocation
