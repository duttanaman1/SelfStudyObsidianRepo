# 1. Basic Structure
A `HashMap` stores data in an **array of buckets**:

- Each bucket holds:
    - A **linked list** (before [[Java 8]])
    - A **linked list + balanced tree (Red-Black Tree)** (Java 8)

Each entry is stored as:
```java
Node<K,V> {
    int hash;
    K key;
    V value;
    Node<K,V> next;
}
```
# 2. How Data is Stored (put operation)
## Step-by-step:
1. Compute hash:
  ```java
hash = hash(key)
   ```
2. Find bucket index:
   ```java
    index = (n - 1) & hash
    ```
    where `n = array length`
3. Insert:
    - If bucket empty → store directly
    - If collision → add to list/tree
# 3. Hash Function
Java improves hash quality using bit manipulation:
```java
hash = key.hashCode() ^ (hashCode >>> 16)
```
👉 Why?
- Spreads bits to reduce collisions
- Uses both high and low bits
# 4. Collision Handling
## Before Java 8:
- Linked list (O(n) worst case)
## Java 8+:
- If bucket size ≥ 8 → convert to **Red-Black Tree**
- If reduced < 6 → back to linked list

👉 Improves worst-case from:
- O(n) → O(log n)
# 5. Resizing (Rehashing)
Triggered when:
```java
size > capacity * loadFactor
```
## Default values:
- Capacity = 16
- Load Factor = 0.75
## What happens:
- Array size doubles
- All elements are rehashed
- Expensive operation ⚠️

# 6. Why capacity is always power of 2
Because:
```java
index = (n - 1) & hash
```

👉 Faster than modulo (`%`)
👉 Ensures uniform distribution
# 7. Time Complexity

| Operation | Average | Worst Case |
| --------- | ------- | ---------- |
| put()     | O(1)    | O(log n)   |
| get()     | O(1)    | O(log n)   |
| remove()  | O(1)    | O(log n)   |
# 8. Key Rules
## ✔️ Keys must obey:
- Proper `hashCode()` implementation
- Proper `equals()` implementation

👉 Otherwise:
- Data loss
- Duplicate keys
- Retrieval failure
# 9. Null Handling
- 1 null key allowed
- Multiple null values allowed

Null key always goes to:
```java
bucket[0]
```
# 10. Important Internal Methods

- `putVal()` → core insertion logic
- `resize()` → doubles capacity
- `treeifyBin()` → converts list → tree
- `hash()` → improves hash distribution
# 11. Fail-Fast Behavior
HashMap iterators are **fail-fast**:
- If modified during iteration → throws
	`ConcurrentModificationException`
# 12. Not Thread-Safe
- `HashMap` is **not synchronized**
- Multi-thread use → use:
    - `ConcurrentHashMap`
    - `Collections.synchronizedMap()`
# 13. Order of Elements

- No guarantee of insertion order
- For ordered maps:
    - `LinkedHashMap` → insertion order
    - `TreeMap` → sorted order
# 14. Optimization Tips
- Set initial capacity if size known
- Use good hash functions
- Avoid too many collisions
- Prefer immutable keys
# 🔑 Key Insight (Interview Highlight)

> "HashMap gives O(1) performance by using hashing + array indexing, and handles collisions via chaining and tree structures."
