# 🧱 EF Core Basics — DbContext, DbSet & the Pipeline

> **EF Core** = Microsoft's official, **cross-platform** (Windows/macOS/Linux) data-access technology for .NET. It started as an **ORM** (Object-Relational Mapper) — you work with C# objects instead of SQL.

```
Domain classes ──(Mapping)──▶ DB Schema
EF Core SQL Server → EF Core Relational → EF Core → .NET
```
✅ Developer productivity · ✅ Coding consistency · EF Core differs from a typical ORM: it has a **mapping layer in between**.

---

## 1️⃣ What happens when you run a query

```
1. You write LINQ                      context.Authors.Where(a => a.Name == "X")
2. EF Core reads the model + provider  → works out the SQL  (query cached internally to avoid repeat work)
3. Sends SQL to database               (needs data provider + connection string)
4. Receives tabular results
5. Materializes results as objects     
6. Adds tracking details to DbContext  (keeps track of returned objects)
```

---

## 2️⃣ Core building blocks

| Concept | Role |
|---------|------|
| **`DbContext`** | **Session with the database** + transaction manager. Provides `SaveChanges()`, `Add()`, `Update()`, `Remove()`. Manages entity tracking, connections, transactions. |
| **`DbSet<T>`** | Represents a **table / collection**. `Find()`, `Add()`, `Remove()`, `ToListAsync()`… |
| **Entity** | A plain C# class mapped to a table; properties → columns |
| **`ChangeTracker`** | Manages a collection of **`EntityEntry`** objects |
| **`EntityEntry`** | **Metadata per entity**: `CurrentValues`, `OriginalValues`, `State`, the entity itself |

```
DbContext  (Database session + Transaction manager)
   ├── DbSet<Customer>   (table representation + query handler)
   ├── DbSet<Order>
   └── ChangeTracker → EntityEntry → in-memory object (reference pointer)
```

> ⚠️ Entities are **plain objects** — they don't tell the DbContext when they change. The ChangeTracker must **detect** changes → see [Change Tracking](02-Change-Tracking-and-SaveChanges.md).

---

## 3️⃣ Setup

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Customer> Customers { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Customer>().Property(c => c.Name).HasMaxLength(100);
    }
}

// Program.cs  (Scoped lifetime by default)
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

### Mapping rules
- Properties with **get/set** map to columns; **no setter** (e.g. `FullName => First + Last`) = **not mapped**.
- **Three places to configure:** `OnModelCreating` · `OnConfiguring` · `ConfigureConventions`.
- Configure via **Fluent API** (flexible, readable) or **Data Annotations** (applied at runtime).
- Domain classes **shouldn't know about persistence** → prefer Fluent API in `DbContext` (don't scatter mapping across classes).
- Nullable reference types: if `<Nullable>enable</Nullable>`, non-nullable `string Name` becomes `NOT NULL` column.

---

## 🧠 Quick recall
- `DbContext` = session + unit of work. `DbSet<T>` = table + repository.
- `DbContext` is **Scoped** (one per request).
- `EntityEntry` holds State/Current/Original values.
- Repository on top of EF? → see [Repository Debate](../DotNet/23-Repository-Pattern-Debate.md).
