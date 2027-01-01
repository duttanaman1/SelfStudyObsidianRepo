# 1. What is @Transactional and how does it work internally?

@Transactional manages transaction boundaries declaratively using AOP proxies.

Flow:

1. Method call intercepted by proxy
2. Transaction started (if required)
3. Business logic executed
4. Commit or rollback based on outcome

@Transactional
public void process() {
    repo.save(entity);
}

Senior insight:
Only external method calls go through proxy—self-invocation bypasses transaction handling.

# 2. What are different propagation types in @Transactional?

Propagation defines how transactions behave when a method is called inside another transaction.

Common types:

- REQUIRED
- REQUIRES_NEW
- NESTED
- SUPPORTS

Senior insight:
Propagation defines _transaction boundary reuse vs creation_.

# 3. What does REQUIRED propagation do?

Default behavior.

- Joins existing transaction if present
- Creates new if none exists

@Transactional(propagation = Propagation.REQUIRED)

Senior insight:
Most commonly used; ensures all operations are part of same transaction.

# 4. What is REQUIRES_NEW propagation?

Always creates a new transaction.

- Suspends existing transaction
- Runs independently

@Transactional(propagation = Propagation.REQUIRES_NEW)

Senior insight:
Useful for audit/logging that must commit even if outer transaction fails.

# 5. What is NESTED propagation?

Creates a sub-transaction inside existing one using savepoints.

- Can rollback partially without affecting outer transaction

@Transactional(propagation = Propagation.NESTED)

Senior insight:
Depends on DB support (savepoints); not always available.

# 6. What is SUPPORTS propagation?

- Joins existing transaction if present
- Executes non-transactionally if none

@Transactional(propagation = Propagation.SUPPORTS)

Senior insight:
Useful for read-only operations that don’t require strict transaction.

# 7. What are other propagation types worth knowing?

- MANDATORY → must run inside transaction
- NEVER → must not run inside transaction
- NOT_SUPPORTED → suspends transaction

Senior insight:
Rarely used but useful for enforcing strict boundaries.

# 8. What are transaction isolation levels?

Isolation defines how visible changes are across concurrent transactions.

Levels:

- Read Uncommitted
- Read Committed
- Repeatable Read
- Serializable

Senior insight:
Higher isolation → better consistency but lower performance.

# 9. What is Read Uncommitted isolation?

- Allows dirty reads
- One transaction can see uncommitted changes of another

Senior insight:
Almost never used in real systems due to inconsistency risks.

# 10. What is Read Committed isolation?

- Prevents dirty reads
- Allows non-repeatable reads

Senior insight:
Default in many databases (e.g., Postgres, Oracle).

# 11. What is Repeatable Read isolation?

- Prevents dirty reads and non-repeatable reads
- Same row read multiple times returns same data

Senior insight:
Default in MySQL; may still allow phantom reads depending on implementation.

# 12. What is Serializable isolation?

- Highest isolation level
- Transactions behave as if executed sequentially

Senior insight:
Very safe but expensive—causes locking and reduced concurrency.

# 13. What are common concurrency anomalies?

- Dirty read → reading uncommitted data
- Non-repeatable read → data changes between reads
- Phantom read → new rows appear

Senior insight:
Understanding anomalies helps choose correct isolation level.

# 14. What is optimistic locking?

Assumes conflicts are rare.

- Uses version field
- Fails on concurrent update

@Version
private int version;

Senior insight:
Better for high-read, low-write systems.

# 15. What is pessimistic locking?

Locks data explicitly during transaction.

entityManager.lock(entity, LockModeType.PESSIMISTIC_WRITE);

Prevents others from modifying until lock released.

Senior insight:
Safe but reduces concurrency and can cause deadlocks.

# 16. When should you use optimistic vs pessimistic locking?

Optimistic:

- Low contention
- High scalability

Pessimistic:

- High contention
- Critical consistency required

Senior insight:
Start with optimistic; move to pessimistic only when conflicts are frequent.

# 17. What are transaction rollback rules in Spring?

By default:

- Rolls back on unchecked exceptions (RuntimeException, Error)
- Does NOT rollback on checked exceptions

@Transactional(rollbackFor = Exception.class)

Senior insight:
Explicitly define rollback rules for business exceptions.

# 18. Why doesn’t Spring rollback on checked exceptions by default?

Checked exceptions are considered business exceptions.

- Framework assumes they are handled gracefully

Senior insight:
This default can cause subtle bugs if not understood.

# 19. How do you force rollback on checked exceptions?

@Transactional(rollbackFor = Exception.class)

Or:

@Transactional(rollbackFor = CustomException.class)

Senior insight:
Always align rollback rules with business requirements.

# 20. What are common transaction management pitfalls?

- Self-invocation (transaction not applied)
- Long-running transactions
- Wrong propagation usage
- Ignoring isolation issues

Senior insight:
Transaction bugs are subtle and often appear under load, not in development.

# 21. What are best practices for transaction design?

- Keep transactions short
- Avoid remote calls inside transactions
- Use proper isolation level
- Prefer optimistic locking
- Define clear propagation boundaries

Senior insight:
Transactions are about correctness first, performance second—optimize only after correctness is guaranteed.
