# 📇 Indexes in SQL Server

> **One line:** An index works like a **book's table of contents** — SQL Server finds rows without scanning the whole table.

✅ Reduces I/O · ✅ Speeds up WHERE / JOIN / ORDER BY / GROUP BY · ⚠️ Slows INSERT/UPDATE/DELETE (index must be maintained)

---

## 1️⃣ Clustered vs Non-Clustered

| | **Clustered** | **Non-Clustered** |
|---|---------------|-------------------|
| What it does | **Physically orders** the table rows | Separate structure with **pointers** to rows |
| Per table | **Only 1** (data itself is sorted) | **Many** |
| Leaf nodes contain | **Actual table data** | Key + **row locator** (clustered key or RID) |
| Default for | **Primary Key** | Other indexes |
| Best for | Range queries, `BETWEEN`, `ORDER BY`, large result sets, joins on PK | Point lookups, specific `WHERE` conditions |
| Trade-off | Fast reads; inserts may cause page splits | Faster reads, slower writes (extra storage) |

```sql
CREATE CLUSTERED INDEX     IX_Employee_ID       ON Employee(EmployeeID);
CREATE NONCLUSTERED INDEX  IX_Employee_Name     ON Employee(Name);
CREATE UNIQUE INDEX        IX_Employee_Email    ON Employee(Email);   -- also enforces uniqueness
```

> 💡 Even if you insert rows in random order, SQL Server keeps them **sorted by the clustered index key** automatically.

---

## 2️⃣ Internal structure — **B+ Tree** 🌳

```
            [ Root ]
           /    |    \
   [Intermediate nodes]
     /     |      \
 [Leaf]  [Leaf]  [Leaf]
```
- **All leaf nodes are at the same height** (balanced tree) → predictable lookup cost, **O(log n)**.
- **Clustered:** leaf = actual data rows.
- **Non-clustered (on LastName):** leaf = `LastName + row locator`.
  - If table has a clustered index → locator = **clustered key** (e.g. `EmployeeID`).
  - If no clustered index (heap) → locator = RID.
- **Key Lookup:** if the non-clustered index doesn't have all columns needed → engine jumps to the clustered index to fetch the rest.
- **Covering index:** contains all columns the query needs → **no key lookup**.

---

## 3️⃣ Unique index
Ensures all values in a column (or set of columns) are unique, **and** gives faster lookups. Used for `UNIQUE` constraints.

---

## 4️⃣ How to decide which columns to index? 🤔

### ✅ Index these
| Column type | Why |
|-------------|-----|
| Frequently in **WHERE, JOIN, GROUP BY, ORDER BY** | Biggest benefit |
| **High cardinality** (Email, SSN – many unique values) | Selective |
| **Primary keys** | Clustered by default |
| **Foreign keys** | ⚠️ **NOT indexed automatically** — add one yourself! |
| Columns often used **together** | Composite (multi-column) index |

### ❌ Be careful
- **Low cardinality** (Gender, IsActive) — unless in a composite index.
- **Too many indexes** → slows writes, wastes storage. Avoid over-indexing.

> 🧠 **PK → clustered index (automatic). FK → no index (manual).**

---

## 🧠 Quick recall
- 1 clustered, many non-clustered.
- B+ tree, balanced, O(log n).
- Index FKs & join columns manually.
- Covering index avoids key lookups.
- See [Query Performance](04-Query-Execution-and-Performance.md) for seek vs scan.
