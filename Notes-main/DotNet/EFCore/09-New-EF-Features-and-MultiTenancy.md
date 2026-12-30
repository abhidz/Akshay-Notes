# 🆕 New EF Core Features, Query Filters & Multi-Tenancy

## 1️⃣ Improved LINQ → SQL translation

> When you write LINQ, EF must **translate it to SQL**.
> ✅ Can translate → runs on the **DB server** (fast, uses indexes).
> ❌ Cannot translate → EF pulls rows **into memory** and evaluates in .NET (**client-side**) → slow & dangerous for big data.

Newer EF versions translate **more LINQ expressions**, reducing hidden client-side evaluation.

### `LeftJoin` / `RightJoin` in LINQ (EF Core 10)
Before: LINQ only had `Join` (INNER JOIN). **LEFT JOIN** needed the clumsy `GroupJoin + SelectMany + DefaultIfEmpty()`; **RIGHT JOIN** wasn't directly possible.

```csharp
// Old way (LEFT JOIN)
var q = from d in context.Departments
        join e in context.Employees on d.DeptId equals e.DeptId into gj
        from emp in gj.DefaultIfEmpty()
        select new { d.DeptName, EmployeeName = emp.Name };

// New way
var q = context.Departments
    .LeftJoin(context.Employees,
        d => d.DeptId,
        e => e.DeptId,
        (d, e) => new { Department = d.DeptName, Employee = e != null ? e.Name : "No Employee" });
```

---

## 2️⃣ `ExecuteUpdate` / `ExecuteDelete` (EF Core 7+) ⭐

> Update/delete **directly in the DB without loading entities**. Runs a **single SQL UPDATE/DELETE**.

**Before:** load entities (`ToList()`) → modify → `SaveChanges()` (one UPDATE per row).

```csharp
// Increase salary of all employees in DeptId = 5 by 10%
context.Employees
    .Where(e => e.DeptId == 5)
    .ExecuteUpdate(s => s.SetProperty(e => e.Salary, e => e.Salary * 1.1m));

// Multiple columns
.ExecuteUpdate(s => s
    .SetProperty(e => e.Salary,   e => e.Salary + 5000)
    .SetProperty(e => e.IsActive, e => true));

// Delete all employees with no department
context.Employees.Where(e => e.DeptId == null).ExecuteDelete();
```
⚠️ **Bypasses the change tracker** — tracked entities in memory aren't updated, interceptors/events on SaveChanges aren't fired.

---

## 3️⃣ Global / Named Query Filters

> Apply a `WHERE` automatically to **every query** of an entity — perfect for **soft delete** and **multi-tenancy**.

```csharp
// Soft delete — hide deleted rows everywhere
modelBuilder.Entity<Product>().HasQueryFilter(p => !p.IsDeleted);

// Multi-tenant
modelBuilder.Entity<Order>().HasQueryFilter(o => o.TenantId == currentTenantId);
```
- Bypass when needed: `.IgnoreQueryFilters()`.
- EF Core 10 adds **named** query filters (multiple filters per entity, selectively disabled).

---

## 4️⃣ Database Sharding & Multi-Tenant architecture

| Term | Meaning |
|------|---------|
| **Multi-tenant** | One app/schema serves multiple tenants, each with their own data |
| **Sharding** | Split a large database into smaller, manageable pieces (**shards**) — by **data range** or **specific tenant** |

### Multi-tenancy strategies
| Strategy | How | Isolation |
|----------|-----|-----------|
| **Single database** | `TenantId` column on tables + global query filter | Lowest, cheapest |
| **Schema per tenant** | Separate schema per tenant | Medium |
| **Database per tenant** | **Separate database** each (`UseSqlServer(tenantConnStr)`) | Highest, costlier |

```csharp
// Resolve tenant's connection string at runtime
builder.Services.AddScoped(sp =>
{
    var tenant = sp.GetRequiredService<ITenantProvider>();
    return new AppDbContext(tenant.ConnectionString);
});
```
Examples of sharding: separate databases/tables for different **customers** (multi-tenant) or **years**.

📖 Reference: *Multi-tenant applications with EF Core* — milanjovanovic.tech · See also [Tenancy notes](../DotNet/17-Tenancy.md) and [SQL Partitioning](../SQL/09-Partitioning.md).

---

## 🧠 Quick recall
- Prefer LINQ that **translates to SQL** — watch for client evaluation.
- `ExecuteUpdate/Delete` = bulk ops without loading.
- `HasQueryFilter` = soft delete + tenant isolation.
- Sharding = split data across DBs.
