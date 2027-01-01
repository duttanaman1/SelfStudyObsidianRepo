# 🟢 1️⃣ Object Lifecycle in Java
## Phases:

1. **Class Loading**
2. **Object Creation** (Heap Allocation)
3. **Initialization**
4. **Usage**
5. **Eligible for GC**
6. **Garbage Collection**
![[Java Object Lifecycle.png]]
# 1️⃣ Class Loading
Handled by **Java Virtual Machine**
Phases:
- Loading
- Linking
- Initialization

`User user = new User();`

Triggers class loading if not already loaded.
![[Class Loading Mechanism#2️⃣ Class Loading Phases (Very Important)]]

# 2️⃣ Object Creation (Heap Allocation)

`User user = new User();`

Steps internally:
- Memory allocated in heap
- Fields assigned default values
- Constructor executed
- Reference stored in stack

# 3️⃣ Object Initialization Order

Order:
1. Static block
2. Static variables
3. Instance variables
4. Instance initializer block
5. Constructor
```java
class Demo {
    static { System.out.println("Static block"); }

    { System.out.println("Instance block"); }

    Demo() {
        System.out.println("Constructor");
    }
}
```

# 4️⃣ Object Becomes Eligible for GC
Object is eligible when:
- No strong references
- Goes out of scope
- Explicitly set to null
- Reassigned

`User user = new User(); user = null;  // Eligible for GC`

# 🟣 2️⃣ Garbage Collection (GC)
## What is GC?
Automatic memory management that reclaims heap memory of unreachable objects.
Managed by **Java Virtual Machine**

# 🧠 How GC Works (High Level)
Java heap divided into:
- Young Generation
- Old Generation
- Metaspace

## 🟢 Young Generation
- Eden space
- Survivor spaces (S0, S1)

New objects created in Eden.

Minor GC:
- Cleans young gen
- Surviving objects move to survivor space
- Eventually promoted to old gen

## 🔵 Old Generation
Stores long-lived objects.
Major GC / Full GC:

- Cleans old generation
- More expensive

## 🟡 Metaspace
Stores:
- Class metadata
- Method info

Replaced PermGen in **[[Java 8]]**

# 🔥 Types of GC
Modern collectors:
- Serial GC
- Parallel GC
- G1 GC (default in **Java 9**)
- ZGC
- Shenandoah

# 🟢 Reachability Types
Java has 4 reference types:
1. Strong
2. Soft
3. Weak
4. Phantom

## Strong Reference (Default)

`User user = new User();`
Not collected while strong reference exists.

## Weak Reference

`WeakReference<User> ref = new WeakReference<>(new User());`
Collected on next GC cycle.
Used in caches.

## Soft Reference
Collected only under memory pressure.
Better for cache.

## Phantom Reference
Used for cleanup tracking after GC.

# 🔥 Finalization (Deprecated Concept)
Old way:
```java
@Override
protected void finalize() throws Throwable {
    System.out.println("Cleaning up");
}
```

Issues:
- Unpredictable
- Performance hit
- Deprecated since **Java 9**

Use:
- try-with-resources
- AutoCloseable

# 🟢 Object Resurrection (Interview Trap)

If `finalize()` assigns `this` to static reference → object resurrecte

# 🔥 GC Triggers
GC may run when:
- Heap full
- System.gc() called (hint only)
- Allocation failure
- Metaspace full

# 🟢 Minor vs Major GC

|Minor GC|Major GC|
|---|---|
|Young gen|Old gen|
|Faster|Slower|
|Frequent|Less frequent|

# 🔥 Memory Leak in Java?
Occurs when:

- Objects still strongly referenced
- Static collections
- Listener not removed
- ThreadLocal misuse
- Caches without eviction

Example:
`static List<User> cache = new ArrayList<>();`

Never cleared → leak.

# 🧠 Senior-Level GC Concepts

## 1️⃣ Stop-the-World (STW)
Application threads paused during GC.
Goal of modern collectors:
- Minimize pause time
## 2️⃣ Mark & Sweep
Basic algorithm:
1. Mark reachable objects
2. Sweep unmarked objects
Modern collectors add:
- Copying
- Compaction
- Region-based collection (G1)

## 3️⃣ G1 GC Concept
Heap divided into regions.
- Collects most garbage-first
- Predictable pause time
- Region-based compaction

# 🧠 Senior 1-liners

- Object lives in heap; reference lives in stack.
- GC works on reachability, not null.
- Minor GC cleans young generation.
- Promotion happens after surviving multiple cycles.
- Strong reference prevents collection.
- Weak reference enables cache eviction.
- GC pauses are called Stop-the-World.
- finalize() is unreliable and deprecated.
- Memory leak in Java = unintentional strong reference retention.
- G1 collects regions, not entire heap.

# 1️⃣ Why G1 Was Introduced?

Older collectors:

- Parallel GC → high throughput, long pauses
- CMS → lower pauses, but fragmentation issues

Problem:

> Large heaps (8GB, 16GB, 32GB+) caused unpredictable long stop-the-world pauses.

G1 Goal:
- Predictable pause time
- Good throughput
- Handle large heaps efficiently

# 2️⃣ Core Idea of G1

> Instead of collecting entire generations, G1 collects **regions with most garbage first**.

Heap is divided into **equal-sized regions** (1MB–32MB each).

Not fixed Young/Old memory blocks anymore.

---

# 3️⃣ Heap Structure in G1

Traditional:

`Young | Old`

G1:

`Region 1 Region 2 Region 3 ... Region N`

Each region can dynamically act as:

- Eden
- Survivor
- Old
- Humongous

---

# 4️⃣ How G1 Works Internally

## Step 1 – Marking Phase (Concurrent)

- Finds live objects
- Runs mostly concurrently with application
- Minimal pause

---

## Step 2 – Region Selection

G1 calculates:

> Which regions contain the most garbage?

It maintains:

- Live object percentage
- Garbage percentage
- Cost of collection

Then selects regions with highest reclaim value.

---

## Step 3 – Evacuation (Stop-The-World)

- Live objects copied to new regions
- Garbage left behind
- Old region freed completely

This avoids fragmentation.

---

# 5️⃣ Minor GC in G1

Young-only collection:

- Collect Eden + Survivor regions
- Promote surviving objects

Short pause.

---

# 6️⃣ Mixed GC

After marking:

G1 collects:

- Some Young regions
- Some Old regions with high garbage

This balances pause time.

---

# 7️⃣ Humongous Objects

If object size > 50% of region size:

- Allocated directly in Old regions
- Called Humongous allocation
- Can cause fragmentation issues

Example:

`byte[] largeArray = new byte[20_000_000];`

---

# 8️⃣ Pause Time Goal

Key JVM flag:

`-XX:MaxGCPauseMillis=200`

G1 tries to meet this target.

Important:

> It’s a goal, not a guarantee.

---

# 9️⃣ Why It’s Called "Garbage First"

Because it prioritizes:

- Regions with highest garbage
- Highest memory reclaim per pause cost

Collect most garbage with least pause.

---

# 🔟 Comparison with Old Collectors

|Feature|Parallel GC|CMS|G1|
|---|---|---|---|
|Predictable pause|❌|⚠|✔|
|Handles large heap|⚠|⚠|✔|
|Fragmentation|Yes|Yes|No|
|Region-based|❌|❌|✔|

---

# 1️⃣1️⃣ Important Internal Concepts

## 🔹 Remembered Sets
Tracks cross-region references.
Why needed?

If:
- Region A references object in Region B
- B cannot be collected blindly

Remembered set tracks this efficiently.

## 🔹 Card Table
Heap divided into small cards (~512 bytes).
Used to track modified memory areas.
Helps in incremental marking.

## 🔹 Concurrent Phases
G1 runs many phases concurrently:
- Concurrent marking
- Concurrent cleanup
- Minimal full pause

Reduces stop-the-world time.

# 1️⃣2️⃣ When G1 Is Good Choice

✔ Large heap (>8GB)
✔ Low latency requirements
✔ [[Microservices]] with moderate memory
✔ Balanced throughput + pause

# 1️⃣3️⃣ When G1 Is Not Ideal

❌ Extremely low-latency trading systems
❌ Small heap applications
❌ Very allocation-heavy workloads with huge objects

Then consider:

- ZGC
- Shenandoah

# 1️⃣4️⃣ Real Production Insight
Common tuning:

`-XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:InitiatingHeapOccupancyPercent=45`

Monitor:
- GC pause time
- Promotion rate
- Humongous allocation count

Use tools:
- jstat
- jcmd
- GC logs
