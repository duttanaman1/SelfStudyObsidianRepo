
> **Context:** Moving from legacy DB (on-prem Oracle, MySQL, old schema) to modern target ([[Database/PostgreSQL]], Aurora, MongoDB, [[cloud-native]]) **Core tension:** Downtime tolerance ↔ Schema change complexity

---
The second critical concept is how data stays consistent during migration — the Dual Write + CDC pipeline, which is the backbone of zero-downtime strategies:

# Decision Matrix
![[Pasted image 20260416201032.png]]

|Strategy|Downtime|Schema Change|Risk|Complexity|
|---|---|---|---|---|
|Big Bang|Yes (planned)|Any|High|Low|
|Parallel Run|Short cutover|Yes|Medium|Medium|
|Online / Blue-Green|None|Minimal|Low|Medium|
|Strangler Fig (Dual Write + CDC)|None|Yes|Medium|High|
# Strategy 1 — Big Bang
Stop the system → migrate all data → restart on new DB. Single cutover event.
## When to use
- Small datasets (< a few GB, migrates fast)
- Maintenance window acceptable (internal tools, batch systems)
- Low-traffic or non-critical systems

```
[App] → [Legacy DB] ──── STOP ────► [Migrate] ──► [New DB] ← [App]
```
## ✅ Pros
- Simple to reason about — no sync complexity
- Clean cutover, no dual state
- Easy to test the migration script end-to-end
## ❌ Cons
- Full downtime = revenue/SLA risk for customer-facing systems
- If migration fails mid-way, rollback is painful
- Data validation must happen before go-live (no safety net)

> **Rule:** Always do a dry run with production data volume to estimate migration time before committing to a window.
# Strategy 2 — Parallel Run
Both old and new DBs run simultaneously. Application writes to both. Outputs are compared. Cut reads over when confidence is high, then drain the old.
## When to use
- Schema is changing significantly (different structure, different engine)
- Need to validate correctness of migrated data under real load
- Short but acceptable cutover window (seconds to minutes)
## Architecture
```
[App]──write──►[Legacy DB]  (reads still go here)
    └──write──►[New DB]     (shadow — validate output)

── compare results ──► confidence threshold met ──► flip reads ──► decommission legacy
```
## ✅ Pros
- Correctness validation under real traffic before cutover
- Easy rollback — just stop writing to new DB
- Schema transformation logic is tested incrementally
## ❌ Cons
- Double write = 2× write latency risk (must be async if latency-sensitive)
- Reconciliation logic is complex (conflict resolution, ordering)
- Storage cost doubles during transition period
# Strategy 3 — Online Migration (Blue-Green DB)
Spin up a replica of the DB (green). Keep it in sync via replication. Shift traffic gradually. Decommission blue.
## When to use
- Same DB engine upgrade (MySQL 5.7 → 8.0, Postgres minor version)
- Cloud provider migration (on-prem → RDS, same engine)
- Near-zero schema change
## Architecture
```
[App] ──reads/writes──► [Blue DB — primary]
                              │ (replication stream)
                              ▼
                        [Green DB — replica]
                        
── promote green ──► [App] ──► [Green DB]  ── decommission blue ──
```
## ✅ Pros
- Zero downtime (promote replica = seconds)
- Replication handles data sync automatically
- Instant rollback — promote blue again
## ❌ Cons
- Replication lag = brief stale reads if reads shifted before lag drains
- Schema must be compatible (cannot add NOT NULL column to large table without care)
- Doesn't solve data model / engine change problems

> **Java tip:** Use `@Transactional(readOnly = true)` routing to replica for reads. Flip read datasource to green first, then write datasource. This minimizes the cutover blast radius.

# Strategy 4 — Strangler Fig with Dual Write + CDC
The gold standard for zero-downtime cross-engine or cross-schema migrations. Three phases:

**Phase 1 — Backfill:** Copy historical data from old → new DB (bulk load).
**Phase 2 — Dual Write + CDC:** App writes to both DBs. CDC (Change Data Capture) reads the WAL/binlog of the old DB and syncs deltas to the new DB. Verify parity.
**Phase 3 — Flip reads:** Gradually route reads to new DB (by entity type, by user %, by feature flag).
**Phase 4 — Decommission:** Stop dual write. Old DB becomes read-only, then retired.

## Architecture
```
[App] ──write──► [Legacy DB] ──binlog/WAL──► [CDC Engine] ──sync──► [New DB]
    └──write──────────────────────────────────────────────────────► [New DB]

Reads: Legacy DB ──(phase 3: flip)──► New DB
```
![[Pasted image 20260416201201.png]]
## CDC Tools

|Tool|Best For|
|---|---|
|Debezium|MySQL, Postgres, Oracle → Kafka|
|AWS DMS|Any → Any (cloud managed)|
|GoldenGate|Oracle → Oracle/others (enterprise)|
|Striim|Real-time, heterogeneous migrations|

## ✅ Pros
- Zero downtime, zero data loss
- Gradual cutover = low blast radius per flip
- Can migrate entity by entity (e.g. Users table first, then Orders)
- Full rollback at any phase — just re-route reads back

## ❌ Cons
- High operational complexity (CDC setup, lag monitoring, parity checks)
- Dual write bugs: ordering issues, partial failure handling
- Schema transformation must be handled in CDC pipeline (column renames, type coercions)
- Requires lag monitoring to ensure new DB is caught up before flipping reads

# Schema Migration Patterns (within a running system)
> Separate concept from data migration — this is about evolving schema without breaking running app.

## Expand → Contract (backward-compatible deploys)

```
Step 1 — EXPAND:   Add new column (nullable). Old app ignores it, new app writes it.
Step 2 — MIGRATE:  Backfill new column for existing rows.
Step 3 — CONTRACT: Make column NOT NULL. Remove old column after all app instances updated.
```

**Why:** Allows zero-downtime schema changes when multiple app versions run simultaneously (rolling deploy).

## Tools for Schema Versioning

|Tool|Language|Notes|
|---|---|---|
|Flyway|Java-first|SQL scripts, version numbered, append-only|
|Liquibase|Java, XML/YAML/SQL|More powerful, diff-based|
|Alembic|Python/SQLAlchemy|For Python stacks|
|Atlas|Any|Schema-as-code, drift detection|

> **Java/Spring Boot:** Use Flyway with `spring.flyway.enabled=true`. Migrations run on startup — lock table prevents concurrent execution. Never edit an applied migration script.

## Flyway naming convention

```
V1__Create_users_table.sql
V2__Add_email_index.sql
V3__Add_preferences_column.sql   ← nullable first (Expand)
V4__Backfill_preferences.sql     ← batch update
V5__Make_preferences_not_null.sql ← Contract
```

# Data Consistency Guarantees During Migration

|Concern|Mitigation|
|---|---|
|Lost writes|Dual write + CDC with at-least-once delivery|
|Duplicate writes|Idempotent upserts in target DB|
|Ordering violations|Use CDC sequence numbers / LSN from WAL|
|Stale reads after flip|Drain CDC lag to < threshold before flipping|
|Rollback safety|Keep old DB writes until verification complete|
# Verification Checklist Before Cutover
- [ ]  Row count matches between old and new DB
- [ ]  Checksum / hash matches on critical tables
- [ ]  Shadow write discrepancy rate < 0.01%
- [ ]  CDC replication lag < 1s under peak load
- [ ]  All indexes, constraints, triggers recreated on new DB
- [ ]  Query performance benchmarked on new DB (don't assume same plan)
- [ ]  Rollback plan documented and rehearsed
# Common Pitfalls
- **Not accounting for LOBs/BLOBs** → huge binary columns kill migration speed
- **Ignoring sequence/auto-increment gaps** → ID collisions after cutover
- **Forgetting triggers and stored procedures** → business logic silently lost
- **Not testing rollback** → when cutover fails, recovery is chaotic
- **Schema drift** → dev/staging schemas diverged from prod; migration script fails in prod
- **Long-running transactions blocking CDC** → WAL retention grows unboundedly
# Java-Specific Notes

- **HikariCP + multiple datasources:** Use `@Primary` datasource for writes, `@Qualifier("readReplica")` for reads during [[Blue-Green|blue-green]] phase
- **JPA/Hibernate schema validation:** Set `spring.jpa.hibernate.ddl-auto=validate` in prod — never `update` or `create-drop`
- **Connection pool during cutover:** Pre-warm pool to new DB before flipping — avoids cold-start latency spike
- **Flyway + multi-module:** Use a dedicated `db-migrations` module, not tied to app startup in production migration runs

# Related Topics

- [[Application Migration Strategies]]
- [[Strangler Fig Pattern]]
- [[Event-Driven Applications]]
- [[CAP Theorem]]
- [[Database Replication]]
- [[Flyway vs Liquibase]]
