# Selectivity, Seek vs Scan, SARGable Queries (SQL Server)

Concept note (theory + interview prep). Follows [2_Covering-Index-And-Included-Columns.md](2_Covering-Index-And-Included-Columns.md).

---

## 1. Selectivity

**Problem:** index on `Orders(Status)`, but `WHERE Status = 'Paid'` is still slow and the optimizer ignores the index.
`Status` has 4 values, and 60% of 50M rows are `Paid`. Using the index = ~30M Key Lookups. A scan is cheaper.

**Selectivity** = how well a value narrows down rows.

```
selectivity = distinct values / total rows
```

| Column | Selectivity | Normal index useful? |
|---|---|---|
| `OrderId` (unique) | High (1.0) | Yes |
| `CustomerId` | Medium | Yes |
| `Status`, `IsDeleted`, `Gender` | Low | Usually no |

- Value matches **few rows** → index wins.
- Value matches **many rows** → scan wins.
- A low-selectivity index still costs write time and storage but rarely helps reads.

### Who decides what
- **You** (dev/DBA) create the index. SQL Server only *suggests* missing indexes.
- **The optimizer** decides per query whether to use it, based on **statistics** (row counts per value).
- Selectivity is the information the optimizer uses, not a decision-maker itself.

### Skewed data and filtered index
Selectivity is per **value**, not per column. With skewed data:

| Status | % of table |
|---|---|
| Paid | 60% |
| Shipped | 40% |
| Failed | 0.2% |

`Status = 'Paid'` → scan. `Status = 'Failed'` → index seek.

**Filtered index** = index only the rare rows:

```sql
CREATE NONCLUSTERED INDEX IX_Orders_Failed
ON Orders(CreatedAt) WHERE Status = 'Failed';
```

- Tiny, cheap to maintain, fast for "show failed orders".
- Trade-off: only helps queries whose `WHERE` matches the filter. Parameterized queries (`WHERE Status = @s`) may not use it.

**It only helps the rare value you query.** It does not fix common values:

| Query | What helps |
|---|---|
| `WHERE Status = 'Failed'` (rare, 0.2%) | Filtered index → seek |
| `WHERE Status = 'Paid'` (60% of rows) | Nothing. A scan is right, you need most of the table anyway |

What the example does:
- Holds only ~100K failed orders, not 50M.
- Key is `CreatedAt` → serves "failed orders from the last hour, newest first".
- Cheap on writes: only rows with `Status = 'Failed'` touch it.

Typical real uses:
- Failed or pending jobs: `WHERE Status = 'Pending'`
- Active rows only: `WHERE IsDeleted = 0` (if soft delete leaves most rows deleted)
- Unprocessed outbox rows: `WHERE ProcessedAt IS NULL` (very common in product companies)

### Who decides whether it is used?
1. **You create** the index (normal or filtered).
2. **SQL Server decides per query.** It estimates matching rows using statistics and picks the cheaper plan.

```
WHERE Status = 'Failed'
→ query matches the filter, estimate ~100K rows → uses the index (seek)

WHERE Status = 'Paid'
→ doesn't match the filter, IX_Orders_Failed can't be used → table scan
```

Extra rule for filtered indexes: SQL Server can use it only if the query's `WHERE` **matches the filter condition**. If it matches, the optimizer still compares costs.

## 2. Execution Plan: Seek vs Scan

An **execution plan** is the route SQL Server picks to run a query. Read it to see why a query is slow.
SSMS: **Ctrl+M** (Include Actual Execution Plan), then run the query.

| | Seek | Scan |
|---|---|---|
| Reads | Only matching rows (B-tree jump) | Every row / index entry |
| Cost | ~3-4 pages | Entire table |
| Usually means | Index used well | Missing index, or too many rows match |

Scan is fine for small tables, or when the query needs most rows.
Look for: **Index Seek**, **Index Scan**, **Key Lookup**.

### When is a scan fine?

| Situation | Example | Scan OK? |
|---|---|---|
| Small table | `Countries` has 200 rows (~1 page) | Yes, seek has no advantage |
| Query needs most rows | `WHERE Status = 'Paid'` (60% of 50M) | Yes, you need most rows anyway |
| Big table, few rows needed | `WHERE OrderId = 5` on 50M rows | **No**, reads 50M rows to return 1 |

### What to look for in the plan

The plan is a diagram of boxes. Each box is an **operator**. Find these first:

| Operator | Meaning |
|---|---|
| **Index Seek** | Index jumped straight to the rows. Good. |
| **Index Scan** | Read the whole index/table. Check whether it is justified. |
| **Key Lookup** | Went back to the table once per row for missing columns. Many executions → consider a covering index. |

```
Query is slow
  → open plan (Ctrl+M)
  → "Clustered Index Scan" on Orders        → big table, few rows needed? add/fix an index
  → "Key Lookup" with 50,000 executions     → add a covering index
  → "Index Seek"                            → fine
```

## 3. SARGable Queries

**SARGable** = engine can use an index seek on it.

```sql
WHERE YEAR(CreatedAt) = 2025    -- scan
```
The index stores raw `CreatedAt`, sorted. `YEAR(CreatedAt)` isn't stored, so SQL Server must compute it for **every row**.

```sql
WHERE CreatedAt >= '2025-01-01' AND CreatedAt < '2026-01-01'   -- seek
```

| Bad (scan) | Good (seek) |
|---|---|
| `WHERE YEAR(CreatedAt) = 2025` | `WHERE CreatedAt >= '2025-01-01' AND CreatedAt < '2026-01-01'` |
| `WHERE Total * 2 > 100` | `WHERE Total > 50` |
| `WHERE LEFT(Name, 3) = 'Ali'` | `WHERE Name LIKE 'Ali%'` |
| `WHERE Name LIKE '%ali'` | Leading wildcard, no normal index fix |

**Rule:** don't wrap the indexed column in a function. Move the math to the other side.

## 4. Interview One-Liners

- Selectivity decides if an index is worth it. Few matching rows → seek, many → scan.
- Low-selectivity column + skewed data + querying the rare value → filtered index.
- The optimizer, not you, chooses seek vs scan per query using statistics.
- Function on an indexed column in `WHERE` → non-SARGable → scan.
- Scan isn't always bad. It's bad on big tables when you only need a few rows.
