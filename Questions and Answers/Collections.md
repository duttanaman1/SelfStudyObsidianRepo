---
tags:
  - linker-exclude
---
# 1. How does HashMap handle hash collisions internally?
Collision happens when multiple keys map to the same bucket index.

[[Java 8]]+ uses:
- Array of buckets
- Each bucket = linked list → converted to tree (Red-Black Tree) on high collisions

Flow:
1. hash(key) → index
2. If bucket empty → insert
3. If collision → traverse list or tree → compare using equals()

Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

Senior insight:
Hash quality matters more than map size; bad hashCode() → performance degrades to O(n).
# 2. What is treeification in HashMap and why does it happen at 8 nodes?
When a bucket has ≥ 8 entries, it converts from LinkedList → Red-Black Tree.

Why:
- LinkedList lookup = O(n)
- Tree lookup = O(log n)

Thresholds:
- TREEIFY_THRESHOLD = 8
- UNTREEIFY_THRESHOLD = 6 (on resize/shrink)

Also requires:
- Capacity ≥ 64 (otherwise resize instead of treeify)

Senior insight:
Treeification protects against hash collision attacks and poor hash functions.

# 3. How does HashMap resizing work and what is its cost?
Resize happens when size > capacity × load factor (default 0.75).

Process:
- Capacity doubles
- All entries are rehashed and redistributed

newCapacity = oldCapacity * 2;

Cost:
- O(n) rehashing
- Temporary performance spike

Senior insight:
Frequent resizing = avoid by initializing with expected capacity.

# 4. Why is HashMap not thread-safe?
Concurrent writes can:

- Corrupt internal structure
- Cause infinite loops (pre-Java 8)
- Lose updates

Senior insight:
Use [[ConcurrentHashMap]] for concurrent access; never wrap HashMap with manual sync unless necessary.

# 5. How does LinkedHashMap maintain insertion or access order?
LinkedHashMap extends HashMap and adds a doubly linked list across entries.

Modes:
- Insertion order (default)
- Access order (used for LRU)

Each access moves node to tail.

Senior insight:
Order maintenance adds slight overhead but enables powerful patterns like caching.

# 6. How do you implement an LRU cache using LinkedHashMap?

Override removeEldestEntry().
```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LRUCache(int capacity) {  
        super(capacity, 0.75f, true);  
        this.capacity = capacity;  
    }  
  
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {  
        return size() > capacity;  
    }  
}
```

Senior insight:
This is simplest LRU, but not thread-safe → wrap or use Concurrent alternatives.[^1]

# 7. What is CopyOnWriteArrayList and when should you use it?
It creates a new copy of array on every write.

Reads:
- Lock-free
- Very fast

Writes:
- Expensive (copy entire array)
```java
CopyOnWriteArrayList<Integer> list = new CopyOnWriteArrayList<>();
list.add(1);
```

Use cases:
- Read-heavy, write-rare scenarios
- Event listeners

Senior insight:
Avoid for write-heavy workloads → memory + CPU overhead is huge.

# 8. Why is iteration safe in CopyOnWriteArrayList?
Iterator works on snapshot of array at creation time.
```java
for (int x : list) {
    list.add(10); // no ConcurrentModificationException
}
```

Senior insight:
Consistency is weak (snapshot), not real-time view.

# 9. What are the trade-offs of CopyOnWriteArrayList?
Pros:
- Thread-safe without locks for reads
- No ConcurrentModificationException

Cons:
- High memory usage
- Slow writes

Senior insight:
Great for config data, listeners—not for dynamic collections.

# 10. How does PriorityQueue work internally?
Implemented as a binary heap (min-heap by default).

Properties:
- Parent ≤ children
- Stored in array

Index relationships:

- Parent = (i - 1) / 2
- Left child = 2*i + 1

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.add(10);
pq.add(5);
```

Senior insight:
Insertion/removal = O(log n), peek = O(1).

# 11. How does heapify work in PriorityQueue?
When inserting:
- Add at end
- Bubble up (heapify-up)

When removing:
- Replace root with last element
- Bubble down (heapify-down)

Senior insight:
Heap operations maintain ordering without full sorting.

# 12. Can PriorityQueue be used as max-heap?
Yes, using custom comparator.

```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
```
Senior insight:
Default is min-heap; max-heap is just comparator inversion.

# 13. What is NavigableMap and how is it different from Map?
NavigableMap extends SortedMap and provides navigation methods.

Key features:
- Range queries
- Closest match lookups

NavigableMap<Integer, String> map = new TreeMap<>();

Senior insight:
Used when ordering + range queries are required.

# 14. How does TreeMap work internally?
TreeMap is implemented using Red-Black Tree.

Properties:
- Self-balancing BST
- Guarantees O(log n) operations

```java
TreeMap<Integer, String> map = new TreeMap<>();
```
Senior insight:
Sorted structure → slower than HashMap but predictable performance.

# 15. What are floorKey and ceilingKey in TreeMap?
floorKey(k):
- Greatest key ≤ k

ceilingKey(k):
- Smallest key ≥ k
```java
map.floorKey(10);
map.ceilingKey(10);
```

Senior insight:
Very useful in range queries, time-series data, scheduling systems.

# 16. What are other important NavigableMap methods?
- lowerKey(k) → strictly less than k
- higherKey(k) → strictly greater than k
- subMap(from, to) → range view

Senior insight:
These operations avoid full scans → efficient queries.

# 17. When should you use TreeMap over HashMap?
Use TreeMap when:

- Sorted keys required
- Range queries needed
- Nearest match queries needed

Avoid when:
- Only key-value lookup needed (HashMap faster)

Senior insight:
Choose based on access pattern, not habit.

# 18. What are common pitfalls with HashMap keys?
- Mutable keys
- Poor hashCode()
- Inconsistent equals/hashCode
```java
class Key {
    int id;
}
```

Senior insight:
Keys must be immutable.

# 19. What is load factor in HashMap?

Load factor determines resize threshold.

Default = 0.75

Threshold = capacity × load factor

Senior insight:
Higher load factor → less memory, more collisions.

# 20. What are best practices for collection usage in high-performance systems?
- Prefer HashMap for O(1) access
- Use [[ConcurrentHashMap]] for [[Concurrency|concurrency]]
- Avoid unnecessary synchronization
- Choose data structure based on access pattern
- Pre-size collections when possible

Senior insight:
Performance issues are often due to wrong data structure choice, not algorithm complexity.

[^1]: ConcurrentHashMap + synchronized LRU list
