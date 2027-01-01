# Core Difference (most important)

- **LinkedHashMap** → maintains **insertion order (or access order)** using hash table + doubly linked list
- **TreeMap** → maintains **sorted order (natural/comparator)** using Red-Black Tree
# Data Structure & Internals

## LinkedHashMap

- Hash table + **doubly linked list**
- Each node → `before` & `after` pointers maintain order
- Extends HashMap
- Order modes:
    - insertion-order (default)
    - access-order (used in LRU cache)

``` java
LinkedHashMap<Integer, String> map =
    new LinkedHashMap<>(16, 0.75f, true); // access-order
```

## TreeMap

- Based on **Red-Black Tree** (self-balancing BST)
- Sorted by:
    - natural ordering (`Comparable`)
    - custom `Comparator`
- Implements NavigableMap

``` java
TreeMap<Integer, String> map = new TreeMap<>();
// or custom comparator
TreeMap<Integer, String> map2 = new TreeMap<>((a, b) -> b - a);
```
## Null Handling
- LinkedHashMap → allows **1 null key + multiple null values**
- TreeMap → ❌ **no null key** (throws NPE, due to comparison), values allowed
## Memory & Performance
### LinkedHashMap
- Extra memory → due to linked list pointers
- Better cache locality than TreeMap
- Faster for most CRUD operations
### TreeMap
- Higher memory → tree nodes + balancing metadata
- Slower due to tree rotations
- But supports ordered operations efficiently
