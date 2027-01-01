# **What it is:**
JVM analyzes whether an **object created in a method** “escapes” the method or thread.
“Escaping” means the object is **referenced outside** the method or thread (e.g., returned, stored in a field, or passed to another thread).
# **Why it matters:**
If an object **does not escape**, JVM can:
Allocate it **on the stack** instead of the heap → avoids GC overhead
Eliminate synchronization (`lock elision`) for objects only used by a single thread
Inline object creation to improve performance
```java
public class EscapeExample {
    // Does NOT escape → can be stack allocated
    public void doSomething() {
        User user = new User(); // only used inside method
        user.setName("Alice");
    }

    // Escapes → heap allocation needed
    public User createUser() {
        User user = new User();
        return user; // escapes method, needs heap allocation
    }
}
```

Reduces heap allocation and **GC pressure**
Improves performance for **short-lived objects**
Enables **lock elision**: no need to actually lock synchronized blocks if object is thread-local

In short, **Escape Analysis lets JVM decide whether it can safely skip heap allocation or synchronization** based on how the object is used.
