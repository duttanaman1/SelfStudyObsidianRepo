# 🟢 1️⃣ What is Bytecode?
When you compile:
`javac User.java`
It generates:
`User.class`
This `.class` file contains **bytecode** — platform-independent intermediate instructions.
Executed by the **Java Virtual Machine**

# 2️⃣ Why Bytecode?
> Write once, run anywhere.

`.java → javac → .class (bytecode) → JVM → machine code`

Bytecode is:
- Not machine code
- Not source code
- Stack-based instructions
# 3️⃣ Bytecode Example
Java:
`int add(int a, int b) {     return a + b; }`
Bytecode (simplified):
```java
iload_1
iload_2
iadd
ireturn
```
JVM uses:
- Operand stack
- Local variable array

# 4️⃣ JVM Execution Model
Inside **Java Virtual Machine**:

1. ClassLoader loads class
2. Bytecode verified
3. Interpreter executes bytecode
4. Hot code sent to JIT compiler

# 🟣 5️⃣ What is JIT (Just-In-Time Compilation)?
JIT compiles bytecode into **native machine code at runtime**.
> Interpretation is slower.
JIT makes frequently used code run near native speed.

# 6️⃣ Interpreter vs JIT

|Interpreter|JIT|
|---|---|
|Executes line-by-line|Compiles hot methods|
|Slower|Faster|
|No optimization|Aggressive optimization|
JVM starts with interpreter, then optimizes hot spots.
# 🔥 7️⃣ What is “Hot Code”?
Hot code = frequently executed methods.
JVM tracks:
- Invocation count
- Loop back-edge count
Once threshold crossed → method compiled by JIT.
# 8️⃣ Two JIT Compilers (HotSpot JVM)
In **HotSpot**

## C1 Compiler (Client)
- Fast compilation
- Light optimization

## C2 Compiler (Server)
- Slower compilation
- Heavy optimization
- Better long-term performance

Modern JVM uses:

> Tiered Compilation (C1 + C2 together)

# 9️⃣ Tiered Compilation

Phases:

1. Interpret
2. Compile with C1
3. Profile
4. Recompile with C2

Balance between:

- Startup speed
- Peak performance

# 🔟 JIT Optimizations (Very Important)

## 🔹 Method Inlining
Replace method call with method body.
`a.getValue()`
Becomes direct code → no call overhead.
## 🔹 Escape Analysis
If object does not escape method:
`public void test() {     User u = new User(); }`
JVM may:
- Allocate on stack
- Remove allocation completely

Huge performance boost.
## 🔹 Dead Code Elimination
Remove unused code.
## 🔹 Loop Unrolling
Optimize tight loops.
## 🔹 Lock Elision
Remove unnecessary synchronization.

# 1️⃣1️⃣ Deoptimization
If assumptions fail:

- Class loading changes
- Polymorphism increases

JVM can:

> Revert compiled code back to interpreted mode.

Called deoptimization.

# 1️⃣2️⃣ Why Java Can Be Fast

- Runtime profiling[^1]
- Adaptive optimization[^2]
- Speculative optimization[^3]
- [[Escape analysis]][^4]
- Inlining [^6]

Sometimes faster than C++ in real workloads.

# 1️⃣3️⃣ AOT vs JIT
AOT (Ahead-of-Time):
- Compile before runtime
- Faster startup
- Less runtime optimization

JIT:
- Runtime profiling
- Better long-term performance

---

# 1️⃣4️⃣ Interview Traps

## Q: Why first execution slower?
Because:

- Interpreted initially
- JIT not triggered yet
## Q: Why long-running apps faster?
Because:
- Hot methods optimized
- Better profiling

## Q: Can JIT remove object allocation?
Yes, via escape analysis.

# 🧠 Senior 1-liners

- Bytecode is platform-independent intermediate representation.
- JVM interprets first, compiles later.
- JIT compiles hot code to native.
- Tiered compilation balances startup and performance.
- Escape analysis may eliminate allocations.
- Inlining is biggest performance gain.
- JVM can deoptimize if assumptions break.
- Java performance improves over runtime.

[^1]: JVM collects execution statistics while program runs.
	- Method invocation count
	- Loop iterations
	- Branch frequency
	- Type information (monomorphic / polymorphic)
[^2]: JVM changes optimization strategy dynamically based on profiling data.
	- Interpret method
	- If hot → compile with light optimization (C1)
	- Gather more data
	- Recompile with heavy optimization (C2)
	why it matters
	- Fast startup (no heavy compile immediately)
	- High peak performance later
	- JVM adapts as workload changes
[^3]: JVM makes assumptions based on runtime observations and optimizes aggressively.
[^4]: JVM checks whether an object escapes its method or thread.
	If object does NOT escape:

	JVM may:
	- Allocate it on stack instead of heap
	- Remove allocation completely
	- Remove synchronization
[^6]: Replace method call with actual method body.
	Instead of:
	`int x = obj.getValue();`

	JVM inserts:
	`int x = obj.value;`

	Method call overhead removed:

	- No stack frame creation
	- No virtual dispatch
	- Enables further optimization

	Inlining enables:

	- Dead code elimination
	- Constant folding
	- Loop optimization
	- Escape analysis
