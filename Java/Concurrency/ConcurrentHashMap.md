# **Segmentation (historical)**

- Pre-[[Java 8]] → map divided into segments (each a mini hash table with its own lock)
- `concurrencyLevel` → number of segments → parallel writes scale up to this limit
- Lock striping → only one thread per segment blocked, others proceed
- Downside → uneven key distribution → hotspot segment becomes bottleneck

**Java 8+ shift (important)**

- Segments removed → single table with **bin-level locking + CAS**
- Better space + less contention → adaptive locking (lock only when needed)

# **CAS + volatile**

- CAS (Compare-And-Swap) → lock-free updates for insert/update if no contention
- `volatile` → guarantees visibility of updates across threads
- Flow
    - Try CAS to insert node in bucket
    - If contention → fallback to synchronized block on bin
- Resize → cooperative (multiple threads help rehash)

```java
map.put(key, value); // internally: CAS → if fail → lock bin
```

**Key idea**

- Fast path = lock-free
- Slow path = minimal locking

# **Weak consistency**
- Iterators are **weakly consistent** → no ConcurrentModificationException
- Reflects **some** updates, not guaranteed all
- Never blocks writers

```java
for (K k : map.keySet()) {    // may miss recent updates or see partial state}
```

**Why this design**
- Strong consistency ⇒ global locking ⇒ kills scalability
- Weak consistency ⇒ high throughput

# **Why `size()` lies**

- No global lock → counting while updates happening
- Value can be stale/inaccurate during concurrent writes

**How it works internally**

- Uses **baseCount + counterCells (striped counters)**
- Multiple threads update different counters → reduce contention
- Aggregation is eventually consistent

```java
int size = map.size(); // approximation under concurrency
```

**Accurate alternative**

```java
long exact = map.mappingCount(); // closer, but still not atomic snapshot
```

---

# **Interview takeaway (say this first)**

- “Java 8 ConcurrentHashMap is mostly lock-free using CAS, locks only at bucket level”
- “Iterators are weakly consistent to avoid blocking”
- “size() is approximate due to striped counters and no global lock”
