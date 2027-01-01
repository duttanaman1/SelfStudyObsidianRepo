Introduced in **Java 5** (`java.util.concurrent`)
The Executor Framework decouples:
> Task submission from task execution.

Instead of manually creating threads:
`new Thread(() -> doWork()).start();`

You delegate execution to an **Executor**.
# 1️⃣ Core Problem It Solves
Without Executor:
- Uncontrolled thread creation
- No lifecycle management
- Hard to scale
- Risk of resource exhaustion

Executor framework provides:

✔ Thread reuse
✔ Queueing
✔ Scheduling
✔ Resource control
✔ Separation of concerns

# 2️⃣ Core Interfaces
```java
Executor     
	↓ 
ExecutorService
     ↓ 
ScheduledExecutorService
```

## 2.1 Executor
Basic contract:
`void execute(Runnable command);`
Fire-and-forget execution.
## 2.2 ExecutorService
Adds lifecycle + Future support.
`submit() invokeAll() shutdown()`
## 2.3 ScheduledExecutorService
Supports:
- Delayed execution
- Periodic execution
# 3️⃣ ThreadPoolExecutor (Most Important Class)
Most real-world executors are backed by:
`ThreadPoolExecutor`

Constructor (conceptually):
```java
ThreadPoolExecutor(
    corePoolSize,
    maximumPoolSize,
    keepAliveTime,
    workQueue,
    threadFactory,
    rejectionHandler
)
```
# 4️⃣ How ThreadPoolExecutor Works
## Key Components
1. Worker threads
2. Task queue
3. Rejection policy
## Execution Flow
When task submitted:
1. If active threads < corePoolSize → create new thread
2. Else → put task in queue
3. If queue full and threads < maxPoolSize → create new thread
4. If queue full and max threads reached → reject task
# 5️⃣ Types of Thread Pools (Executors Factory)
From `Executors` utility class:
## Fixed Thread Pool
`Executors.newFixedThreadPool(n)`
- Fixed number of threads
- Unbounded queue
⚠ Risk: unbounded memory growth

## Cached Thread Pool
`Executors.newCachedThreadPool()`
- No core threads
- Unlimited max threads
- Good for short-lived tasks

⚠ Risk: thread explosion
## Single Thread Executor
`Executors.newSingleThreadExecutor()`

- Sequential execution
- Single worker thread
## Scheduled Thread Pool
`Executors.newScheduledThreadPool(n)`
- Supports delays and periodic execution
## Work-Stealing Pool
`Executors.newWorkStealingPool()`
Backed by **[[ForkJoinPool]]**
Good for CPU-bound tasks.
# 6️⃣ Rejection Policies
When pool is saturated:

| Policy              | Behavior              |
| ------------------- | --------------------- |
| AbortPolicy         | Throws exception      |
| CallerRunsPolicy    | Caller executes task  |
| DiscardPolicy       | Silently drops        |
| DiscardOldestPolicy | Drops oldest in queue |
Production systems often use:
✔ CallerRunsPolicy (backpressure)[^1]

# 7️⃣ Runnable vs Callable

| Runnable             | Callable                    |
| -------------------- | --------------------------- |
| No return            | Returns value               |
| No checked exception | Can throw checked exception |
Submitting Callable returns:
`Future<T>`
# 8️⃣ Future Interface
Represents async result:
```java
future.get()      // blocking
future.cancel()
future.isDone()
```
⚠ `get()` blocks thread.

# 9️⃣ Executor Lifecycle
Very important for interviews.
```java
shutdown()        // graceful
shutdownNow()     // forceful
awaitTermination()
```
Forgetting shutdown → memory leak.
# 🔟 CPU-bound vs IO-bound Pools
## CPU-bound
Threads ≈ number of cores
Example:
- Computation
- Data processing
## IO-bound
Threads > cores
Example:
- REST calls
- DB calls
- File I/O

Rule of thumb:
`Threads = cores * (1 + wait_time / compute_time)`

# 1️⃣1️⃣ Common Production Mistakes
❌ Using Executors factory methods blindly
❌ Not limiting queue size
❌ Blocking inside [[ForkJoinPool]]
❌ Forgetting shutdown
❌ Sharing commonPool in [[Microservices|microservices]]

# 1️⃣2️⃣ Advanced Internals
ThreadPoolExecutor uses:

- ctl atomic integer (state + worker count)
- CAS operations
- Worker inner class
- runWorker() main loop
- getTask() pulls from queue

State transitions:

`RUNNING → SHUTDOWN → STOP → TIDYING → TERMINATED`

# 1️⃣3️⃣ Comparison

|Executor|ForkJoinPool|CompletableFuture|
|---|---|---|
|Task-based|Recursive tasks|Stage-based graph|
|Queue-based|Work-stealing|Completion-driven|
|General purpose|CPU parallelism|Async composition|
# 1️⃣4️⃣ Interview Questions
## Q: Why not use Executors.newFixedThreadPool in production?
Because:
- Uses unbounded LinkedBlockingQueue
- Can cause OOM under heavy load

Better:
Manually create ThreadPoolExecutor with bounded queue.

## Q: Difference between execute() and submit()?

|execute|submit|
|---|---|
|No return|Returns Future|
|Exceptions uncaught|Exceptions wrapped|
## Q: What happens if queue is full?
Rejection handler invoked.

# 1️⃣5️⃣ Senior-Level Summary

- Executor abstracts thread management.
- ThreadPoolExecutor is the core implementation.
- Execution flow depends on core size, max size, queue.
- Rejection policy defines overload behavior.
- Future blocks; [[CompletableFuture]] composes.
- Always tune pool size based on workload.
- Avoid unbounded queues in production.
- Shutdown properly to avoid resource leaks.
- CallerRunsPolicy = natural throttling mechanism.
- Executors factory methods hide dangerous defaults.
- Unbounded queues kill systems slowly.
- [[ForkJoinPool]] must not block.
- Always shutdown executors.
- Never blindly use commonPool in [[Microservices|microservices]].
- Thread pools are resource governors — treat them like DB connections.

[^1]: `CallerRunsPolicy` is a **RejectionHandler** used by `ThreadPoolExecutor`.

	It activates when:
	- Pool has reached `maximumPoolSize`
	- Queue is full
	- A new task is submitted
	Instead of throwing exception or discarding the task:
	> The thread that calls `submit()` executes the task itself.
