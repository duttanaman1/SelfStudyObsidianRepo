# CompletableFuture – Execution Model (Deep Dive)
Introduced in **[[Java 8]]**
`CompletableFuture` is not just a Future.
It is:
> A completion-stage graph executed asynchronously.
Understanding its **execution model** is critical for senior interviews.

# 1️⃣ Mental Model
A `CompletableFuture` forms a:
`Dependency graph of stages`
Each stage:
- Runs when previous stage completes
- May run synchronously OR asynchronously
- May use calling thread OR thread pool

# 2️⃣ Three Execution Modes
## Mode 1: Synchronous (Same Thread)
`CompletableFuture.supplyAsync(() -> "Hello")     .thenApply(s -> s + " World");`
`thenApply()` runs:
👉 In the SAME thread that completed previous stage.

That means:
- No new thread
- No scheduling
- No [[ForkJoinPool]] usage here

Execution thread = the one that completes previous stage.
# Mode 2: Asynchronous (Common ForkJoinPool)
`.thenApplyAsync(s -> s + " World");`

Now it runs:
👉 On `ForkJoinPool.commonPool()`
Uses the same pool as parallel streams.
# Mode 3: Custom Executor
`ExecutorService executor = Executors.newFixedThreadPool(4);  .thenApplyAsync(s -> s + " World", executor);`
Now it runs on:
👉 Your custom thread pool
This is the recommended production approach.

# 3️⃣ Default Execution Rules

|Method|Thread Used|
|---|---|
|thenApply()|Same thread|
|thenApplyAsync()|ForkJoinPool.commonPool()|
|thenApplyAsync(fn, executor)|Provided executor|

# 4️⃣ Important: Who Completes the Stage?
This is critical.
If you do:
```java
CompletableFuture<String> cf =
    CompletableFuture.supplyAsync(() -> "Hello");

cf.thenApply(s -> s + " World");
```
``` java
CompletableFuture<String> cf =     
CompletableFuture.supplyAsync(() -> "Hello");  cf.thenApply(s -> s + " World");
```

The `thenApply` runs on:

👉 The thread that completes supplyAsync.

Usually:

- ForkJoinPool worker thread

But if you manually complete:

`CompletableFuture<String> cf = new CompletableFuture<>(); cf.thenApply(...);  cf.complete("Hello");`

Then:

👉 The thread calling `complete()` executes dependent stages.

---

# 5️⃣ Execution Graph (Visual Thinking)

Think of it as:

`Stage A    |    v Stage B    |    +-----> Stage C`

Each stage:

- Registers as a dependent action
- Triggered when upstream completes
- May execute immediately or be scheduled

---

# 6️⃣ ForkJoinPool & CompletableFuture

By default async stages use:

`ForkJoinPool.commonPool()`

Important:

- Parallel streams
- CompletableFuture async
- Some internal JDK tasks

All share the SAME common pool.

This can cause starvation.

---

# 7️⃣ Blocking Problem (Very Important)

If you do:

`CompletableFuture.supplyAsync(() -> {     Thread.sleep(2000);     return "Done"; });`

You block a ForkJoin worker thread.

If enough tasks block:

👉 Common pool starvation
👉 Application slowdown
👉 Parallel streams affected

This is a production anti-pattern.

---

# 8️⃣ Best Practice in Microservices

Always use custom executor for I/O:

`ExecutorService ioExecutor =     Executors.newCachedThreadPool();  CompletableFuture.supplyAsync(() -> callRestApi(), ioExecutor);`

Rule:

CPU-bound → common pool
I/O-bound → dedicated executor

---

# 9️⃣ Internal Mechanics (Advanced)

Internally, `CompletableFuture`:

- Stores dependent actions in a stack-like structure
- Uses lock-free CAS operations
- When completed:
    - Pops dependent stages
    - Triggers them
    - May execute inline or enqueue

This makes it:

Very lightweight and scalable.

---

# 🔟 Async Chain Example (Thread Flow)

`CompletableFuture.supplyAsync(() -> "A")     .thenApply(s -> s + "B")     .thenApplyAsync(s -> s + "C")     .thenApply(s -> s + "D")     .join();`

Thread flow:

- supplyAsync → ForkJoin worker
- thenApply → previous/last worker thread used
- thenApplyAsync → possibly another worker
- thenApply → same worker that executed previous stage

---

# 1️⃣1️⃣ thenCompose vs thenApply (Execution Impact)

`thenApply()      // maps value
`thenCompose() // flattens future`

`thenCompose` avoids nested futures and creates cleaner execution chains.

|          | thenApply                                                                                            | thenApplyAsync                                                                | thenCompose                                                                                                       | thenCombine                                                                                                                                                                                                                                     |
| -------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|          | **Transform result synchronously**                                                                   | **Transform result asynchronously**                                           | **Flatten async dependency (avoid nested futures)**                                                               | **Combine two independent futures**                                                                                                                                                                                                             |
|          | CompletableFuture.supplyAsync(() -> 10).thenApply(x -> x * 2);                                       | CompletableFuture.supplyAsync(() -> 10)  <br>.thenApplyAsync(x -> x * 2);<br> | CompletableFuture.supplyAsync(() -> 10)  <br>.thenCompose(x -> CompletableFuture.supplyAsync(() -> x + " done")); | CompletableFuture<Integer> cf1 = CompletableFuture.supplyAsync(() -> 10);<br>CompletableFuture<Integer> cf2 = CompletableFuture.supplyAsync(() -> 20);<br><br>CompletableFuture<Integer> result =<br>    cf1.thenCombine(cf2, (a, b) -> a + b); |
| Behavior | - Runs in **same thread** that completed previous stage<br>- No thread switch → faster, low overhead | - Runs in **separate thread (ForkJoinPool)**<br>- Always async boundary       | - Input → `T`<br>- Function returns → `CompletableFuture<U>`<br>- Output → flattened `CompletableFuture<U>`       | - Waits for **both futures**<br>- Combines results using BiFunction                                                                                                                                                                             |
| Use      | - Lightweight transformations<br>- No blocking / I/O                                                 | - Heavy computation / blocking logic<br>- Avoid blocking caller thread        | Sequential async calls (API → DB → another API)                                                                   | - Parallel calls → merge result<br>- Example: fetch user + fetch orders                                                                                                                                                                         |
| Risk     | If previous stage completes on main thread → you block it                                            |                                                                               |                                                                                                                   |                                                                                                                                                                                                                                                 |

# 1️⃣2️⃣ Exception Handling Execution
```java
.exceptionally(ex -> "Fallback") 
.handle((res, ex) -> ...) 
.whenComplete((res, ex) -> ...)
```
Execution follows same sync/async rules.

Exception stages run on:

- Same thread unless Async variant used.

|Feature|exceptionally()|handle()|
|---|---|---|
|Trigger|only on failure|always|
|Input|Throwable|(result, Throwable)|
|Output|same type|can change type|
|Use|fallback only|transform + recover|

# 1️⃣3️⃣ join() vs get()

|join()|get()|
|---|---|
|unchecked exception|checked exception|
|preferred in streams|legacy style|

Both BLOCK calling thread.

Blocking inside FJP thread → bad.

# 1️⃣4️⃣ Advanced Interview Insight

## Q: Why does CompletableFuture sometimes run on main thread?
Because:
Non-async methods run in the thread that completes the previous stage.
Not necessarily a thread pool.

## Q: Why is commonPool dangerous in servers?
It is:
- Shared
- Limited threads
- CPU-core sized

Blocking tasks exhaust it quickly.

# 1️⃣5️⃣ Senior-Level Summary

- CompletableFuture builds dependency graph.
- Execution is stage-driven, not task-driven.
- Non-async → caller/completer thread.
- Async → common pool unless custom executor provided.
- Blocking in common pool causes starvation.
- Custom executors are mandatory for I/O workloads.
- Completion triggers dependent stages immediately.
- Lightweight lock-free design.
