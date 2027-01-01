- What is the strongest guarantee provided by final in Java Memory Model?
    Final fields provide safe publication guarantees. If an object is properly constructed (no `this` escape), other threads will see correctly initialized final fields without synchronization. It prevents reordering of writes to final fields after constructor completion.
    
- Why must instance be volatile in DCL singleton?
    Volatile prevents instruction reordering of object creation steps. It ensures visibility and guarantees that once a reference is visible, the object is fully constructed. Without volatile, DCL is unsafe.
    
- What are the 3 steps in object creation internally?
    Memory allocation → Object initialization → Reference assignment.
    Due to reordering, reference assignment can happen before initialization unless prevented by volatile or synchronization.
    
- Why can partially constructed objects escape?
    Because JVM may reorder instructions, making the reference visible before constructor finishes. If another thread accesses it, fields may appear default initialized.
    
- Difference between HashMap and [[ConcurrentHashMap]] (internals)?
    HashMap is not thread-safe and uses single structure without locking. ConcurrentHashMap uses Compare-And-Swap and fine-grained locking (bin-level locking after [[Java 8]]). It avoids global locks and supports concurrent reads.
    
- Why is HashMap not thread safe even for reads?
    During resize, bucket structure can be modified. Concurrent reads during resize may observe corrupted linked lists, even causing infinite loops (pre-Java 8).
    
- What changed in HashMap after Java 8?
    Buckets convert from linked list to balanced red-black tree when collision count exceeds threshold. This reduces worst-case lookup from O(n) to O(log n).
    
- What is treeify threshold?
    Treeification happens when a bucket contains 8 or more entries.
    However, minimum capacity must be 64 before tree conversion occurs.
    
- What happens if hashCode is constant?
    All entries go into one bucket, causing O(n) lookups.
    In Java 8+, it becomes O(log n) after treeification, but still poor design.
    
- What is load factor?
    Load factor determines resize threshold: capacity × loadFactor.
    Higher load factor reduces memory usage but increases collisions.
    
- When does HashMap resize?
    When size exceeds capacity × loadFactor.
    Resize doubles capacity and rehashes entries.
    
- Difference between fail-fast and fail-safe iterator?
    Fail-fast iterators detect structural modification and throw ConcurrentModificationException.
    Fail-safe iterators operate on a snapshot (e.g., CopyOnWriteArrayList).
    
- Why is ArrayList not thread-safe?
    Structural modifications are not synchronized.
    Concurrent writes can corrupt internal array or size field.
    
- Why Vector is bad in modern systems?
    All methods are synchronized, causing unnecessary contention.
    Fine-grained or concurrent collections are more scalable.
    
- Difference between synchronized and ReentrantLock?
    ReentrantLock provides fairness, tryLock, timeout, and interruptible lock acquisition.
    Synchronized is simpler but less flexible.
    
- What is biased locking?
    JVM optimization that biases a lock toward a single thread.
    Avoids atomic operations if lock is uncontended by other threads.
    
- What is lock escalation?
    JVM upgrades lock states based on contention: biased → lightweight → heavyweight.
    Lightweight uses CAS; heavyweight uses OS mutex when contention increases.
    
- What is CAS?
    Compare-And-Swap is a CPU atomic instruction.
    It compares memory value with expected value and swaps if equal, enabling lock-free algorithms.
    
- What problem does CAS suffer from?
    ABA problem — value changes A→B→A and CAS falsely succeeds.
    Logical state changed but CAS cannot detect it.
    
- How to solve ABA?
    Use versioned references like AtomicStampedReference.
    It attaches a stamp/version so state changes are detectable.
    
- What is happens-before?
    A memory visibility guarantee defined by JMM.
    If A happens-before B, changes in A are visible to B.
    
- Does volatile guarantee atomicity?
    No. It guarantees visibility and ordering only.
    Compound operations like ++ are still non-atomic.
    
- Why is ++ not atomic even on volatile int?
    It’s a read-modify-write sequence.
    Multiple threads can interleave between read and write.
    
- Difference between submit() and execute()?
    submit() returns a Future and captures exceptions inside it.
    execute() doesn’t return anything and uncaught exceptions go to handler.
    
- What is CallerRunsPolicy?
    If thread pool queue is full, task executes in calling thread.
    Provides natural backpressure.
    
- Why is unbounded queue dangerous in ThreadPoolExecutor?
    Tasks accumulate indefinitely under load.
    Can lead to memory exhaustion and latency spikes.
    
- What is thread starvation?
    A thread waits indefinitely for CPU or lock.
    Often caused by high-priority threads or blocking pools.
    
- Why blocking inside [[ForkJoinPool]] is dangerous?
    It reduces available worker threads.
    Since pool size ≈ CPU cores, blocking leads to starvation.
    
- What is work stealing?
    Idle worker steals tasks from another thread’s deque.
    Improves CPU utilization and load balancing.
    
- Parallelism vs concurrency?
    Concurrency = multiple tasks in progress (may interleave).
    Parallelism = tasks executing simultaneously on multiple cores.
    
- What is memory leak in Java?
    Objects remain reachable but are no longer needed.
    GC cannot reclaim them due to lingering references.
    
- Common cause of memory leak?
    Static collections holding references.
    Also ThreadLocal misuse in thread pools.
    
- What is weak reference used for?
    Allows object to be GC’d when no strong refs exist.
    Used in caches like WeakHashMap.
    
- Where are String literals stored?
    In String pool inside heap.
    Ensures deduplication of identical literals.
    
- Difference between String.intern() and literal?
    Literal goes to pool at compile time.
    intern() adds runtime string to pool if absent.
    
- Why is String immutable from security perspective?
    Prevents tampering of shared values (e.g., classpath, file paths).
    Safe for caching and sharing across threads.
    
- What is reflection performance issue?
    Prevents JIT inlining and compile-time optimizations.
    Slower due to dynamic resolution.
    
- When does class loading happen?
    On first active use (e.g., new, static access).
    Lazy loading improves startup performance.
    
- What are class loading phases?
    Loading → Linking → Initialization.
    Initialization runs static blocks.
    
- What happens during linking?
    Verification, preparation (static memory allocation), resolution (symbol references).
    Ensures bytecode safety.
    
- What is Metaspace?
    Native memory area storing class metadata.
    Replaced fixed-size PermGen.
    
- Why was PermGen removed?
    Fixed-size region caused frequent OOM.
    Metaspace grows dynamically in native memory.
    
- Shallow vs deep copy?
    Shallow copies references.
    Deep creates new copies of referenced objects.
    
- Why clone() is broken design?
    Doesn’t enforce deep copy and bypasses constructors.
    Can break invariants.
    
- What is serialization vulnerability?
    Deserialization can execute malicious gadget chains.
    Common attack vector in insecure systems.
    
- How to prevent unsafe deserialization?
    Avoid Java serialization or use ObjectInputFilter.
    Prefer JSON/protobuf.
    
- What is default visibility?
    Package-private.
    Accessible within same package only.
    
- Can private method be overridden?
    No. It’s not visible to subclass.
    
- Can constructor be overridden?
    No. Constructors are not inherited.
    
- Why is Optional not for fields?
    Adds unnecessary object overhead.
    Designed for return types only.
    
- What is escape analysis?
    JIT determines if object escapes method scope.
    If not, it may allocate on stack.
    
- What is JIT speculative optimization?
    Optimizes assuming certain runtime behavior.
    If assumption fails, JVM de-optimizes.
    
- What is de-optimization?
    Rollback of compiled optimized code to interpreter.
    Triggered when speculation invalidates.
    
- thenApply vs thenApplyAsync?
    thenApply may run in same thread completing stage.
    Async version uses executor.
    
- Why commonPool sharing risky in microservices?
    Blocking tasks can exhaust shared pool.
    Impacts unrelated async operations.
    
- What is false sharing?
    Threads modify variables in same cache line.
    Causes excessive cache invalidation.
    
- How to prevent false sharing?
    Padding fields or @Contended.
    Separates hot variables across cache lines.
    
- Why equals must be symmetric?
    If A.equals(B) true, B.equals(A) must also be true.
    Violating breaks collections behavior.
    
- What breaks symmetry example?
    Subclass using instanceof incorrectly in equals.
    Parent may not reciprocate equality.
    
- What is diamond problem in Java?
    Multiple inheritance conflict.
    Resolved by interfaces with explicit override.
    
- Can interface have default method?
    Yes since Java 8.
    Allows backward-compatible API evolution.
    
- Two interfaces same default method?
    Class must override explicitly.
    Avoids ambiguity.
    
- Comparator vs Comparable?
    Comparable defines natural ordering in class.
    Comparator defines external ordering strategy.
    
- Why TreeMap requires consistent comparator?
    Comparator must align with equals.
    Inconsistency causes missing keys.
    
- What is stream short-circuiting?
    Operations like findFirst stop early.
    Improves performance.
    
- Why parallel stream dangerous in IO?
    Uses commonPool; blocking wastes CPU threads.
    Better use custom executor.
    
- NIO vs IO?
    IO is blocking stream-based.
    NIO is buffer-based and supports non-blocking.
    
- What is direct buffer?
    Allocated outside heap.
    Used for faster native IO operations.
    
- What causes direct memory OOM?
    Excess direct buffer allocation.
    Not visible in heap dump.
    
- What is GC root?
    Starting point for reachability analysis.
    Includes stack refs, static fields, JNI refs.
    
- What are GC types in modern JVM?
    G1, ZGC, Shenandoah.
    Designed for low pause and large heaps.
    
- Why G1 good for large heaps?
    Region-based incremental collection.
    Predictable pause times.
    
- What is stop-the-world?
    Application threads paused during GC.
    Ensures heap consistency.
    
- What is safe publication?
    Ensuring object visible fully constructed.
    Achieved via final, volatile, synchronization.
    
- How to achieve safe publication?
    Immutable objects, volatile ref, synchronized block.
    Or static initialization.
    
- What is deadlock?
    Circular dependency between locks.
    Threads wait forever.
    
- How to detect deadlock?
    Thread dump using jstack.
    Shows waiting lock cycles.
    
- What is livelock?
    Threads keep responding but make no progress.
    Unlike deadlock, threads not blocked.
    
- What is starvation?
    Thread never gets CPU/lock access.
    Due to unfair scheduling.
    
- What is backpressure?
    Mechanism to slow producers.
    Prevents overload and memory blowup.
    
- What is immutability advantage in concurrency?
    No synchronization required.
    Thread-safe by design.
    
- Happens-before for thread start?
    Actions before start() visible in new thread.
    Guaranteed by JMM.
    
- Happens-before for thread join?
    Actions inside thread visible after join().
    Ensures completion visibility.
    
- CopyOnWriteArrayList tradeoff?
    Reads are lock-free and fast.
    Writes create new copy — expensive.
    
- Why HashSet uses HashMap internally?
    Stores elements as keys with dummy value.
    Leverages hashing logic.
    
- What is identityHashCode?
    Hash based on object identity, not overridden hashCode.
    Used when logical hash not needed.
    
- Can we rely on finalize()?
    No. Execution is unpredictable.
    Deprecated and unsafe.
    
- What replaced finalize?
    Cleaner or try-with-resources.
    More deterministic resource management.
    
- What is try-with-resources benefit?
    Auto-closes resources.
    Prevents leaks reliably.
    
- What is memory visibility issue?
    One thread updates value but others don’t see it.
    Due to caching and reordering.
    
- ThreadLocal memory leak scenario?
    Thread pool threads retain values.
    Must call remove().
    
- Safe alternative to Thread.stop()?
    Use interrupt flag and cooperative cancellation.
    Avoid abrupt termination.
    
- What is InterruptedException purpose?
    Signals thread interruption.
    Used for cooperative shutdown.
    
- What is structured concurrency idea?
    Treat child tasks as scoped to parent.
    Improves cancellation and lifecycle control.
    
- Future vs CompletableFuture?
    Future is blocking result holder.
    CompletableFuture supports async chaining and composition.
    
- Most common senior-level Java mistake?
    Assuming single-threaded behavior in multi-threaded systems.
    Ignoring memory model and blocking implications.
