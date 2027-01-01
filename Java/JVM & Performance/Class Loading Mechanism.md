# 1️⃣ What is Class Loading?
Class Loading = Process of loading `.class` bytecode into JVM memory and converting it into runtime structure.

Happens:
- First time class is referenced
- Not at JVM startup (lazy loading)

# 2️⃣ Class Loading Phases (Very Important)
There are **3 major phases**:

1. Loading
2. Linking
3. Initialization
## 🟢 1️⃣ Loading
JVM:

- Reads `.class` file
- Creates `Class<?>` object in heap
- Stores metadata in Metaspace
Done by ClassLoader.

Example:
`Class<?> clazz = Class.forName("com.example.User");`

Triggers loading.
## 🟡 2️⃣ Linking
Linking has 3 sub-phases:
### a) Verification
- Bytecode verification
- Security checks
- Type safety validation

Prevents:
- Illegal memory access
- Stack overflow tricks
- Corrupted bytecode

### b) Preparation

- Allocate memory for static variables
- Assign default values

`static int count = 10;`

At preparation:
`count = 0`

Not 10 yet.

### c) Resolution
- Replace symbolic references with direct references
- Method/field linking

Example:

`User → resolved to memory address`

## 🔵 3️⃣ Initialization
Now actual static assignments execute.
`static int count = 10; static {     System.out.println("Loaded"); }`

Now:
`count = 10 Static block runs`

# 3️⃣ When is Class Initialized?
Initialization happens when:

✔ New instance created
✔ Static method invoked
✔ Static field accessed
✔ Reflection forces it
✔ `Class.forName()` used

# 4️⃣ ClassLoader Hierarchy (Parent Delegation Model)
In **HotSpot**
```
Bootstrap ClassLoader
        ↓
Platform ClassLoader
        ↓
Application ClassLoader
```

## 🔹 Bootstrap ClassLoader
- Loads core Java classes
- `java.lang.*`
- Written in native code
- No parent

## 🔹 Platform ClassLoader
Loads:
- JDK internal libraries

## 🔹 Application ClassLoader
Loads:
- Classes from classpath
- Your application code

# 5️⃣ Parent Delegation Model

When a class is requested:

1. Ask parent
2. Parent asks its parent
3. Until Bootstrap
4. If not found → load itself

Why?

Security + Prevent duplicate loading.

Example:

Your app cannot override `java.lang.String`.

---

# 6️⃣ Custom ClassLoader

You can extend:

`public class MyLoader extends ClassLoader {     @Override     protected Class<?> findClass(String name) {         // load bytecode manually     } }`

Used in:

- Application servers
- Plugin systems
- OSGi
- Dynamic module loading

---

# 7️⃣ Class Loading in Spring Boot

**[[SpringBoot/Spring Boot]]**:

- Uses reflection
- Uses classpath scanning
- Uses proxies
- Loads beans dynamically

---

# 8️⃣ Class Unloading

Class can be unloaded when:

✔ ClassLoader becomes unreachable
✔ No active instances
✔ No references to Class object

Important:

Classes loaded by Bootstrap are never unloaded.

---

# 9️⃣ Common Interview Traps

---

## Q: What is difference between ClassNotFoundException and NoClassDefFoundError?

|ClassNotFoundException|NoClassDefFoundError|
|---|---|
|Checked|Error|
|During loading|During runtime|
|Class missing|Class was present but failed init|

## Q: Why parent delegation is important?
Prevents:

- Core class override
- Duplicate loading
- Security issues

---

## Q: When are static blocks executed?

During initialization phase.

---

# 🔟 Real Execution Example

`class A {     static {         System.out.println("A loaded");     } }`

`A obj = new A();`

Sequence:

- Load
- Link
- Initialize
- Print

---

# 🧠 Senior 1-liners

- Class loading is lazy.
- Loading → Linking → Initialization.
- Preparation assigns default values.
- Initialization assigns actual static values.
- Parent delegation prevents core override.
- Each class loader defines namespace boundary.
- Classes are identified by (ClassLoader + ClassName).
- Class unloading requires ClassLoader GC.
- Reflection can trigger initialization.
- Custom class loaders enable plugin architecture.
