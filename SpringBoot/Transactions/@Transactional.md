Defines a transaction boundary → Spring wraps method with proxy that manages begin/commit/rollback automatically

- Implemented via **AOP proxy (JDK dynamic proxy / CGLIB)**
- Flow:
```
Client → Proxy → begin transaction  
              → invoke method  
              → commit / rollback
```

- Uses **PlatformTransactionManager** (e.g., `DataSourceTransactionManager`, `JpaTransactionManager`)
- Binds transaction to current thread via **ThreadLocal**
# **Rollback Rules**

- **Default** → rollback on `RuntimeException`, `Error`
- **Checked exception** → NO rollback (unless configured)
```java
@Transactional(rollbackFor = Exception.class)
```

# **Propagation (Most Important)**
**Controls behavior when a transaction already exists**

| Type          | Behavior                    |                                                                              |
| ------------- | --------------------------- | ---------------------------------------------------------------------------- |
| REQUIRED      | join existing or create new |                                                                              |
| REQUIRES_NEW  | suspend current → start new |                                                                              |
| SUPPORTS      | run with or without tx      | “I don’t _need_ a transaction, but I’ll join one if you already have it.”    |
| NOT_SUPPORTED | suspend tx                  |                                                                              |
| MANDATORY     | must have existing          | “Someone upstream must handle the transaction. I won’t take responsibility.” |
| NEVER         | must NOT have tx            | “I must NOT run inside a transaction"                                        |
| Nested        |                             | “If something fails, roll back _just my part_, not everything.”              |
## **Isolation Levels**
**Controls visibility of data between transactions**

|Level|Prevents|
|---|---|
|READ_UNCOMMITTED|nothing|
|READ_COMMITTED|dirty reads|
|REPEATABLE_READ|non-repeatable reads|
|SERIALIZABLE|phantom reads|
```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
```

# **Read Only Optimization**
```java
@Transactional(readOnly = true)
```
- Hint to ORM → skip dirty checking
- DB may optimize execution
# **Timeout**
```java
@Transactional(timeout = 5)
```

- Rollback if exceeds time (seconds)
# **Common Pitfalls**

## **1. Self-invocation problem**
this.innerMethod(); // bypass proxy → no transaction

**Fix**

- Call via another bean
## **2. Private methods**
- Proxy cannot intercept → annotation ignored

## **3. Wrong exception type**
- Checked exception → no rollback by default

## **4. Long transactions**
- Holds DB locks → reduces throughput

## **5. Lazy loading outside transaction**
- Leads to runtime failure
# **Transaction Flow (JPA + Hibernate)**

@Transactional start
   → Persistence Context created
   → operations tracked (dirty checking)
   → flush on commit
   → commit DB transaction

---

# **Advanced Insight**

- **Write-behind** → SQL executed at flush, not immediately
- **Transaction = boundary for persistence context**
- **Locking happens at DB level**, not Spring
