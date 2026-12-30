# 🚀 Query Execution Plan & Performance Tuning

> **Execution plan** = SQL Server's *roadmap* for fetching data. In SSMS: **Include Actual Execution Plan** (Ctrl+M).

It shows: **how tables are accessed** (Seek/Scan), **join types**, **estimated cost & row counts**.

---

## 1️⃣ Table Scan vs Index Scan vs Index Seek

| Operation | What it does | Speed |
|-----------|--------------|-------|
| **Table Scan** | Reads the **entire table** (no useful index) | 🐌 Bad for large tables |
| **Index Scan** | Reads the **entire index** (not whole table) | 😐 OK |
| **Index Seek** | Uses B-tree to jump **directly** to matching rows — **O(log n)** | ⚡ Best |

**Table scan happens when:** no index on the filtered column, or a **non-SARGable** condition is used.

```sql
SELECT * FROM Employee WHERE EmployeeID = 101;         -- ✅ Index Seek
SELECT * FROM Employee WHERE LOWER(Name) = 'john';     -- ❌ Scan (function on column)
SELECT * FROM Employee WHERE Name = 'John';            -- ✅ Seek (with index on Name)
```

### Key Lookup (Bookmark lookup)
Index is **non-covering** → after the seek, engine must go to the table for remaining columns. Fix: **covering index** (`INCLUDE` columns) or select fewer columns.

---

## 2️⃣ Join algorithms

| Join | How it works | Best when |
|------|--------------|-----------|
| **Nested Loop** | For each row in A, find matches in B (nested for-loop) | **Small** datasets, indexed join column |
| **Merge Join** | Walk two **sorted** inputs together | Both inputs **sorted/indexed on join column** (e.g. clustered), large pre-sorted sets |
| **Hash Join** | Build hash table from one input | Large, **unsorted**, unindexed sets |

---

## 3️⃣ ⚡ How to optimize a slow query (checklist)

### 🔍 Diagnose
- **Analyze execution plan** → look for table scans, missing indexes, costly joins.
- Profile with **SQL Server Profiler / Extended Events / `sp_whoisactive`**.

### 📇 Indexes
- Index columns used in `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY` — see [Indexes](01-Indexes.md).
- Use **covering** and **filtered** indexes.
- ⚠️ Don't over-index (slows writes).

### ✍️ Write SARGable queries
```sql
-- ❌ Not SARGable
WHERE YEAR(DateColumn) = 2024
WHERE LOWER(Name) = 'john'

-- ✅ SARGable (index can be used)
WHERE DateColumn >= '2024-01-01' AND DateColumn < '2025-01-01'
WHERE Name = 'John'
```
> **SARGable** = *Search ARGument-able* → `Column = @Value`, not `FUNCTION(Column) = Value`.

### 📉 Fetch less
- ❌ `SELECT *`  →  ✅ `SELECT Name, Salary` (less I/O + memory).
- Use `OFFSET/FETCH` (pagination).

### 🔗 Joins & subqueries
- Prefer **INNER JOIN** over OUTER JOIN if possible.
- Use `EXISTS` instead of `IN` for large lists.
- Convert **correlated subqueries** → JOINs / CTEs.
- Avoid `FULL OUTER JOIN` / `CROSS JOIN` on large tables.
- Index **FK and join columns**.

### 🧰 Temp data
- **Table variables** for small sets; **temp tables** for bigger/reused sets ([CTE vs Temp](06-CTE-and-Temp-Tables.md)).
- Avoid excessive TempDB usage.

### 🔒 Concurrency
- Keep transactions short.
- Use **READ COMMITTED SNAPSHOT** to reduce blocking.
- `WITH (NOLOCK)` only if **dirty reads are acceptable** ⚠️.

### 🧱 Structure
- **Partition** big tables ([Partitioning](09-Partitioning.md)).
- **Indexed views / cache tables** for frequent heavy aggregates.
- Query hints (`WITH (INDEX(Name))`) — last resort.

---

## 4️⃣ EF Core / app-side tips (cross-ref)
- `AsNoTracking()` for read-only · `Select()` only needed columns · `.Take()/.Skip()` for pagination
- `AsSplitQuery()` for multiple includes · parameterized queries only
- → details in [EF Core Performance](../EFCore/08-Performance-Optimization.md)

---

## 🧠 Quick recall
- **Seek > Scan > Table scan.**
- **No functions on indexed columns.**
- **No `SELECT *`.**
- Check the **actual execution plan** first.
