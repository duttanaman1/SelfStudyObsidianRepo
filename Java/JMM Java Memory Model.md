# 1️⃣ JVM Memory Structure

## 🔹 Heap (Shared Across Threads)

Heap is where objects live.

It is divided into:

- Young Generation
    - Eden
    - Survivor spaces
- Old Generation
- Metaspace (class metadata, replaced PermGen in [[Java 8]])

---

## 🔹 Stack (Per Thread)
Each thread has:

- Stack frames
- Local variables
- Method calls

Stack memory is automatically cleaned when method exits.
## 🔹 Metaspace
- Stores class metadata
- Grows dynamically
- Located in native memory
# 2️⃣ How Java Memory Management Works
Java uses **Garbage Collection (GC)**.
GC removes objects that are:

> No longer reachable from GC Roots

## GC Roots include:
- Static variables
- Active threads
- Local variables in stack
- JNI references

If an object is reachable → it cannot be collected.

# 3️⃣ What is a Memory Leak in Java?
In Java:

> Memory leak = Objects are still reachable but no longer needed.

Unlike C/C++, it’s not about forgetting `free()`.
It’s about:
- Holding references longer than necessary.

# 4️⃣ Common Causes of Memory Leaks

## 1️⃣ Static Collections

`public class Cache {     private static List<Object> list = new ArrayList<>(); }`

If you keep adding:

`list.add(new Object());`

Objects are never GC’ed because static reference exists.

🔥 Very common in microservices.

---

## 2️⃣ Unclosed Resources

`FileInputStream fis = new FileInputStream("file.txt");`

If not closed:

- Native memory leak
- File descriptor leak

Best practice:

`try (FileInputStream fis = new FileInputStream("file.txt")) { }`

---

## 3️⃣ Listeners Not Deregistered

`button.addActionListener(listener);`

If listener references large object and never removed → leak.

Common in:

- UI apps
- Event-driven systems

---

## 4️⃣ ThreadLocal Misuse

`private static ThreadLocal<User> userHolder = new ThreadLocal<>();`

If you don't remove:

`userHolder.remove();`

Thread pool threads retain values → memory leak.

Very common in:

- Web servers
- [[SpringBoot/Spring Boot]] filters

---

## 5️⃣ Caches Without Eviction

`Map<String, Object> cache = new HashMap<>();`
No size limit → unbounded growth.

Use:
- Caffeine
- Guava Cache
- LRU eviction

---

## 6️⃣ Inner Classes Holding Outer References
Non-static inner class holds reference to outer class.
`class Outer {     class Inner {} }`
Can unintentionally prevent GC.

## 7️⃣ Executors Not Shutdown

`ExecutorService executor = Executors.newFixedThreadPool(10);`

If not shutdown:

- Threads stay alive
- Objects referenced by threads remain

# 5️⃣ Heap vs Native Memory Leaks

## Heap Leak
Objects retained in heap.

## Native Leak

- DirectByteBuffer
- File handles
- JNI memory
- Metaspace growth

---

# 6️⃣ How to Detect Memory Leaks

## Tools:

- VisualVM
- JConsole
- Java Flight Recorder
- Eclipse MAT (Memory Analyzer)
- jmap heap dump

## Signs:

- Increasing heap usage
- Frequent Full GC
- OutOfMemoryError
- High GC pause time

# 7️⃣ Types of OutOfMemoryError

- Java heap space
- GC overhead limit exceeded
- Metaspace
- Direct buffer memory
- Unable to create new native thread

Each has different root cause.

---

# 8️⃣ Best Practices to Avoid Memory Leaks

## ✅ Avoid unnecessary static references

## ✅ Use bounded caches

## ✅ Close resources using try-with-resources

## ✅ Remove ThreadLocal values

## ✅ Shutdown executors

## ✅ Prefer immutable objects

## ✅ Monitor heap in production

## ✅ Avoid retaining large collections

# 9️⃣ Senior-Level Insight

Garbage Collector does NOT prevent leaks.

GC only collects unreachable objects.

If object is reachable but unused → GC will NOT remove it.

That is the definition of Java memory leak.

---

# 🔟 Interview-Ready Summary

Memory management in Java:

- Objects allocated in heap
- GC removes unreachable objects
- Reachability determined from GC roots

Memory leak in Java:

- Unnecessary strong references
- Static collections
- ThreadLocal misuse
- Unbounded caches
- Unclosed resources
