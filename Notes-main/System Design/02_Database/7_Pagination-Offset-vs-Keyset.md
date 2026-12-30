# Pagination: Offset vs Keyset

Concept note (theory + interview prep). Follows [6_EF-Core-N-Plus-1.md](6_EF-Core-N-Plus-1.md).

---

## 1. Need

You can't return 50M orders at once. Return one **page** (e.g. 20 rows) at a time.

## 2. Offset Pagination (common way) and its Problem

```sql
SELECT * FROM Orders
ORDER BY Id
OFFSET 100000 ROWS FETCH NEXT 20 ROWS ONLY;     -- page 5001
```

```csharp
db.Orders.OrderBy(o => o.Id).Skip(100000).Take(20)
```

"Skip 100,000 rows, take 20." Simple, and the user can jump to any page number.

### Problem 1: deep pages are slow
The DB cannot jump to row 100,001. It must **read and discard** the first 100,000 rows, then return 20.

| Page | Rows skipped | Work |
|---|---|---|
| 1 | 0 | Fast |
| 500 | 10,000 | Slower |
| 50,000 | 1,000,000 | Very slow |

Both pages return 20 rows, but page 50,000 does far more work. Page 1 ≈ 5 ms, page 50,000 ≈ seconds.

### Problem 2: shifting data
```
User is on page 1 (rows 1-20). A new row is inserted at the top.
User clicks "next" → OFFSET 20 → row 20 shows up AGAIN (everything shifted by 1).
```
Rows can be **duplicated or skipped** if data changes between clicks.

## 3. Keyset Pagination (the fix)

Don't say "skip N rows". Say "give me rows **after the last one I saw**." The client sends back the last `Id` it received.

```sql
-- page 1
SELECT TOP 20 * FROM Orders ORDER BY Id;                     -- last Id returned: 20
-- page 2
SELECT TOP 20 * FROM Orders WHERE Id > 20 ORDER BY Id;       -- last Id returned: 40
-- page 3
SELECT TOP 20 * FROM Orders WHERE Id > 40 ORDER BY Id;
```

```csharp
db.Orders.Where(o => o.Id > lastId).OrderBy(o => o.Id).Take(20)
```

- The number is the **actual last Id returned**, not "previous + 20". IDs can have gaps (deleted rows). The client just sends back what it received.
- `WHERE Id > 20` is an **index seek**: SQL Server jumps straight there and reads 20 rows. Earlier rows are never touched.
- Continuing from "after Id X" means inserts elsewhere don't cause duplicates or skips.

| Page | Offset | Keyset |
|---|---|---|
| 1 | Fast | Fast |
| 50,000 | Very slow | **Fast (same as page 1)** |

## 4. Index Requirement (critical)

The `WHERE` and `ORDER BY` columns **must be indexed**, in the same order. Otherwise it is a nightmare.

| Sort / filter column | Index? | Result |
|---|---|---|
| `Id` (clustered key) | Already indexed | Fast seek |
| `CreatedAt`, no index | None | Scans and sorts the whole table for every page, as bad as offset or worse |
| `(CreatedAt, Id)` with index `IX (CreatedAt, Id)` | Yes | Fast seek |

Sorting by a non-unique column (e.g. `CreatedAt`): add `Id` as a **tiebreaker**:

```sql
WHERE (CreatedAt > @lastCreatedAt)
   OR (CreatedAt = @lastCreatedAt AND Id > @lastId)
ORDER BY CreatedAt, Id
```

## 5. Trade-offs

| | Offset | Keyset |
|---|---|---|
| Query | `OFFSET 100000 FETCH 20` | `WHERE Id > @lastId ORDER BY Id` |
| Deep pages | Slow | Same speed as page 1 |
| Data changes | Duplicates / skipped rows | Stable |
| Jump to page N | Yes | No (next / previous only) |
| Best for | Small data, admin screens with page numbers | Large data, feeds, infinite scroll, APIs |
| Needs | Nothing special | Index on `WHERE` + `ORDER BY` columns |

Other keyset notes:
- Needs a **unique, ordered** column (use a tiebreaker if not unique).
- The client must carry the last value, often wrapped in an opaque **cursor** token.

## 6. Interview One-Liners

- Offset reads and discards N rows, so deep pages are slow and data shifts cause duplicates.
- Keyset uses `WHERE Id > last` with an index seek, so every page costs the same.
- Index the `WHERE` + `ORDER BY` columns, add `Id` as tiebreaker for non-unique sorts.
- Use offset for small data with page numbers, keyset for large data, feeds and APIs.
