# EF Core N+1 Problem

Concept note (theory + interview prep). Follows [5_Concurrency-Rowversion.md](5_Concurrency-Rowversion.md).

---

## 1. Problem

> You load a list of rows (1 query), then read their related FK-table data, and EF runs **one extra query per row** (N queries).

```csharp
var orders = await db.Orders.ToListAsync();          // 1 query: 100 orders

foreach (var o in orders)
    Console.WriteLine(o.Customer.Name);               // 1 query PER order (lazy loading)
```

```
SELECT * FROM Orders                       -- 1
SELECT * FROM Customers WHERE Id = 5       -- order 1
SELECT * FROM Customers WHERE Id = 9       -- order 2
...                                        -- N times → 1 + N queries
```

Why it hurts:
- Each query has round-trip and parsing overhead even when fast.
- 101 queries x 2 ms ≈ 200 ms. With 10,000 orders ≈ 20 s.
- Fine in dev (10 rows), breaks in production (100K rows).

The extra queries come from the **line that touches related data** (`o.Customer.Name`), not from the first query.

Swapping direction does not help: `db.Customers.ToListAsync()` then `c.Orders` per customer is still 1 + N.

## 2. Fixes (change how many queries run)

**`Include`** loads related data in the same query (JOIN):

```csharp
var orders = await db.Orders.Include(o => o.Customer).ToListAsync();
// SELECT o.*, c.* FROM Orders o JOIN Customers c ON c.Id = o.CustomerId
```

**Projection (`Select`)** is usually the best for read endpoints. Fetches only needed columns:

```csharp
var rows = await db.Orders
    .Select(o => new { o.Id, CustomerName = o.Customer.Name })
    .ToListAsync();
```

## 3. Performance Tweaks (not N+1 fixes)

| Feature | What it does | Solves N+1? |
|---|---|---|
| `Include` | Loads related data in the same query | **Yes** |
| Projection (`Select`) | Only needed columns, JOIN in SQL | **Yes** |
| `AsSplitQuery` | Splits a big JOIN into a few queries | No |
| `AsNoTracking` | EF doesn't track entities → lighter, faster reads | No |

- **N+1 fixes** change *how many queries* run (101 → 1 or 2).
- **`AsNoTracking`** changes *how much work EF does per row*.
- **`AsSplitQuery`** changes *how JOIN data comes back*.

`AsSplitQuery` is for `Include` of a **collection**:

```csharp
db.Customers.Include(c => c.Orders).AsSplitQuery().ToListAsync();
```

A single JOIN repeats each customer's columns once per order (**cartesian explosion**). Split query sends a fixed number of queries (2 here), not N+1.
Caution: not always faster. More queries, and data can change between them. Use when `Include` of a collection returns a huge repeated result.

## 4. Detecting N+1

1. **Log the SQL:**
   ```csharp
   optionsBuilder
       .LogTo(Console.WriteLine, LogLevel.Information)
       .EnableSensitiveDataLogging();   // dev only
   ```
   Same query repeated with different IDs = N+1.
2. **Count queries per request.** A list page should run 1-3 queries. 50-100 means something is wrong. Tools: SQL Profiler / Extended Events, MiniProfiler, Application Insights, OpenTelemetry traces.
3. **Code smells:** `foreach` accessing a navigation not `Include`d; `db.X.Where(...)` inside a loop; `UseLazyLoadingProxies()` enabled.

## 5. Prevention Habits

- Keep lazy loading **off** (default). A missing `Include` then gives `null`, so you notice immediately.
- Prefer **projection** for read endpoints.
- Check query count in dev for list pages.

## 6. Interview One-Liners

- N+1 = 1 query for the list + 1 per row for related data.
- Fix with `Include` or projection. Detect by logging SQL / counting queries per request.
- `AsNoTracking` and `AsSplitQuery` are performance tweaks, not N+1 fixes.
- Lazy loading makes accidental N+1 easy. Keep it off.
