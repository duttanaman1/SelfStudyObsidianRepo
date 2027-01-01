Multithreading = multiple threads executing concurrently within a single JVM process.

- Thread = lightweight unit of execution
- Shares heap memory
- Has its own stack

Used for:

- High throughput APIs
- Parallel processing
- Async I/O
- Background tasks

# Using ExecutorService (Best Practice)
```java
ExecutorService executor = Executors.newFixedThreadPool(5);

executor.submit(() -> {
    System.out.println("Running in pool");
});

executor.shutdown();
```
✅ Always prefer [[Executor Framework|Executor framework]] in production.

# 2️⃣ Core Multithreading Problems
## 🔥 Race Condition
Two threads modify shared state simultaneously → inconsistent results.
## 🔥 Visibility Problem
Thread updates variable but other thread doesn't see updated value.
## 🔥 Atomicity Problem
Operation like `count++` is NOT atomic.

# 3️⃣ Making Variables Thread-Safe
## 1️⃣ `volatile`[^1]
Ensures:
- Visibility
- No reordering

Does NOT ensure atomicity.
`private volatile boolean running = true;`

Use for:
- Flags
- Status indicators
## 2️⃣ `synchronized`
Ensures:
- Mutual exclusion: When multiple threads modify shared data, synchronization ensures that Only ONE thread executes the critical section at a time.
- Visibility[^3]
- Atomic Execution.[^4]
- Happens-before guarantee

```java
public synchronized void increment() {
    count++;
}
```

Or block-level:
`synchronized (this) {     count++; }`

## 3️⃣ Atomic Classes (Best for counters)[^2]
```java
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();
```

- Lock-free
- Uses CAS (Compare-And-Swap)
- High performance

## 4️⃣ Concurrent Collections
Instead of:
`HashMap ArrayList`
Use:
```java
ConcurrentHashMap
CopyOnWriteArrayList
BlockingQueue

ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();
```

# 4️⃣ Making Methods Thread-Safe

## ✅ Strategy 1: Make Method Stateless (Best Practice)

`public int sum(int a, int b) {     return a + b; }`

No shared state → automatically thread-safe.
## ✅ Strategy 2: Use Synchronization
```java
public synchronized void updateBalance(int amount) {
    balance += amount;
}
```
## ✅ Strategy 3: Use Immutable Objects
```java
final class User {
    private final String name;
    private final int age;
}
```
Immutable = inherently thread-safe.
## ✅ Strategy 4: Thread Confinement
Keep variable inside method:
```java
public void process() {
    List<String> list = new ArrayList<>();
}
```
Local variables are thread-safe.

## ✅ Strategy 5: Use Locks (Advanced)
```java
private final ReentrantLock lock = new ReentrantLock();

public void update() {
    lock.lock();
    try {
        count++;
    } finally {
        lock.unlock();
    }
}
```

Gives:
- tryLock
- Fairness
- Better control than synchronized

---

# 5️⃣ Thread Safety Best Practices (Senior-Level)

- ✅ Prefer immutability over synchronization
- ✅ Avoid sharing mutable state
- ✅ Use ExecutorService (never raw threads in prod)
- ✅ Limit thread pool size
- ✅ Avoid blocking inside [[ForkJoinPool]]
- ✅ Always shutdown executors
- ✅ Use Atomic over synchronized for counters
- ✅ Prefer [[ConcurrentHashMap]] over synchronizedMap

# 8️⃣ Advanced Interview Trap Questions
## Q: Is `volatile int count` thread-safe?
❌ No (not atomic)
## Q: Is `ConcurrentHashMap` fully synchronized?
❌ No — uses segment-level locking / CAS
## Q: Is String thread-safe?
✅ Yes (immutable)
## Q: Is local variable thread-safe?
✅ Yes (stack confined)

[^1]: In Java, `volatile` is a keyword applied to a field. It ensures **Visibility**.

	Normally, for performance reasons, CPUs cache variables in local registers or L1/L2 caches. If Thread A changes a variable, Thread B might keep reading the old value from its own cache.

	When you mark a variable as `volatile`:

	1. **Direct Read/Write:** All reads and writes go directly to "Main Memory" (RAM), bypassing local CPU caches.
	2. **Happens-Before Relationship:** It guarantees that any thread reading the variable will see the most recent write by any other thread.

	> **Note:** Volatile does **not** provide atomicity. If two threads try to increment a volatile variable (`i++`) at the same time, they can still overwrite each other because `i++` is actually three separate steps (read, increment, write).
[^3]: In multithreading:

	Each thread can cache variables locally.

	Without synchronization:

	- Thread A updates variable
	- Thread B may not see updated value

	With synchronization:

	- JVM forces memory flush to main memory
	- Other threads see latest value

	This is called the **happens-before relationship**.
[^4]: Synchronization ensures:

	- All operations inside block execute as one logical unit
	- No interleaving by other threads
[^2]: Atomic operations are those that happen all at once—they are "indivisible." In Java, this is primarily handled by the `java.util.concurrent.atomic` package (e.g., `AtomicInteger`, `AtomicReference`).

	Atomics provide both **Visibility** (like volatile) and **Atomicity**. They use a low-level CPU instruction called **Compare-And-Swap (CAS)**.
	How CAS Works:
	Instead of locking the whole thread, the CPU checks: _"Is the current value still what I think it is? If yes, update it. If no, someone else changed it, so I’ll try again."_
