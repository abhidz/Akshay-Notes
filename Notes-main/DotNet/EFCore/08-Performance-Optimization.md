# ⚡ EF Core Performance Optimization — Interview Crux

## 1️⃣ `IEnumerable` vs `IQueryable` ⭐

| | **`IQueryable<T>`** | **`IEnumerable<T>`** |
|---|---------------------|----------------------|
| Represents | A **query** that can run on a DB/remote source — **deferred execution** | An **in-memory collection** |
| Where filtering happens | **In the database** (translated to SQL) | **In app memory** |
| Efficiency | ✅ Only needed rows come over the wire | ❌ Loads everything first |

```csharp
// ❌ IEnumerable — loads ALL employees into memory, then filters in C#
var employees = context.Employees.ToList();
var filtered  = employees.Where(e => e.Age > 30);

// ✅ IQueryable — SQL filters first, then materializes
var employees = context.Employees.Where(e => e.Age > 30).ToList();
// SELECT ... FROM Employees WHERE Age > 30
```
> Execution methods (`ToList`, `FirstOrDefault`, `foreach`) run the query. **DB connection opens during enumeration.**
> ⚠️ Avoid enumerating inside a loop (bad enumeration):
> `foreach (var item in dbContext.Authors) { }` holds the connection open → materialize first.

---

## 2️⃣ Query-level optimizations ✅

| Tip | Why |
|-----|-----|
| **`AsNoTracking()`** for reads | Change tracking is expensive |
| **`Select()` only needed columns** | Avoid loading full entities |
| **`.Take()` / `.Skip()`** | Pagination → translated to `OFFSET … FETCH NEXT` |
| **`AsSplitQuery()`** | Avoid cartesian explosion with multiple includes ([details](03-Loading-Related-Data.md)) |
| **Eager load with `Include`** | Avoid N+1 queries from lazy loading |
| **Indexes** in DB | Seek instead of scan ([SQL Indexes](../SQL/01-Indexes.md)) |
| **Check the generated SQL / execution plan** | `ToQueryString()`, logging, `TagWith()` |
| **Compiled queries** | `EF.CompileQuery` for hot paths |
| **Batch updates** | `ExecuteUpdate/Delete` (EF 7+) instead of load-modify-save |

### Ordering gotcha
```csharp
.OrderBy(x => x.FirstName).ThenBy(x => x.LastName)     // ✅ correct
.OrderBy(x => x.FirstName).OrderBy(x => x.LastName)    // ❌ only the LAST OrderBy counts
```

---

## 3️⃣ 🔐 Security & safe querying
- EF uses **parameterized queries** → LINQ is safe from SQL injection. Insert/Update/Delete are all parameterized.
- Use **variables** in LINQ (not hard-coded literals).
- Raw SQL → **`FromSqlInterpolated`** or parameters; **never concatenate** ([Raw SQL](05-Raw-SQL-Stored-Procs-and-Views.md)).
- Sanitize API input (validate; custom JSON converter / validation).

---

## 4️⃣ Choosing a loading strategy
- Eager (`Include`) when you know you need it.
- Lazy → simpler but **N+1 risk**.
- Explicit → only in special cases.
- Best of all → **projection (`Select`)**.

---

## 5️⃣ Database-level
- Indexes on filter/join/sort columns; **avoid functions on indexed columns** (`WHERE LOWER(Name)=…` ❌).
- Prefer `INNER JOIN`; use `LEFT JOIN` only when needed.
- Avoid `FULL OUTER JOIN` / `CROSS JOIN` on big tables.
- Use window functions smartly (`ROW_NUMBER() OVER (PARTITION BY …)`).
- Always check the **actual execution plan**.
→ see [SQL Performance](../SQL/04-Query-Execution-and-Performance.md)

---

## 🧠 Quick recall (the "interview crux order")
1. **IQueryable** — filter in DB, not memory
2. **AsNoTracking** — for reads
3. **Select** — only needed columns
4. **Take/Skip** — paginate
5. **Include vs AsSplitQuery** — avoid explosion / N+1
6. **Indexes + execution plan**
7. **Parameterize** everything
