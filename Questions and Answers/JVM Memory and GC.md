# 1. What are JVM memory areas and how do they interact during execution?

JVM memory is segmented to isolate responsibilities and optimize GC.

Heap stores all objects and is GC-managed. It is split into Young (Eden + Survivor) and Old Gen. Most allocations happen in Eden.

Stack is per-thread and contains method frames (local variables, operand stack, return info). It is fast, not GC-managed, and cleared automatically when methods return.

Metaspace stores class metadata, method definitions, and runtime constant pool. It uses native memory, so excessive class loading can exhaust system RAM.

Code Cache stores JIT-compiled native code of hot methods for faster execution.

Execution flow: method call → stack frame created → objects allocated in heap → class metadata from metaspace → hot code compiled into code cache.

public void process() {
    Object obj = new Object(); // Heap
    int x = 10; // Stack
}

Senior insight: Always correlate errors with memory area — Heap OOM, Metaspace OOM, StackOverflowError each point to different root causes.

# 2. Why is the Heap divided into Young and Old generations?

Generational hypothesis: most objects die young, few live long.

Young Gen (Eden + Survivor):

- Short-lived objects
- Frequent Minor GC (fast, copy-based)

Old Gen:

- Long-lived objects
- Less frequent but expensive GC

This separation avoids scanning entire heap frequently.

for (int i = 0; i < 1_000_000; i++) {
    new Object(); // dies in Eden
}

Senior insight: If most objects die quickly → optimize Young GC. If Old Gen fills → look for memory retention or large object graphs.

# 3. How does Stack memory differ from Heap in behavior and performance?

Stack is thread-local, LIFO, and extremely fast. Heap is shared, dynamically allocated, and GC-managed.

Stack:

- Stores primitives and references
- No GC overhead
- Limited size → StackOverflowError

Heap:

- Stores actual objects
- Requires GC
- Larger but slower access

void foo() {
    int x = 10; // Stack
    Object obj = new Object(); // obj ref in Stack, object in Heap
}

Senior insight: Avoid large objects in method scope or deep recursion; stack size is limited and non-expandable at runtime.

# 4. What is Metaspace and how is it different from PermGen?

Metaspace replaced PermGen in Java 8 and moved class metadata to native memory.

Key differences:

- PermGen had fixed size → frequent OOM
- Metaspace grows dynamically (until system memory limit)

-XX:MaxMetaspaceSize=256m

Used to cap growth.

Common issue: dynamic class generation (e.g., proxies, frameworks) leading to Metaspace leaks.

Senior insight: If Metaspace OOM happens, suspect classloader leaks, not regular object leaks.

# 5. What is Code Cache and why does it matter for performance?

Code Cache stores JIT-compiled native code of frequently executed methods.

JIT converts bytecode → optimized machine code after detecting “hot” methods.

If Code Cache fills:

- JVM stops compiling → performance degrades

-XX:ReservedCodeCacheSize=256m

Senior insight: High-throughput systems with many dynamic methods (lambdas, proxies) may need larger code cache.

# 6. How does G1 GC work internally?

G1 divides heap into uniform regions and tracks garbage density.

Instead of collecting entire generations, it:

- Identifies regions with most garbage
- Collects them first (“Garbage First”)

Works incrementally with predictable pauses.

-XX:+UseG1GC -XX:MaxGCPauseMillis=200

Senior insight: G1 is region-based, not contiguous memory-based like older collectors → better fragmentation handling.

# 7. When should you use G1 GC?

Use G1 for balanced workloads needing predictable latency and good throughput.

Best for:

- Microservices
- Medium-large heaps (4GB–100GB)
- General-purpose backend systems

Avoid if:

- Ultra-low latency required (<10ms consistently)

Senior insight: G1 is default because it performs well without heavy tuning.

# 8. How does ZGC achieve low latency?

ZGC performs almost all GC work concurrently with application threads.

Key technique:

- Colored pointers (metadata embedded in references)
- Load barriers for safe object relocation

Pause times remain extremely low (<10ms), independent of heap size.

-XX:+UseZGC

Senior insight: ZGC trades CPU for latency—more concurrent work, less pause time.

# 9. When should you use ZGC?

Use ZGC when latency is critical and pauses must be minimal.

Best for:

- Real-time systems
- Trading platforms
- APIs with strict SLAs

Requires:

- Large heap (usually >8GB)
- Modern JVM support

Senior insight: Don’t use ZGC just because it’s “latest”; only when latency justifies CPU overhead.

# 10. How does Shenandoah GC differ from ZGC?

Both are low-latency collectors, but differ in implementation.

Shenandoah:

- Concurrent compaction
- Uses Brooks pointers (indirection layer)

ZGC:

- Uses colored pointers
- More efficient in pointer handling

Senior insight: Shenandoah may have slightly higher overhead but works better in some OpenJDK environments.

# 11. When should you use Shenandoah GC?

Use Shenandoah for low-latency needs where ZGC is not ideal or unavailable.

Best for:

- Moderate latency-sensitive systems
- Environments with Shenandoah-optimized builds

Senior insight: Choice between ZGC vs Shenandoah often depends on JVM distribution and workload characteristics.

# 12. What do -Xms and -Xmx control and why should they often be equal?

-Xms sets initial heap size, -Xmx sets maximum heap size.

If different:

- JVM resizes heap dynamically → causes pauses

-Xms4g -Xmx4g

Prevents resizing overhead.

Senior insight: Fix heap size in production for predictable GC behavior.

# 13. What does -XX:+UseZGC do?

It enables ZGC as the garbage collector.

java -XX:+UseZGC -Xms8g -Xmx8g app.jar

Overrides default GC (G1).

Senior insight: Always explicitly specify GC in production to avoid surprises across JVM versions.

# 14. What are important GC tuning knobs beyond basic flags?

Key ones:

- MaxGCPauseMillis → target pause time (G1)
- InitiatingHeapOccupancyPercent → when concurrent GC starts
- ParallelGCThreads → GC worker threads

-XX:MaxGCPauseMillis=100

Senior insight: Tune based on GC logs, not assumptions.

# 15. How do you approach GC tuning in real systems?

Process:

1. Enable GC logs
2. Identify pause time, frequency, allocation rate
3. Check Young vs Old pressure
4. Adjust heap size or GC parameters

Avoid blind tuning.

Senior insight: GC tuning is workload-driven, not config-driven.

# 16. What is a memory leak in Java if GC exists?

Memory leak = objects are still reachable but no longer needed.

GC cannot clean them because references exist.

Example:

static List<Object> list = new ArrayList<>();
list.add(new Object()); // never removed

Senior insight: Leak = logical bug, not JVM failure.

# 17. What are common causes of memory leaks?

- Static collections growing indefinitely
- Unbounded caches
- ThreadLocal not cleared
- Event listeners not removed
- ClassLoader leaks

ThreadLocal<String> tl = new ThreadLocal<>();
tl.set("data"); // not removed

Senior insight: Anything long-lived holding short-lived objects → leak risk.

# 18. How do you detect memory leaks using profiling tools?

Use JProfiler or VisualVM:

Steps:

- Monitor heap usage trend
- Take heap dump
- Analyze retained size
- Trace GC roots

Look for:

- Dominator tree
- Objects with large retained size

Senior insight: Focus on “retained memory”, not just object count.

# 19. What is retained size vs shallow size?

Shallow size = memory used by object itself
Retained size = memory that would be freed if object is GC’d

Senior insight: Retained size is what matters in leak analysis.

# 20. How does object allocation happen in JVM?

Objects are allocated in Eden using TLAB (Thread Local Allocation Buffer).

Fast path:

- Pointer bump allocation (very fast)

Object obj = new Object();

Senior insight: Allocation is cheap; deallocation (GC) is expensive.

# 21. What is TLAB and why is it important?

TLAB = Thread Local Allocation Buffer

Each thread gets its own allocation region → avoids locking.

Benefits:

- Faster allocation
- Reduced contention

Senior insight: High allocation rate apps benefit heavily from TLAB.

# 22. What happens during Minor GC?

Triggered when Eden fills.

Steps:

- Identify live objects
- Move them to Survivor
- Clear Eden

Fast due to small scope.

Senior insight: Frequent Minor GC is normal and healthy.

# 23. What happens during Major/Full GC?

Triggered when Old Gen fills.

Steps:

- Scan entire heap
- Compact memory
- Remove unreachable objects

Pause is long (Stop-The-World).

Senior insight: Frequent Full GC = red flag.

# 24. How do objects move from Eden to Old Gen?

Flow:
Eden → Survivor (age increases) → Old Gen (after threshold)

Threshold controlled by JVM (adaptive).

Senior insight: Promotion too early → Old Gen pressure.

# 25. What is promotion failure?

When Survivor space cannot hold objects during GC, they are promoted early to Old Gen.

If Old Gen is also full → Full GC triggered.

Senior insight: Indicates memory pressure or mis-sized generations.

# 26. What is allocation failure?

Occurs when JVM cannot allocate object in Eden.

Triggers Minor GC.

Senior insight: High allocation failure frequency → tune Young Gen size.

# 27. How does GC affect latency?

GC pauses stop application threads.

Impact:

- Minor GC → small pauses
- Major GC → long pauses

Low-latency systems require minimizing pause duration.

Senior insight: Latency-sensitive systems care more about pause time than throughput.

# 28. What are Stop-The-World pauses?

During GC, all application threads pause.

Even concurrent collectors have small STW phases.

Senior insight: Goal of modern GC = minimize STW duration, not eliminate it.

# 29. How do you analyze GC logs?

Look for:

- Pause time
- GC frequency
- Heap usage before/after
- Promotion rate

Example:

-Xlog:gc*

Senior insight: GC logs tell you allocation rate, memory pressure, and tuning direction.

# 30. What are best practices for memory and GC tuning?

- Keep -Xms = -Xmx
- Choose GC based on latency vs throughput
- Avoid unnecessary object creation
- Use efficient data structures
- Monitor GC logs regularly

Senior insight: Most GC issues are actually application design issues (object retention, allocation patterns), not JVM problems.
