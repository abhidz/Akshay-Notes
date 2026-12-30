# 🔐 Transactions, Pipeline Events & Interceptors

## 1️⃣ Transactions in EF Core

- **`SaveChanges()` is always wrapped in a DB transaction** (all-or-nothing within one call).
- For **multiple operations** across several `SaveChanges`/raw SQL calls → open your own transaction.

```csharp
using var transaction = _context.Database.BeginTransaction();   // ONE transaction
try
{
    var order = new Order { CustomerId = 1, Total = 500 };
    _context.Orders.Add(order);
    _context.SaveChanges();

    var product = _context.Products.First(p => p.Id == 10);
    product.Stock -= 1;
    _context.SaveChanges();

    transaction.Commit();            // ✅ all succeed
}
catch (Exception)
{
    transaction.Rollback();          // ❌ any fails → undo all
}
```
Ensures multiple operations **succeed or fail together (atomicity)**.

### Demo: Cancel a book contract (2 tasks)
1. Update artist comment (`LastName` field, demo only)
2. Delete the book

| Version | Result |
|---------|--------|
| **Default (BAD in case of error)** | `SaveChanges()` has its own tx; `ExecuteSqlInterpolated` runs in a **separate** tx → if one fails, the other is **already committed**, can't roll back together |
| **Custom transaction** ✅ | `BeginTransaction()` wraps both; commit/rollback together |

> By default **raw SQL methods execute in their own transaction immediately**, not part of `SaveChanges`.

### Other transaction options
- **Using an existing transaction** (share between contexts/ADO.NET)
- **`System.Transactions`** (`TransactionScope`)
- Savepoints; rollback / commit control through `Database.Transaction`.

---

## 2️⃣ Pipeline events

### A) EF Core API events — **individual event handlers**
Declare a method as a handler of the target event:

| Event | When |
|-------|------|
| `DbContext.SavingChanges` | Before save |
| `DbContext.SavedChanges` | After successful save |
| `DbContext.SaveChangesFailed` | Save failed (error handling) |
| `ChangeTracker.Tracked` | Entity starts being tracked |
| `ChangeTracker.StateChanged` | Entity state changed |

```csharp
public MyContext() {
    SavingChanges  += SavingChangesHandler;
    SavedChanges   += SavedChangesHandler;
    SaveChangesFailed += SaveFailedHandler;
}
```

### B) Override `SaveChanges`
```csharp
public override int SaveChanges()
{
    UpdateAuditData();                       // logic BEFORE save
    int affected = base.SaveChanges();
    // logic AFTER save
    return affected;
}

private void UpdateAuditData()
{
    foreach (var e in ChangeTracker.Entries().Where(e => e.Entity is Author))
        e.Property("LastUpdated").CurrentValue = DateTime.Now;     // shadow property audit
}
```
✅ Use to set **CreatedDate / UpdatedDate / CreatedBy** for **all** entities in one place.

---

## 3️⃣ Interceptors ⭐ — inject logic into the EF pipeline

> Interceptors enable **interception, modification, or suppression** of EF Core operations — both **low-level DB operations** (executing a command) and **higher-level** ones (`SaveChanges`).

| Interceptor | Intercepts |
|-------------|-----------|
| **`IDbCommandInterceptor`** | Before/after command executes, reader disposal, **command failures** |
| **`IDbConnectionInterceptor`** | Opening/closing connections, connection failures |
| **`IDbTransactionInterceptor`** | Creating/commit/rollback, savepoints, transaction failures |
| **`ISaveChangesInterceptor`** | Before/after `SaveChanges` |

```csharp
internal class MyInterceptor : DbCommandInterceptor
{
    public override InterceptionResult<DbDataReader> ReaderExecuting(
        DbCommand command, CommandEventData eventData, InterceptionResult<DbDataReader> result)
    {
        // e.g. log or edit the command BEFORE it's sent to the DB
        return result;
    }
}

// Register
optionsBuilder.UseSqlServer(conn).AddInterceptors(new MyInterceptor());      // OnConfiguring
// or in ASP.NET Core:
builder.Services.AddDbContext<AppDbContext>(o => o.AddInterceptors(new MyInterceptor()));
```
- Override virtual methods; the base method is also called.
- Typical uses: **logging slow queries, auditing, soft-delete, tenant filters, retry hooks**.

### Events vs Override vs Interceptors
| Need | Choose |
|------|--------|
| Simple pre/post save on one context | **Events** |
| Audit fields for all entities | **Override `SaveChanges`** / `ISaveChangesInterceptor` |
| Low-level command/connection/transaction | **Interceptors** |
| Resilient connections | `options.EnableRetryOnFailure()` |

---

## 🧠 Quick recall
- `SaveChanges` = one transaction. Multiple steps → `BeginTransaction()`.
- Raw SQL runs in **its own** transaction by default.
- Audit fields → override SaveChanges / interceptor.
