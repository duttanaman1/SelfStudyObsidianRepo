# What is Reflection?

**Reflection** → Ability of a program to inspect and manipulate classes, methods, fields, and constructors at runtime.
Provided via `java.lang.reflect` package.
# 1️⃣ Basic Reflection Flow
```java
Class<?> clazz = Class.forName("com.example.User");

Object obj = clazz.getDeclaredConstructor().newInstance();

Method method = clazz.getDeclaredMethod("getName");
Object result = method.invoke(obj);
```

✔ Load class dynamically
✔ Create instance
✔ Invoke method at runtime

---

# 2️⃣ Getting Class Object
```java
User user = new User();

Class<?> c1 = User.class;
Class<?> c2 = user.getClass();
Class<?> c3 = Class.forName("com.example.User");
```

Three ways:
- Compile-time reference
- Runtime instance
- Fully qualified name (dynamic)

# 3️⃣ Accessing Fields
```java
Field field = User.class.getDeclaredField("name");
field.setAccessible(true);

User user = new User();
field.set(user, "Naman");

System.out.println(field.get(user));
```
✔ Access private fields
⚠ `setAccessible(true)` breaks encapsulation

# 4️⃣ Accessing Methods
```java
Method method = User.class.getDeclaredMethod("setName", String.class);
method.invoke(user, "Naman");
```

Dynamic invocation at runtime.

# 5️⃣ Accessing Constructors
```java
Constructor<User> constructor =
        User.class.getDeclaredConstructor(String.class);

User user = constructor.newInstance("Naman");
```

# 🔥 Why Reflection is Used?

✔ Frameworks (Spring, Hibernate)
✔ [[Dependency Injection]]
✔ ORM mapping
✔ Serialization
✔ Testing frameworks
✔ [[Annotations]] processing

Used heavily in **Spring Framework** and **Hibernate**

# 6️⃣ Reflection + Annotations
```java
if (field.isAnnotationPresent(Column.class)) {
    Column col = field.getAnnotation(Column.class);
}
```
Used by ORM frameworks to map fields to DB columns.

# 7️⃣ Performance Consideration

Reflection is:
- Slower than direct method call
- Bypasses compile-time optimizations
- Harder for JIT to inline

Direct call:

`user.getName();`

Reflection:

`method.invoke(user);`

Reflection → ~2–10x slower (varies)

---

# 8️⃣ Security & Encapsulation Risks

`field.setAccessible(true);`

⚠ Breaks encapsulation
⚠ Access private members
⚠ Can modify final fields (with tricks)

From **Java 9**, stronger module boundaries restrict illegal reflective access.

---

# 9️⃣ Alternatives to Reflection
- MethodHandles (faster)
- Annotation Processing (compile-time)
- Code generation (MapStruct, Lombok)
- [[Pattern Matching|Pattern matching]]

---

# 🔟 Real Senior Interview Questions

## Q1: Why Reflection is slow?
- Dynamic type resolution
- Security checks
- No compile-time optimization
- JIT cannot inline easily

## Q2: How Spring uses Reflection?
- Scan classes
- Instantiate beans
- Inject dependencies
- Invoke lifecycle methods

## Q3: Can Reflection modify private final field?
Yes (using setAccessible + tricks),
but discouraged and unsafe.

## Q4: What changed in Java 9 regarding reflection?
Strong encapsulation via modules →
Illegal reflective access warnings.

# 🧠 Senior 1-liners

- Reflection trades performance for flexibility.
- Used mainly by frameworks, not business code.
- Breaks encapsulation intentionally.
- Slower due to runtime resolution.
- Powerful but dangerous.
- Avoid in hot path.
- Prefer compile-time safety where possible.
