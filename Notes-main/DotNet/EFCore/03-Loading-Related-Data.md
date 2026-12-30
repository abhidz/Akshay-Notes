# 🔗 Loading Related Data (Include, Split Query, Lazy, Explicit)

## 1️⃣ Three strategies

| Strategy | When loaded | Pros | Cons |
|----------|-------------|------|------|
| **Eager** — `Include()` | With the main query | One round trip, predictable | Big JOINs → **Cartesian explosion** |
| **Lazy** | When you first **access** the navigation property | Loads only what you touch | **N+1 query problem** |
| **Explicit** — `Entry().Collection().Load()` | When **you call Load** | Full control, loads only when needed | Extra code (not "lazy" loading!) |

---

## 2️⃣ Eager loading — `Include` / `ThenInclude`

```csharp
var orders = await _context.Orders
    .Include(o => o.Customer)            // load Customer
        .ThenInclude(c => c.Address)     // …then Customer's Address (nested)
    .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)
    .ToListAsync();
```
- `Include` loads the **immediate** related entity; `ThenInclude` loads **nested** ones.
- You can **filter & sort** included data (EF Core 5+):
```csharp
.Include(a => a.Books.Where(b => b.Date.Year >= 2015).OrderBy(b => b.Title))
```
- **By default the entire collection** is retrieved.
- ⚠️ Composing **many** Includes can cause performance problems — monitor your SQL.

### Auto include (always)
```csharp
modelBuilder.Entity<Author>().Navigation(a => a.Books).AutoInclude();   // EF Core 6
```
→ After this you don't need `.Include` at all (use `.IgnoreAutoIncludes()` to skip).

---

## 3️⃣ 💥 Cartesian Explosion & `AsSplitQuery()`

By default `Include` = **one big SQL JOIN**. With multiple 1-to-many collections the result is a **cartesian product** (multiplication) → duplicated rows, more memory & network.

```
Blog 1 → 2 Posts → 6 Comments   → returns 6 rows (Blog & Post data repeated each time)
         but logically: 1 blog, 2 posts, 6 comments
```

**Example:** 1 Student × 10 Course enrollments × 10 Sport enrollments → **100 rows instead of 21**
(10×10 vs 10+10+1 — *multiplication replaced by addition*).

### ✅ Fix: `AsSplitQuery()`
```csharp
var students = _ctx.Student
    .Include(s => s.Enrollment).ThenInclude(e => e.Course)
    .Include(s => s.SportEnrollment).ThenInclude(e => e.Sport)
    .AsSplitQuery()
    .ToList();
```
EF sends **separate SQL queries** (Students, Enrollments, SportEnrollments) and **merges in memory**.

| | Single query (default) | `AsSplitQuery()` |
|---|-----------------------|------------------|
| SQL | One JOIN | One per include |
| Data duplication | High | None |
| Consistency | Single snapshot | Possible changes between queries |
| Good for | Single 1-to-many | **Multiple** collections |

> Set globally: `UseSqlServer(conn, o => o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery))`

---

## 4️⃣ Explicit loading — load for objects **already in memory**

```csharp
var student = _ctx.Student.FirstOrDefault(x => x.Id == 1);

_ctx.Entry(student).Collection(x => x.Enrollment).Load();       // for a collection (List)
_context.Entry(book).Reference(b => b.Author).Load();          // for a single object
```
Filter before loading with `.Query()`:
```csharp
context.Entry(samurai).Collection(s => s.Quotes).Query().Where(q => q.Quote.Contains("Happy")).Load();
```
- Can only load from a **single object**.
- Use when you need related data **only in some cases**.
- ⚠️ This is **explicit loading, not lazy loading** (you're explicitly telling EF "load it now").

---

## 5️⃣ Lazy loading — 3 ways

> Delays loading related data **until first access**. Downside: **N+1** if you loop and touch a navigation each time.

### Way 1 — Proxies (`Microsoft.EntityFrameworkCore.Proxies`)
```csharp
optionsBuilder.UseLazyLoadingProxies().UseSqlServer(conn);   // enable

public class Employee
{
    public int Id { get; set; }
    public virtual ICollection<Project> Projects { get; set; }   // MUST be virtual
}

var emp = context.Employees.First();
var projects = emp.Projects;       // ← query fires HERE
```
EF generates a **proxy subclass at runtime** that overrides the virtual navigation and queries when accessed.

### Way 2 — `ILazyLoader` injection (no proxies)
Field-backed navigation with `ILazyLoader` — no proxy, but more code.

### Way 3 — Explicit loading *(not truly lazy)*
See above.

> ⚠️ **`AsNoTracking` ⇒ lazy loading won't load navigations.** `var items = order.OrderItems;` → won't load.

---

## 6️⃣ Which to choose?

| Situation | Choose |
|-----------|--------|
| You know related data is needed | ✅ **Eager** (`Include`) |
| Multiple collections included | Eager + **`AsSplitQuery`** |
| Need related only sometimes | **Explicit** |
| Looping & touching navigations | ❌ avoid lazy (N+1) |
| Only need a few columns | **`Select()` projection** — best of all |

---

## 🧠 Quick recall
- `Include` → immediate · `ThenInclude` → nested.
- Cartesian explosion → **`AsSplitQuery()`**.
- Lazy = proxies + `virtual` → beware **N+1**.
- Explicit = `Entry(x).Collection/Reference(...).Load()`.
