# 1. What is JPA, and how is it different from Hibernate?

JPA is a specification for object-relational mapping in Java. It defines the rules and APIs, but it does not provide the implementation itself.

Hibernate is the most common JPA implementation. So in interviews, the clean way to think about it is: JPA is the contract, Hibernate is the engine.
```java
@Entity  
class User {  
    @Id  
    private Long id;  
    private String name;  
}
```

JPA gives you [[Annotations|annotations]] like `@Entity`, `@Id`, `@OneToMany`, while Hibernate actually talks to the database, generates SQL, manages the persistence context, and performs dirty checking.

# 2. What is the difference between `FetchType.LAZY` and `FetchType.EAGER`?

`LAZY` means the related data is loaded only when you access it. `EAGER` means it is loaded immediately with the parent entity.

Think of it like this: `LAZY` saves unnecessary work, while `EAGER` forces immediate loading even if you do not need the relation right away.
```java
@Entity  
class Order {  
    @ManyToOne(fetch = FetchType.LAZY)  
    private Customer customer;  
}
```

Default behavior matters a lot:

- `@ManyToOne` and `@OneToOne` default to `EAGER`
- `@OneToMany` and `@ManyToMany` default to `LAZY`

In interviews, say this clearly: most performance problems in Hibernate start when `EAGER` is used casually.

# 3. Why are `@ManyToOne` and `@OneToOne` EAGER by default, but collections are LAZY by default?
The default was chosen by JPA designers, but from a performance perspective, it is not always the best default.

A single-valued relation is often expected to be needed together with the parent, so JPA made it `EAGER`. Collection relations can explode in size, so they default to `LAZY` to avoid loading too much data accidentally.

In real projects, many teams override `@ManyToOne` to `LAZY` explicitly because eager loading too many parent-child graphs often causes performance issues.

# 4. What is the N+1 query problem?

N+1 happens when Hibernate runs one query to fetch the parent data, and then one additional query for each row when accessing lazy relations.

For example, if you fetch 10 orders and each order loads its customer lazily, you may get 1 query for orders plus 10 more for customers.
```java
List<Order> orders = orderRepository.findAll();
for (Order order : orders) {
    System.out.println(order.getCustomer().getName());
}
```

If `customer` is lazy, this loop can trigger extra queries. The fix is to fetch what you need in one go, not one row at a time.

# 5. How do you fix the N+1 problem with `JOIN FETCH`?

`JOIN FETCH` tells Hibernate to load the parent and the needed association in the same query.
```java
@Query("select o from Order o join fetch o.customer")
List<Order> findAllWithCustomer();
```
Use this when you know the relation will be needed immediately. It is one of the most practical fixes for N+1.

The trade-off is that join fetching too many collections can duplicate rows and make pagination tricky.

# 6. What is `@EntityGraph`, and when should you use it?

`@EntityGraph` lets you define fetch plans without hardcoding join fetch logic into the query.

It is useful when the same repository method is reused in different places, and you want to decide dynamically which associations to load.
```java
@EntityGraph(attributePaths = {"customer", "items"})
List<Order> findByStatus(String status);
```

Use `@EntityGraph` when you want cleaner repository code and a more reusable fetch strategy.

# 7. What is `hibernate.default_batch_fetch_size`?

This setting helps Hibernate reduce N+1 by batching lazy loads into groups instead of firing one query per entity.

Instead of loading 20 customers with 20 separate queries, Hibernate can group them into fewer `IN (...)` queries.

It is a good fallback when you cannot use fetch joins everywhere. It is not a magical fix, but it often improves performance with minimal code change.

# 8. What is the first-level cache in Hibernate?

The first-level cache is the persistence context inside a Hibernate session. It is always enabled.

If you load the same entity twice in the same transaction/session, Hibernate returns the same in-memory object instead of hitting the database again.
```java
User a = entityManager.find(User.class, 1L);
User b = entityManager.find(User.class, 1L);
// same managed instance in the same persistence context
```

This is why Hibernate is not just a mapper; it also manages object identity inside a transaction.

# 9. What is the second-level cache?
The second-level cache is shared across sessions and is optional. It stores entities outside the current persistence context.
It helps when the same reference data is read often, like country codes, product metadata, or configuration data.
Unlike first-level cache, second-level cache is not automatic in the same way. It requires configuration and careful cache region design.
# 10. What is dirty checking in Hibernate?
Dirty checking means Hibernate tracks changes to managed entities and automatically generates `UPDATE` statements on flush or commit.
```java
User user = entityManager.find(User.class, 1L);
user.setName("New Name");
// no explicit update call needed
```

Hibernate compares the current state with the original loaded state inside the persistence context. If it sees a change, it updates the database.

This is one of the core reasons JPA feels convenient.

# 11. What is the persistence context?
The persistence context is the set of managed entities tracked by the EntityManager.

Any entity inside it is monitored for changes, participates in dirty checking, and has a stable identity in the same session.

Think of it as Hibernate’s working memory for entities during a transaction.

# 12. What is the difference between `persist()` and `merge()`?

`persist()` makes a new transient entity managed. `merge()` copies state from a detached entity into a managed instance.
```java
User u = new User();
u.setName("A");
entityManager.persist(u);
```

Use `persist()` when creating a new row. Use `merge()` when you have a detached object and want to reattach its state.

A common interview point: `merge()` returns the managed instance, not necessarily the same object you passed in.

# 13. What is the difference between transient, managed, detached, and removed entities?

**Transient**: the object exists only in Java memory and is not known to Hibernate.

**Managed**: attached to the persistence context and tracked.

**Detached**: previously managed, but no longer attached.

**Removed**: scheduled for deletion.

These states matter because operations like dirty checking, cascading, and flushing work only on managed entities.

# 14. What is `@Transactional`, and why is it important with Hibernate?

`@Transactional` defines transaction boundaries so Hibernate can keep a persistence context alive and apply commit/rollback correctly.

Without a transaction, lazy loading often fails, and dirty checking may not behave the way you expect.
``` java
@Transactional
public void updateUser(Long id) {
    User user = repo.findById(id).orElseThrow();
    user.setName("Updated");
}
```

The key idea is: Hibernate works best when it can manage entity state consistently inside one transaction.

# 15. What happens when a transaction commits in JPA/Hibernate?

When the transaction commits, Hibernate flushes changes to the database before final commit.

Flush means SQL statements are sent to the database, but the transaction is not fully completed until commit succeeds.

That is why you can see SQL generated before commit happens. Flush is not the same as commit.

# 16. What is the flush mode in Hibernate?

Flush mode controls when Hibernate synchronizes in-memory changes to the database.

The default mode usually flushes before query execution and at commit time, so query results stay consistent with managed changes.

Use this concept to understand why some queries may trigger unexpected SQL even before commit.

# 17. What is `CascadeType`, and why is it useful?

Cascade tells Hibernate to propagate operations from parent to child entities.
```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
private List<OrderItem> items;
```

If you save the parent, children can be saved automatically. If you delete the parent, children can also be deleted depending on the cascade type.

Use cascade for lifecycle coupling, not just convenience.

# 18. What is `orphanRemoval = true`?

`orphanRemoval` means if a child entity is removed from the parent collection, Hibernate deletes that child row.
```java
@OneToMany(mappedBy = "order", orphanRemoval = true)
private List<OrderItem> items;
```

This is different from cascade remove. Cascade remove reacts when the parent is deleted; orphan removal reacts when the child is no longer referenced by the parent.

# 19. What is the difference between `CascadeType.REMOVE` and `orphanRemoval`?

`CascadeType.REMOVE` deletes children when the parent itself is deleted.

`orphanRemoval` deletes children when they are removed from the relationship, even if the parent still exists.

That distinction is a common interview trap. Use orphan removal for parent-owned children that should not live independently.

# 20. What is optimistic locking with `@Version`?

Optimistic locking prevents lost updates by checking whether the row changed since it was read.
```java
@Entity
class Product {
    @Id
    private Long id;

    @Version  
    private Long version;  
}
```

If two transactions update the same row, the second commit can fail with an optimistic locking exception.

This is best when conflicts are rare and you want higher concurrency.

# 21. What is pessimistic locking?

Pessimistic locking locks rows during read or update so other transactions cannot modify them simultaneously.

It is useful when conflicts are frequent and correctness is more important than concurrency.

Example idea:

- optimistic locking = detect conflict later
- pessimistic locking = prevent conflict now

Pessimistic locking often reduces throughput, so it should be used only when needed.

# 22. What is the difference between JPQL, Criteria API, and native SQL?

JPQL works with entities and their fields, not database table names. It is readable and portable.

Criteria API is type-safe and dynamic, but verbose. Native SQL gives full power of the database, but ties you to vendor-specific syntax.
```java
@Query("select u from User u where u.status = :status")
List<User> findUsers(@Param("status") String status);
```

Use JPQL for most application queries, Criteria for dynamic search, and native SQL for special cases.

# 23. What is the difference between JPQL and SQL?

JPQL queries entities, while SQL queries tables.

JPQL uses Java class and field names; SQL uses table and column names.

This makes JPQL easier to refactor when your domain model changes, as long as the entity mapping stays consistent.

# 24. Why should `equals()` and `hashCode()` be handled carefully in entities?

Because Hibernate may use proxies, and because entity identity is often based on database IDs that may not exist before persist.

If `equals()` is based only on mutable fields or generated IDs too early, collections like `Set` can behave incorrectly.

A safe approach is to use a stable business key when available, or follow a carefully designed ID-based strategy.

# 25. What is the lazy initialization exception?

It happens when you access a lazy relation after the session/persistence context is already closed.
```java
User user = repo.findById(1L).orElseThrow();
System.out.println(user.getOrders().size()); // may fail outside transaction
```

The fix is not “make everything eager.” The better fix is to load what you need inside the transaction using fetch join, entity graph, or DTO projection.

# 26. What is the Open Session in View problem?

Open Session in View keeps the Hibernate session open until the web response is rendered, so lazy loading can still happen in the controller or view layer.

It is convenient, but it can hide poor query design and cause unexpected extra database access during response generation.

In many systems, it is better to fetch data explicitly in the service layer and return DTOs.

# 27. What is batch writing in Hibernate?

Batch writing groups multiple insert or update statements and sends them more efficiently to the database.

This reduces round trips and improves throughput during bulk operations.

spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true

It is especially useful for imports, sync jobs, and large writes.

# 28. Why can pagination with `JOIN FETCH` be tricky?

Because fetch joins on collections can produce duplicate parent rows, and pagination is applied at SQL level, which can break the expected page size.

For example, one order with many items may appear multiple times in the result set.

The common solution is to page the parent query first, then fetch children in a second step, or use DTO projections depending on the use case.

# 29. How do you think about choosing between LAZY loading and DTO projection?

Use LAZY when you want a rich domain model and only sometimes need the relation. Use DTO projection when the screen or API response needs a fixed shape of data.

DTOs are often better for read-heavy queries because they avoid loading unnecessary entities and reduce accidental N+1 problems.
```java
@Query("""
    select new com.example.OrderDto(o.id, c.name)
    from Order o join o.customer c
""")
List<OrderDto> fetchOrderDtos();
```

The rule of thumb: use entities for behavior and updates, DTOs for read optimization.

# 30. What are the most important Hibernate performance rules to remember?

First, avoid blind `EAGER` fetching. Second, watch for N+1. Third, batch where possible. Fourth, keep transactions short. Fifth, use DTOs for read paths that do not need entity tracking.
