# Covering Index and Included Columns (SQL Server)

Concept note (theory + interview prep). Follows [1_Clustered-vs-NonClustered-Index.md](1_Clustered-vs-NonClustered-Index.md).

---

## 1. Problem: Key Lookup cost

```sql
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId ON Orders(CustomerId);

SELECT Status, Total FROM Orders WHERE CustomerId = 42;   -- hot query
```

1. Seek the index → PKs of customer 42's orders (say 500).
2. **500 Key Lookups** into the clustered index (the Orders table) to fetch `Status`, `Total`.

Each Key Lookup is a separate B-tree walk (~3-4 page reads) on scattered pages = random IO.

### What does "Seek" mean?

**Seek** = use the index to jump straight to the matching entries instead of reading everything.
Analogy (dictionary): **Seek** = open at "M" and find "Mango". **Scan** = read from page 1.

The non-clustered index on `CustomerId` is sorted:

```
CustomerId | PK
1          | 77
...
42         | 10     ← seek lands here (walk root → intermediate → leaf)
42         | 55
42         | 90
... (500 entries for customer 42)
43         | 31
```

"Seek for `CustomerId = 42`" = walk the B-tree to the **first** entry for 42, then read **forward** until the ID changes. Same-customer entries are neighbours, so only that small block is read.

### Which step is expensive? (500 orders example)

```
Step 1: Seek index → read 42→PK1 ... 42→PK500    CHEAP (neighbours, few pages)
Step 2: for each of 500 PKs, go to Orders table  COSTLY (500 separate trips)
        and read Status, Total
```

- Step 1 is cheap: one seek + short sequential read.
- Step 2 is costly: each PK = its own B-tree walk (~3-4 reads), and the 500 rows are **scattered** across the table (random IO).
- Both columns (`Status`, `Total`) come from the same row, so it's **one trip per PK**. The cost is the **number of trips**, not the number of columns.
- Covering index puts `Status`, `Total` into the index next to the PK → step 1 returns everything → step 2 is skipped.

| Matching rows for the value | Action |
|---|---|
| Few (e.g. 3) | Key Lookup is fine, leave it |
| Many (hundreds+) **and** hot query | Covering index |
| `SELECT *` | Covering impractical (index would copy the table) |

| Matching rows | Key Lookups | Page reads (about) |
|---|---|---|
| 3 | 3 | ~10 |
| 500 | 500 | ~1,500 |
| 50,000 | 50,000 | ~150,000 |

- Few rows → Key Lookup is fine, no need to "fix" it.
- Many rows on a hot query → bottleneck. The optimizer may even abandon the index for a scan (500 random reads vs one sequential scan).
- Only the `Orders` table is involved (not `Customers`).

## 2. Solution: Covering Index

Make the index hold **every column the query uses** (`SELECT`, `WHERE`, `JOIN`, `ORDER BY`). The query is answered from the index alone → **no Key Lookup** (the operator disappears from the plan).

```sql
CREATE NONCLUSTERED INDEX IX_Cover ON Orders(CustomerId, Status, Total);
```

- "Covering" is a property of a **query + index pair**.
- The PK (`OrderId`) is always in a non-clustered index, so selecting it is free.
- `SELECT *` is almost never covered.

## 3. Composite Key = One Sorted List (Leftmost Prefix)

`(CustomerId, Status, Total)` is sorted like a phone book: by `CustomerId`, ties by `Status`, ties by `Total`.

```
CustomerId | Status  | Total | PK
41         | Paid    | 90    | 7
42         | Paid    | 80    | 90
42         | Paid    | 100   | 10
42         | Shipped | 250   | 55
43         | Paid    | 60    | 31
```

| Query | Can seek? | Why |
|---|---|---|
| `WHERE CustomerId = 42` | Yes | First column, contiguous block |
| `WHERE CustomerId = 42 AND Status = 'Paid'` | Yes | Still contiguous |
| `WHERE Status = 'Paid'` | No (scan) | Scattered across customers |

**Leftmost prefix rule:** an index helps only if the query uses its leading column(s). Put the `WHERE` / equality column first.

## 4. Problem with Putting Everything in the Key

`Status` and `Total` are only **read**, never searched or sorted. As key columns they are:
- kept sorted (extra work on writes)
- stored at **every level** of the B-tree → bigger tree

## 5. Solution: `INCLUDE`

```sql
CREATE NONCLUSTERED INDEX IX_Cover
ON Orders(CustomerId)           -- key: seek / sort
INCLUDE (Status, Total);        -- payload: leaf level only
```

| | Key columns | Included columns |
|---|---|---|
| Sorted | Yes | No |
| Stored at | All tree levels | Leaf level only |
| Usable for seek / `WHERE` / `ORDER BY` | Yes | No (read only) |
| Counts toward key size limit (16 cols, 900 B clustered / 1700 B non-clustered) | Yes | No |

**Rule of thumb:** used in `WHERE` / `JOIN` / `ORDER BY` → key. Only in `SELECT` → `INCLUDE`.

## 6. Trade-offs

- Reads: no Key Lookup, much faster for the covered query.
- Size: index grows (extra column copies at the leaf).
- Writes: updating an included column still updates the index.
- Tied to specific queries. If the query changes, coverage may break.
- Don't `INCLUDE` huge columns (`NVARCHAR(MAX)`, blobs): the index becomes almost as big as the table.
- Cover your **hottest** queries only, not everything.

## 7. Interview One-Liners

- Key Lookup = extra trip to the clustered index for columns the non-clustered index lacks. Cheap for few rows, costly for many.
- Covering index = holds all columns the query needs → no Key Lookup.
- Seek/sort columns in the key, select-only columns in `INCLUDE` → smaller tree.
- Composite index is one sorted list. Leftmost prefix rule decides what can seek.
- Not every Key Lookup is bad. It is bad when it runs many times.
