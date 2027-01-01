# 1. What index types does PostgreSQL support and when should you use each?

PostgreSQL offers multiple index types optimized for different access patterns.

B-Tree:

- Default index
- Supports equality and range queries

CREATE INDEX idx_user_name ON users(name);

Hash:

- Optimized for equality only (`=`)
- Rarely used since B-Tree is usually sufficient

GIN (Generalized Inverted Index):

- For composite values (arrays, JSONB, full-text search)

CREATE INDEX idx_tags ON posts USING GIN(tags);

BRIN (Block Range Index):

- Works on large tables with naturally ordered data
- Very space-efficient

CREATE INDEX idx_time ON logs USING BRIN(created_at);

Senior insight:
Choose index based on query pattern, not data type—wrong index = wasted memory + slow queries.

# 2. How does a B-Tree index work internally?

Balanced tree structure:

- Root → internal nodes → leaf nodes
- Data sorted

Operations:

- Search → O(log n)
- Range scan efficient

Senior insight:
B-Tree excels at ordered data and range queries—default for most cases.

# 3. When should you use GIN indexes?

Use for:

- JSONB queries
- Full-text search
- Arrays

SELECT * FROM docs WHERE data @> '{"key":"value"}';

Senior insight:
GIN trades slower writes for very fast reads on complex structures.

# 4. When is BRIN a good choice?

Best for:

- Huge tables (millions+ rows)
- Sequential/append-only data (timestamps, logs)

Senior insight:
BRIN stores metadata, not row pointers → extremely lightweight.

# 5. What is EXPLAIN ANALYZE and why is it important?

Shows:

- Query execution plan
- Actual runtime statistics

EXPLAIN ANALYZE SELECT * FROM users WHERE id = 1;

Outputs:

- Cost estimates
- Actual rows processed
- Time taken

Senior insight:
Always use ANALYZE version—EXPLAIN alone only shows estimates.

# 6. How do you read a query plan?

Key elements:

- Seq Scan → full table scan
- Index Scan → index usage
- Nested Loop / Hash Join → join strategy
- Rows vs actual rows → estimation accuracy

Senior insight:
Mismatch between estimated and actual rows indicates poor statistics.

# 7. What is a Seq Scan and when is it okay?

Sequential scan reads entire table.

Acceptable when:

- Small table
- Large % of rows needed

Senior insight:
Seq scan is not always bad—don’t blindly optimize it away.

# 8. What is an Index Scan vs Index Only Scan?

Index Scan:

- Uses index + fetches table rows

Index Only Scan:

- Uses only index (no table access)

Senior insight:
Index-only scan is fastest but requires covering index.

# 9. What is MVCC in PostgreSQL?

Multi-Version Concurrency Control allows:

- Concurrent reads and writes
- No blocking between readers and writers

Each row has:

- xmin (created)
- xmax (deleted)

Senior insight:
Readers see snapshot of data, not locks—enables high concurrency.

# 10. How does MVCC handle concurrent updates?

On update:

- New version of row created
- Old version remains for existing transactions

Result:

- No blocking reads
- Writers don’t block readers

Senior insight:
Leads to “bloat” if old versions not cleaned.

# 11. What is VACUUM and why is it needed?

Cleans up dead tuples created by MVCC.

VACUUM ANALYZE;

Types:

- VACUUM → cleanup
- VACUUM FULL → compacts table (expensive)

Senior insight:
Without vacuum → table bloat → degraded performance.

# 12. What are transaction isolation levels in PostgreSQL?

Supports:

- Read Committed (default)
- Repeatable Read
- Serializable

Senior insight:
Postgres does not support true Read Uncommitted (maps to Read Committed).

# 13. How does PostgreSQL prevent dirty reads?

Using MVCC:

- Uncommitted changes are invisible to other transactions

Senior insight:
MVCC eliminates need for read locks.

# 14. What is table partitioning and why use it?

Splits large table into smaller partitions.

Benefits:

- Faster queries
- Easier maintenance
- Better index performance

Senior insight:
Partitioning improves scalability, not just performance.

# 15. What are types of partitioning in PostgreSQL?

Range:

- Based on value ranges (e.g., date)

List:

- Based on discrete values

Hash:

- Even distribution

PARTITION BY RANGE (created_at);

Senior insight:
Choose based on query filtering pattern.

# 16. How does partition pruning work?

Only relevant partitions are scanned based on query condition.

Senior insight:
Proper partition key → massive query performance gain.

# 17. What are pitfalls of partitioning?

- Complex queries
- Over-partitioning
- Maintenance overhead

Senior insight:
Too many partitions can hurt planner performance.

# 18. What is connection pooling and why is it required?

Maintains pool of DB connections.

Benefits:

- Reduces connection overhead
- Improves performance

Senior insight:
DB connections are expensive; reuse is critical.

# 19. What is PgBouncer and how does it work?

Lightweight connection pooler.

Modes:

- Session pooling
- Transaction pooling
- Statement pooling

Senior insight:
Transaction pooling gives highest scalability but limits session features.

# 20. What is HikariCP and why is it popular?

Java connection pool used in Spring Boot.

Features:

- Fast
- Lightweight
- Minimal configuration

spring.datasource.hikari.maximum-pool-size=20

Senior insight:
Default choice for JVM apps due to performance.

# 21. How do you tune connection pool size?

Depends on:

- CPU cores
- DB capacity
- Query latency

Rule of thumb:

- Small pool (10–50)

Senior insight:
Too many connections → DB contention, worse performance.

# 22. What are common database performance mistakes?

- Missing indexes
- Over-indexing
- Large transactions
- No connection pooling

Senior insight:
Most DB issues come from bad queries, not hardware limitations.

# 23. What are best practices for PostgreSQL performance?

- Use proper indexes
- Analyze query plans
- Vacuum regularly
- Use connection pooling
- Partition large tables

Senior insight:
Performance tuning is iterative—measure, optimize, repeat.
