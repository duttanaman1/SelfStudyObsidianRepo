Introduced in **Java 7**
Used heavily by **Parallel Streams** (since **[[Java 8]]**)

---

# 1️⃣ What is ForkJoinPool?

`ForkJoinPool` is a specialized thread pool designed for:

> Divide-and-conquer parallelism (recursive task splitting).

It efficiently executes tasks that:
- Can be split into smaller subtasks
- Are CPU-bound
- Benefit from parallel execution

# 2️⃣ Core Idea – Fork & Join
Algorithm pattern:

1. **Fork** → split task into smaller subtasks
2. Execute subtasks in parallel
3. **Join** → combine results

## Example: Sum of Array
```java
class SumTask extends RecursiveTask<Long> {

    private final int[] arr;
    private final int start, end;
    private static final int THRESHOLD = 100;

    SumTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++)
                sum += arr[i];
            return sum;
        }

        int mid = (start + end) / 2;
        SumTask left = new SumTask(arr, start, mid);
        SumTask right = new SumTask(arr, mid, end);

        left.fork();               // run async
        long rightResult = right.compute();  // compute directly
        long leftResult = left.join();       // wait for result

        return leftResult + rightResult;
    }
}
```

Usage:
```java
ForkJoinPool pool = new ForkJoinPool();
long result = pool.invoke(new SumTask(arr, 0, arr.length));
```

---

# 3️⃣ RecursiveTask vs RecursiveAction

|Type|Returns value?|
|---|---|
|RecursiveTask<T>|✔ Yes|
|RecursiveAction|❌ No|

# 4️⃣ Work-Stealing Algorithm (Most Important Concept)
Each worker thread has:

- Its own deque (double-ended queue)

Execution behavior:
- Thread pushes subtasks to its own queue
- Executes from head
- If idle → steals from tail of another thread

This is called:
> Work Stealing

## Why Work Stealing?
- Reduces contention
- Improves CPU utilization
- Balances uneven workloads

# 5️⃣ Common ForkJoinPool
Parallel streams use:

`ForkJoinPool.commonPool()`

Example:
`list.parallelStream()     .map(String::toUpperCase)     .toList();`

Uses common pool internally.

# 6️⃣ Default Parallelism
By default:
`#CPU cores - 1`

Can override:
`-Djava.util.concurrent.ForkJoinPool.common.parallelism=8`

---

# 7️⃣ When To Use ForkJoinPool?
✔ CPU-bound tasks
✔ Large recursive computation
✔ Parallel divide-and-conquer
✔ Data processing

---

# 8️⃣ When NOT To Use It?
❌ Blocking I/O
❌ DB calls
❌ Network calls

Because:

ForkJoinPool expects non-blocking tasks.
Blocking → thread starvation.

# 9️⃣ Thread Starvation Problem
If you do:
`parallelStream().forEach(x -> {     Thread.sleep(1000); });`
All threads block.
No thread available for stealing.
System throughput collapses.

# 🔟 ManagedBlocker (Advanced)
ForkJoinPool provides:
`ForkJoinPool.managedBlock(...)`
Used when blocking is unavoidable.
Rarely used in business code.

# 1️⃣1️⃣ ForkJoinPool vs ThreadPoolExecutor

|ForkJoinPool|ThreadPoolExecutor|
|---|---|
|Work-stealing|Shared queue|
|Best for small tasks|Best for independent tasks|
|Recursive splitting|Fixed tasks|
|CPU-bound|I/O-bound|

# 1️⃣2️⃣ Performance Insights
- Very efficient for fine-grained tasks
- Too small tasks → overhead
- Too large tasks → no parallelism
- Threshold tuning is critical

# 1️⃣3️⃣ Real Interview Questions

## Q: Why fork one task and compute the other directly?
`left.fork(); right.compute(); left.join();`

Because:
- Reduces thread creation overhead
- Current thread does useful work
- Better work stealing
## Q: Why parallel stream sometimes slower?
- Small dataset
- Blocking operations
- Boxing overhead
- Context switching

## Q: Is ForkJoinPool suitable for microservices?
Only for:
- CPU-bound in-memory computation

Not for:
- REST calls
- DB calls

# 🧠 Senior 1-liners

- ForkJoinPool implements work-stealing scheduler.
- Designed for recursive divide-and-conquer.
- Each thread has its own deque.
- Idle threads steal tasks from others.
- Parallel streams use common pool.
- Not suitable for blocking tasks.
- Threshold tuning impacts performance.
- Best for CPU-bound workloads.
- Blocking inside FJP causes starvation.
