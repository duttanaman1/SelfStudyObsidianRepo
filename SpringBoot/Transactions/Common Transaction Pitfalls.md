`@Transactional` → Declarative transaction management using AOP proxies.

# 1️⃣ Self Invocation
```java
public void methodA() {
    methodB();  // transaction NOT applied
}
```
Internal call bypasses proxy.
Fix:
- Move to separate bean
- Inject self proxy
- Use AspectJ weaving

# 2️⃣ Private / Final Methods

- Private methods not proxied
- Final methods not overridden (CGLIB limitation)

Transaction not applied.

# 3️⃣ Checked Exception Not Rolling Back
Default [[Rollback|rollback]]:

- RuntimeException → rollback
- Checked Exception → commit

Fix:
`@Transactional(rollbackFor = Exception.class)`
# 4️⃣ Wrong Propagation Assumptions
Example:
```java
@Transactional
public void outer() {
    inner();
}
```
If `inner()` is `REQUIRES_NEW`, but called internally → no new transaction (proxy bypassed).

Understand propagation only works through proxy boundary.

# 5️⃣ Using on Non-Public Methods
Spring AOP only intercepts public methods (by default).
Protected/private → ignored.
# 6️⃣ Placing on Interface Only
If using CGLIB proxy and annotation only on interface → may not work.
Best practice:
Annotate concrete class.
# 7️⃣ ReadOnly Misunderstanding
`@Transactional(readOnly = true)`
- Hint to persistence provider
- Does NOT prevent writes at DB level
- May optimize flush behavior

# 8️⃣ Transaction Not Active in New Thread
`@Async @Transactional`
Different thread → transaction context not propagated.
Each thread has its own transaction.
# 9️⃣ LazyInitializationException
Accessing lazy entity outside transaction boundary.
Transaction already closed.
Fix:
- Fetch eagerly
- Use DTO mapping inside transaction
- OpenSessionInView (with caution)
# 🔟 Multiple DataSources Without Proper Manager
Wrong `PlatformTransactionManager` selected.
Use:
`@Transactional("orderTransactionManager")`
# 1️⃣1️⃣ No Proxy Created
Common reasons:
- Bean not managed by Spring
- `@EnableTransactionManagement` missing (non-Boot)
- Class not scanned
# 1️⃣2️⃣ Nested Transactions Misunderstood
`Propagation.NESTED`:
- Uses savepoints
- Works only with JDBC + supported driver
- Not same as REQUIRES_NEW

# Internal Mechanism (Quick View)

- `TransactionInterceptor`
- `PlatformTransactionManager`
- `TransactionSynchronizationManager`
- Proxy wraps method
- Begin → Commit/[[Rollback]] around method

# Senior Interview Focus

- Proxy boundary concept
- Propagation behavior
- Rollback rules
- Thread-bound transaction
- Difference between REQUIRED vs REQUIRES_NEW vs NESTED
- Self-invocation problem
