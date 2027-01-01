# Pagination

Return dataset in chunks to prevent large payloads and DB scans.

## Offset Pagination (simplest, but degrades at scale)

- Uses `limit + offset` to fetch a subset of rows.
- DB still scans skipped rows → large offsets become slow.
- Acceptable for **small datasets or admin dashboards**.

Example
``` http
GET /orders?limit=20&offset=40
```

SQL
``` SQL
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```

Problem with large offset
- `OFFSET 100000` forces DB to scan and discard 100k rows.
- Causes **latency spikes + CPU usage**.

## Cursor Pagination (stable for dynamic datasets)
- Uses a **cursor token representing last record position**.
- Avoids skipping rows → constant performance.
- Works well for **high-QPS APIs and infinite scroll UIs**.
```http
GET /orders?cursor=eyJpZCI6MTAwfQ&limit=20
```

Response
```JSON
{
  "data": [...],
  "nextCursor": "eyJpZCI6MTIw",
  "hasMore": true
}
```

Why cursor works better
- No row skipping.
- Stable even if rows inserted/deleted.
- Works efficiently with **index scan**.

## Keyset Pagination (most performant DB approach)
- Uses indexed column comparison instead of offset.
- DB jumps directly to next index location.
```SQL
SELECT *
FROM orders
WHERE id > 100
ORDER BY id
LIMIT 20;
```

Senior insight
- Keyset pagination requires **monotonic sortable column** (`id`, `created_at`).
- Cannot jump to arbitrary pages (page 10) → only sequential navigation.

Best practices

- Always define **default limit** (ex: 20).
- Enforce **max page size** (ex: 100).
- Sort using **indexed columns only**.
- Return pagination metadata (`nextCursor`, `hasMore`).

# Filtering
Allows clients to retrieve only relevant records.
Query parameter filtering (most common)
```http
GET /orders?status=SHIPPED&userId=123
```
Execution principle
- Filtering reduces dataset **before sorting and pagination**.
- Prevents pagination inconsistencies.
Operator style filtering
Common operator conventions

- `eq` → equals
- `lt` / `gt` → comparison
- `lte` / `gte` → inclusive comparison
- `in` → match list
- `like` → partial search

```http
GET /users?age_gte=18&age_lte=30
```

```SQL
SELECT *
FROM users
WHERE age BETWEEN 18 AND 30;
```

Advanced filtering (senior systems)
- Use **composite filters** across multiple fields.
- Support **range queries** for timestamps.
- Use **search indexes ([[Elasticsearch]])** for text queries.

Security considerations
- Always **whitelist allowed filter fields**.
- Prevent dynamic SQL injection via query building.
- Reject filters on **non-indexed columns in large tables**.

## Indexing strategy
```SQL
WHERE status='SHIPPED'
ORDER BY created_at DESC
```
Optimal index
```SQL
(status, created_at)
```

## Sorting
Defines deterministic ordering of API responses.

Single-field sorting
```http
GET /orders?sort=createdAt
```

Descending order convention
```http
GET /orders?sort=-createdAt
```

Multiple-field sorting
```http
GET /orders?sort=price,-rating
```

```SQL
SELECT *
FROM orders
ORDER BY created_at DESC;
```

Why sorting is critical with pagination
- Without deterministic order → pages may return duplicate/missing records.
- Sorting ensures **stable pagination results**.

Sorting performance considerations
- Sorting on non-indexed column → full table sort.
- Use **index-backed ordering** whenever possible.

Example index
```SQL
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

# Combining Filtering + Sorting + Pagination
Typical API request
```http
GET /orders?status=SHIPPED&sort=-createdAt&limit=20
```

Execution order (important interview concept)
1. Filtering
2. Sorting
3. Pagination

SQL execution
```SQL
SELECT *
FROM orders
WHERE status='SHIPPED'
ORDER BY created_at DESC
LIMIT 20;
```

Senior performance insights
- Offset pagination breaks at scale → prefer **cursor/keyset pagination**.
- Composite indexes required for `(filter + sort)` queries.
- Avoid **deep pagination** (`OFFSET > 10000`) in large tables.
- Cache frequently requested pages in **Redis/[[CDN]]**.
- Cursor tokens should be **opaque and signed** to prevent tampering.

Typical API response design
```JSON
{
  "data": [...],
  "pagination": {
    "limit": 20,
    "nextCursor": "abc123",
    "hasMore": true
  }
}
```

Senior interview traps

- Offset pagination used on **10M+ row tables**.- switch to **cursor/keyset pagination using indexed column (`id`, `created_at`)**
- Sorting on **non-indexed columns**. - create **index aligned with sort + filter columns**.
- Allowing **unbounded page sizes**.- enforce **server-side max limit (ex: `maxLimit=100`)**.
- Pagination without deterministic sort key. - enforce **stable unique sort key (`ORDER BY created_at, id`)** to avoid duplicates/missing rows.

## GitHub (Link-header based cursor)
- Uses **cursor encoded in URL + RFC5988 Link headers**.
- API returns `next`, `prev`, `first`, `last` page links.
```http
GET /repos?page=2&per_page=20
```
Senior point
- Client **does not construct pagination URLs**, server provides them.

## Stripe (Opaque cursor tokens)
- Uses **object IDs as cursor** (`starting_after`, `ending_before`).
- Cursor is **opaque to client but index-backed in DB**.
```http
GET /v1/charges?limit=10&starting_after=ch_1ABC
```
Response
```json
{
  "data": [...],
  "has_more": true
}
```
Senior point
- Cursor corresponds to **primary key ordering → efficient keyset pagination**.
