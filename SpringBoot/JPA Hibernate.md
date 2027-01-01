Java Persistence API (spec) + Hibernate (impl) — ORM layer mapping Java objects ↔ relational tables

# JPA vs Hibernate

|Aspect|JPA|Hibernate|
|---|---|---|
|Type|Specification (JSR-338)|Implementation|
|Package|jakarta.persistence|org.hibernate|
|EM/Session|EntityManager|Session|
|Extras|Standard API only|@Filter, @NaturalId, envers, etc.|

# EntityManagerFactory vs SessionFactory
- EMF wraps SessionFactory — Hibernate's SessionFactory IS the persistence unit
- EMF is heavyweight, one per persistence unit, thread-safe
- EntityManager / Session is lightweight, per-request, NOT thread-safe
- In Spring: injected via `@PersistenceContext` — container-managed, auto-closed
## **ORM (Object Relational Mapping)**
Maps **Java objects ↔ relational tables** → removes manual SQL + result mapping
- Class → Table
- Field → Column
- Object graph → relational joins
## **JPA Architecture (Internals)**
- **EntityManager** → main API to interact with persistence context
- **Persistence Context** → first-level cache + change tracking
- **EntityManagerFactory** → heavyweight, creates EntityManagers
- **Transaction** → boundary for DB consistency
## Entity
```java
@Entity
@Table(name = "users")
class User {
    @Id @GeneratedValue
    Long id;

    String name;
}
```
- POJO mapped to table
- Must have **@Id (primary key)**
- Default constructor required
# **Persistence Context (1st Level Cache)**
**Definition**: In-memory map of managed entities per transaction
- Key = (Entity class + ID)
- Ensures **identity guarantee** → same row → same object

```java
User u1 = em.find(User.class, 1);  
User u2 = em.find(User.class, 1);  
// u1 == u2 (same instance)
```

**Benefits**
- Reduces DB hits
- Enables change tracking (dirty checking)

## **Entity States**

|State|Meaning|
|---|---|
|Transient|new object, not in DB|
|Managed|attached to persistence context|
|Detached|exists in DB but not tracked|
|Removed|marked for deletion|
## **Dirty Checking**
**Definition**: Automatic detection of changes → generates SQL UPDATE
```java
User u = em.find(User.class, 1);  
u.setName("New"); // no explicit save  
// on commit → UPDATE fired
```
- Happens at **flush/commit time**
- No need for explicit update calls
## **Flush vs Commit**
- **flush()** → sync persistence context → DB (executes SQL)
- **commit()** → final transaction commit
```java
em.persist(user);  
em.flush();   // INSERT executed  
em.commit();  // transaction committed
```

## **Hibernate Internals**
- Uses **Session (EntityManager impl)**
- Maintains **Action Queue** → batch SQL operations
- Uses **JDBC batching** for performance
- Generates SQL via dialect
## **Fetch Types**

|Type|Behavior|
|---|---|
|EAGER|load immediately|
|LAZY|load on access (proxy)|

```java
@OneToMany(fetch = FetchType.LAZY)  
List<Order> orders;
```
## **Lazy Loading (Proxy Mechanism)**
- Hibernate creates proxy object
- Real data loaded on first access

**Problem**
- Outside transaction → `LazyInitializationException`

## **N+1 Problem**

**Definition**: One query for parent + N queries for children

// BAD
```java
users.forEach(u -> u.getOrders());
```

**Fix**

- `JOIN FETCH`
- Batch fetching
- Entity graphs

## **JPQL (Java Persistence Query Language)**
- Object-oriented query language (not SQL)

`SELECT u FROM User u WHERE u.name = :name`

## **Caching**

### **1st Level Cache**

- Per EntityManager
- Always enabled

### **2nd Level Cache**

- Shared across sessions
- Optional (e.g., Ehcache, Redis)

## **Transactions**
- Required for write operations
- Ensures atomicity + consistency

```java
@Transactional
public void save(User u) {
    em.persist(u);
}
```

## **Common Pitfalls**

- Open Session in View → hides lazy loading issues
- Large persistence context → memory bloat
- EAGER fetching → performance issues
- Missing indexes → slow queries
- Bidirectional mapping → infinite recursion (JSON)

## **Performance Tips**
- Use **batch inserts/updates**
- Prefer **LAZY loading**
- Avoid unnecessary entity loading → use projections
- Use **DTO queries** for read-heavy flows
## **Interview Edge Lines**

- “Persistence context ensures identity and enables dirty checking.”
- “Hibernate defers SQL execution using write-behind (action queue).”
- “Flush synchronizes state, commit finalizes transaction.”
- “N+1 is the most common ORM performance issue.”
## **Mental Model**

- EntityManager = **unit of work**
- Persistence Context = **in-memory DB snapshot**
- Hibernate = **SQL generator + state tracker**
