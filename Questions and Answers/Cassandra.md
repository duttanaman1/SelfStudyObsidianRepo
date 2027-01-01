---
tags:
  - linker-exclude
---

# 1. What is Cassandra’s data modeling approach and why is it query-first?
[[Cassandra|Cassandra]] is designed around access patterns, not normalization. You model tables based on how data will be queried.

Approach:
- Identify queries first
- Design tables to serve those queries directly
- Denormalize data aggressively
```sql
CREATE TABLE user_orders (
  user_id UUID,
  order_id UUID,
  created_at TIMESTAMP,
  PRIMARY KEY (user_id, created_at)
);
```

Senior insight:
In Cassandra, duplication is a feature, not a flaw—joins are avoided entirely.

# 2. What is the difference between partition key and clustering key?
Partition key:
- Determines data distribution across nodes
- All rows with same partition key go to same node

Clustering key:
- Defines sort order within a partition

`PRIMARY KEY (user_id, created_at)`
- user_id → partition key
- created_at → clustering key

Senior insight:
Partition key controls scalability; clustering key controls query efficiency.

# 3. How does Cassandra distribute data across the cluster?
Uses consistent hashing:
- Partition key hashed → token
- Token determines node

Senior insight:
Even distribution depends on good partition key design.

# 4. What is a good partition key design?
- Distribute data evenly
- Avoid hotspots
- Match query patterns

Bad example:
`PRIMARY KEY (country)`

Senior insight:
Low-cardinality partition keys create hot partitions.

# 5. What are wide rows and why are they problematic?
Wide rows:
- Very large number of clustering rows in one partition

Problems:
- Slow reads
- Memory pressure
- Compaction overhead

Senior insight:
Keep partitions bounded—time bucketing is common solution.

# 6. What are hot partitions?
When many requests target same partition.
Impact:
- Node overload
- Uneven cluster usage

Senior insight:
Hot partitions kill [[Cassandra|Cassandra]] scalability—design must avoid them.

# 7. What is LWT (Lightweight Transactions) in Cassandra?
Provides conditional updates using Paxos consensus.
```sql
INSERT INTO users (id, name)
VALUES (1, 'A')
IF NOT EXISTS;
```

Senior insight:
Ensures strong consistency for specific operations.

# 8. How does Paxos work in Cassandra LWT?
1. Prepare phase
2. Propose phase
3. Commit phase

Requires coordination across replicas.

Senior insight:
Multiple round trips → high latency.

# 9. What is the performance cost of LWT?
- 3–4x slower than normal writes
- Increased network overhead

Senior insight:
Use LWT sparingly—only when strict consistency is required.

# 10. What are Cassandra consistency levels?
Define how many replicas must respond.

Common levels:
- ONE
- QUORUM
- ALL
- LOCAL_QUORUM

Senior insight:
Consistency is tunable per query.

# 11. What does consistency level ONE mean?
- Only one replica must respond

Pros:
- Low latency

Cons:
- Possible stale data

Senior insight:
Fast but weakest consistency.

# 12. What is QUORUM consistency?
Requires majority of replicas.

Formula:
- (N/2 + 1)

Senior insight:
Balances consistency and availability—most commonly used.

# 13. What is LOCAL_QUORUM?
- Quorum within local data center

Senior insight:
Used in multi-DC setups to reduce cross-region latency.

# 14. What is ALL consistency?
- All replicas must respond

Pros:
- Strong consistency

Cons:
- High latency, low availability

Senior insight:
Rarely used in production.

# 15. How do you achieve strong consistency in Cassandra?
Condition:
- R + W > N

Example:

- QUORUM reads + QUORUM writes

Senior insight:
Consistency is achieved via coordination, not locking.

# 16. What is compaction in Cassandra?
Process of merging SSTables to:

- Remove deleted data (tombstones)
- Improve read performance

Senior insight:
Compaction is critical for long-term performance.

# 17. What are different compaction strategies?
STCS (Size-Tiered):
- Default
- Groups similar-sized SSTables

LCS (Leveled):
- Maintains levels
- Better read performance

TWCS (Time-Window):
- For time-series data

Senior insight:
Choose compaction strategy based on write/read pattern.

# 18. When should you use STCS vs LCS vs TWCS?
STCS:
- Write-heavy workloads

LCS:
- Read-heavy workloads

TWCS:
- Time-series data with TTL

Senior insight:
Wrong compaction strategy leads to poor performance over time.

# 19. What are tombstones and why are they dangerous?
Tombstones mark deleted data.

Issues:
- Accumulate over time
- Slow queries
- Can cause timeouts

Senior insight:
High tombstone count is a common production issue.

# 20. What are secondary indexes in Cassandra and why are they risky?
Indexes on non-primary columns.

Problems:
- Not distributed efficiently
- Poor performance on large datasets

Senior insight:
Avoid secondary indexes; model data instead.

# 21. What are common Cassandra anti-patterns?

- Using it like relational DB
- Poor partition key design
- Large partitions
- Overusing LWT
- Using secondary indexes

Senior insight:
Most Cassandra failures are due to wrong data modeling.

# 22. What are best practices for Cassandra design?

- Model per query
- Use proper partition keys
- Keep partitions small
- Choose right consistency level
- Monitor compaction and tombstones

Senior insight:
Cassandra is powerful but unforgiving—design correctness determines success.
