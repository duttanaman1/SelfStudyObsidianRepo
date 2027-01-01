---
tags:
  - linker-exclude
---
# 1. What is the difference between synchronized, ReentrantLock, and StampedLock?

All provide mutual exclusion but differ in flexibility and performance characteristics.

synchronized is JVM-managed, simple, and automatically releases lock. It is reentrant and optimized heavily in modern JVMs (biased locking, lock elision).

ReentrantLock is more flexible:

- Try-lock with timeout
- Interruptible locking
- Fairness option

Lock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}

StampedLock introduces optimistic reads and read/write locks:

- Optimistic read avoids locking unless conflict detected
- Higher throughput for read-heavy workloads

long stamp = lock.tryOptimisticRead();
if (!lock.validate(stamp)) {
    stamp = lock.readLock();
}

Senior insight:

- synchronized → default choice (simplest, safe)
- ReentrantLock → when you need control (timeouts, fairness)
- StampedLock → read-heavy systems with low contention

# 2. What guarantees does volatile provide and what is happens-before?

volatile ensures visibility, not atomicity.

When a variable is declared volatile:

- Writes by one thread are immediately visible to others
- Prevents CPU and compiler reordering around it

volatile boolean flag = false;

happens-before means:

- A write to a volatile variable happens-before every subsequent read of that variable

flag = true; // Thread A
if (flag) { // Thread B sees latest value
}

Senior insight:

- volatile ≠ thread-safe for compound operations
- Use it for flags, state indicators, not counters

# 3. When should you use ThreadLocal and what are its risks?

ThreadLocal provides thread-confined storage—each thread gets its own copy.

Use cases:

- User context (request ID, auth)
- DB connections per thread
- Non-thread-safe objects (e.g., DateFormat)

ThreadLocal<String> context = ThreadLocal.withInitial(() -> "default");

Risk:

- Memory leaks in thread pools if not cleared

context.remove(); // critical in pooled threads

Senior insight:
ThreadLocal values live as long as thread lives, not request → dangerous in long-lived pools.

# 4. What is the difference between CountDownLatch, CyclicBarrier, Semaphore, and Phaser?

They solve different coordination problems.

CountDownLatch:

- One-time latch
- Threads wait until count reaches zero

latch.await();
latch.countDown();

CyclicBarrier:

- Reusable barrier
- All threads wait for each other

barrier.await();

Semaphore:

- Controls access to limited resources
- Uses permits

semaphore.acquire();
semaphore.release();

Phaser:

- Advanced, dynamic version of barrier
- Supports multiple phases and dynamic registration

Senior insight:

- Latch → one-time event
- Barrier → group sync
- Semaphore → resource control
- Phaser → complex phased workflows

# 5. How does ExecutorService work and what are common thread pool types?

ExecutorService abstracts thread management.

FixedThreadPool:

- Fixed number of threads
- Good for CPU-bound tasks

Executors.newFixedThreadPool(10);

CachedThreadPool:

- Creates threads as needed
- Good for short-lived async tasks
- Risk of unbounded threads

WorkStealingPool:

- Uses ForkJoinPool
- Tasks steal work from others
- Efficient for parallel workloads

Executors.newWorkStealingPool();

Senior insight:

- Avoid CachedThreadPool in production unless controlled
- Prefer bounded pools with queue limits

# 6. What are key components inside a ThreadPoolExecutor?

Core elements:

- Core pool size
- Max pool size
- Work queue
- Rejection policy

new ThreadPoolExecutor(
    5, 10,
    60, TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(100)
);

Rejection policies:

- Abort (default)
- CallerRuns
- Discard

Senior insight:
Thread pool tuning = controlling concurrency + backpressure.

# 7. What is CompletableFuture and why is it powerful?

CompletableFuture enables async, non-blocking pipelines.

It combines:

- Future (result holder)
- CompletionStage (pipeline)

CompletableFuture.supplyAsync(() -> fetch())
    .thenApply(data -> transform(data))
    .thenAccept(System.out::println);

Senior insight:
It enables declarative async flow instead of manual thread handling.

# 8. Difference between thenApply, thenApplyAsync, thenCompose, thenCombine?

thenApply:

- Transform result synchronously

thenApplyAsync:

- Runs in separate thread

thenCompose:

- Flattens nested futures (like flatMap)

.thenCompose(id -> fetchDetails(id))

thenCombine:

- Combines two independent futures

f1.thenCombine(f2, (a, b) -> a + b);

Senior insight:
thenCompose avoids nested futures → critical for clean async flows.

# 9. How do you handle exceptions in CompletableFuture?

Methods:

- exceptionally → fallback on error
- handle → access both result and exception

future.exceptionally(ex -> "default");

future.handle((res, ex) -> {
    if (ex != null) return "error";
    return res;
});

Senior insight:
Prefer handle when you need unified success + failure logic.

# 10. What is JEP 425 Virtual Threads and why are they important?

Virtual Threads are lightweight threads managed by JVM, not OS.

They allow:

- Millions of threads
- Blocking code without scalability issues

Thread.startVirtualThread(() -> {
    System.out.println("Hello");
});

Senior insight:
They eliminate need for complex async code in many cases.

# 11. What is thread pinning in Virtual Threads?

Pinning occurs when virtual thread cannot unmount from carrier thread.

Causes:

- synchronized blocks
- native calls
- blocking I/O not supported

Impact:

- Reduces scalability

Senior insight:
Avoid synchronized in virtual threads; use locks instead.

# 12. What is structured concurrency (JEP 453)?

Structured concurrency treats multiple threads as a single unit of work.

Benefits:

- Better error handling
- Automatic cancellation
- Scoped lifecycle

try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    scope.fork(() -> task1());
    scope.fork(() -> task2());
    scope.join();
}

Senior insight:
It brings “structured programming” to concurrency.

# 13. How does ConcurrentHashMap work internally (Java 7 vs Java 8+)?

Java 7:

- Segment-based locking
- Each segment is independently locked

Java 8+:

- No segments
- Uses CAS + synchronized on bins
- Tree bins (Red-Black tree) for high collisions

map.put("key", "value");

Senior insight:
Java 8 improved scalability by reducing lock granularity.

# 14. How does ConcurrentHashMap achieve thread safety without full locking?

Uses:

- CAS for updates
- synchronized only on contention
- volatile for visibility

Reads are mostly lock-free.

Senior insight:
Design goal = maximize read concurrency, minimize locking.

# 15. What is CAS and where is it used?

CAS (Compare-And-Swap):

- Atomic operation
- Updates value only if expected value matches

AtomicInteger ai = new AtomicInteger(0);
ai.compareAndSet(0, 1);

Used in:

- ConcurrentHashMap
- Atomic classes

Senior insight:
CAS avoids locking but can lead to retry loops under contention.

# 16. What is the ABA problem in CAS?

Value changes A → B → A, CAS thinks nothing changed.

Solution:

- Versioning (AtomicStampedReference)

Senior insight:
Rare but critical in lock-free structures.

# 17. What is happens-before in concurrency?

Defines memory visibility guarantees.

Examples:

- Lock release → lock acquire
- volatile write → read
- thread start/join

Senior insight:
Without happens-before, behavior is undefined.

# 18. What are common concurrency pitfalls?

- Race conditions
- Deadlocks
- Livelocks
- Starvation

Example deadlock:

synchronized(a) {
    synchronized(b) {}
}

Senior insight:
Always design lock ordering.

# 19. What is backpressure in thread pools?

When tasks are produced faster than consumed.

Handled via:

- Bounded queues
- Rejection policies

Senior insight:
Without backpressure → system collapse.

# 20. When should you prefer virtual threads over thread pools?

Use virtual threads when:

- High concurrency
- Blocking I/O workloads
- Simpler code preferred

Avoid when:

- CPU-bound tasks
- Heavy synchronization

Senior insight:
Virtual threads shift bottleneck from threads → CPU/resources.
