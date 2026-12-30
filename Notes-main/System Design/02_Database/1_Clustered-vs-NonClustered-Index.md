# Clustered vs Non-Clustered Index (SQL Server)

Concept note (theory + interview prep).

---

## 1. Problem

`Orders` table with 50M rows:

```sql
SELECT * FROM Orders WHERE OrderId = 987654;
```

No index → **table scan** → reads all 50M rows to find one. Slow, and it gets worse as data grows.

## 2. Solution: Index

An index is a **B-tree** sorted by a column. Instead of scanning 50M rows, the DB walks root → intermediate → leaf in about **3–4 page reads**.
(Binary search happens only *inside* a single page.)

## 3. Clustered Index

- The **table data itself**, ordered by the key. Leaf level = actual rows.
- **Only 1 per table.**
- Created on the **Primary Key by default** (PK and clustered index are separate concepts, they just default together).
- Fastest lookup: no extra hop to the data.

```sql
CREATE TABLE Orders (
    OrderId BIGINT IDENTITY PRIMARY KEY CLUSTERED,
    CustomerId INT, Status TINYINT, Total DECIMAL(18,2)
);
```

> "Physically sorted" is loose. Leaf pages are **logically** linked in key order. After page splits they can be out of order on disk (fragmentation).

### What is above the leaf level?

Upper levels hold only **keys + pointers** to the level below, not rows.

```
                 [ Root ]                  key ranges → child pages
              /     |      \
       [ 1.. ]  [ 1000.. ]  [ 2000.. ]     intermediate level
        /   \      /   \
  Leaf pages (actual rows):
  [1,2,3..] [4,5,6..] [1000,1001..] ...
```

| Level | Holds |
|---|---|
| Root | Key ranges + pointers to next level |
| Intermediate | Key ranges + pointers to leaf pages |
| Leaf | The **actual rows** (all columns) |

Example: `WHERE OrderId = 1500`
1. Root: "1500 is between 1000 and 2000 → go to that page."
2. Intermediate: "1500 is in this range → go to that leaf page."
3. Leaf: find row 1500 → full row is right there. (3 hops = ~3 page reads)

Upper levels are tiny (only key + pointer, hundreds per page), so even for 50M rows they stay cached in memory. Only the leaf read touches disk. This is why a **narrow clustered key** matters: the key is repeated in all upper pages.

A non-clustered index has the same shape. Only its leaf holds `indexed column + PK` instead of the full row.

## 4. Non-Clustered Index

- A **separate structure**: indexed column + the **clustered key (PK)** as pointer.
- **Many allowed.**
- Flow: seek index → get PK → **Key Lookup** into the clustered index → fetch the full row.

```sql
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId ON Orders(CustomerId);
```

```
WHERE CustomerId = 42
  1. Seek IX_Orders_CustomerId → PKs [10, 55, 90]
  2. Key Lookup x3 → fetch Status, Total ...
```

Key Lookup = random IO. Cheap for a few rows, expensive for thousands (optimizer may then choose a scan instead). Fixed by a covering index (next topic).

| | Clustered | Non-clustered |
|---|---|---|
| Count | 1 | Many |
| Leaf holds | Actual row | Key + PK pointer |
| Lookup | Direct | Seek + Key Lookup |

## 5. Trade-offs

| Aspect | Impact |
|---|---|
| Reads | Faster `WHERE` / `JOIN` / `ORDER BY` |
| Writes | Every INSERT/UPDATE/DELETE updates **every** index → slower |
| Storage | Each non-clustered index is a copy of its columns + PK |
| Maintenance | Fragmentation, statistics, rebuilds |

**Why not index every column?** You *can* create many non-clustered indexes. You *shouldn't* because of write cost and storage, not because "only one can exist" (that limit is for clustered only).

## 6. Choosing the Clustered Key

Best: **narrow, unique, static, ever-increasing** (e.g. `BIGINT IDENTITY`).
- **Narrow**: the clustered key is copied into every non-clustered index.
- **Increasing**: new rows append at the end.

### Why random GUID is bad as clustered key

GUIDs are orderable, but **random**. Rows must stay in key order, so a new row often belongs in the **middle of a full page** → **page split** (allocate a new page, move half the rows).

```
Page 1: [10, 30, 50, 70]  full
Insert 40 → split → Page 1: [10, 30]   Page 3: [40, 50, 70]
```

Consequences:
- Slow inserts (splits, extra IO)
- Fragmentation, half-empty pages
- Poor cache use (random pages touched)
- Wider key (16 B vs 4 B), copied into every non-clustered index

Sequential key → append at end (cheap). Random key → insert in middle (splits, expensive).

## 7. If You Need GUIDs

**Option 1: Sequential GUID** (always increasing → append at end)
- `NEWSEQUENTIALID()`: SQL Server column `DEFAULT` only, not callable from C#.
- `Guid.CreateVersion7()`: .NET 9+, time-ordered.
- Trade-off: slightly predictable (rough creation time).

**Option 2: Internal key + public key** (common product-company pattern)

```sql
CREATE TABLE Orders (
    Id BIGINT IDENTITY PRIMARY KEY CLUSTERED,   -- internal, small, sequential
    PublicId UNIQUEIDENTIFIER NOT NULL,          -- external, random GUID
    ...
);
CREATE UNIQUE NONCLUSTERED INDEX IX_Orders_PublicId ON Orders(PublicId);
```

- `Id` (bigint): clustered, fast inserts, used for joins internally.
- `PublicId` (GUID): exposed in API/URLs, unguessable.
- Trade-off: two IDs; lookup by `PublicId` = seek + key lookup.

## 8. IDOR (why not expose `Id`)

**Insecure Direct Object Reference**: user changes `/orders/101` → `/orders/102` and sees someone else's data if the server doesn't check ownership.

- **Real fix:** ownership check on every request: `Where(o => o.Id == id && o.UserId == currentUserId)`
- Random `PublicId` is a **second layer** (unguessable), not a replacement.

## 9. Interview One-Liners

- Clustered = the table, sorted by key. One per table. Default on PK.
- Non-clustered = separate B-tree with key + PK pointer. Causes Key Lookup.
- Reads vs writes is the core trade-off. Indexes speed reads, slow writes.
- Random GUID clustered key → page splits + fragmentation. Use sequential GUID or bigint identity + public GUID.
- PK ≠ clustered index.
