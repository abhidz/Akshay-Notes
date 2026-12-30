# 🗺️ Mapping: Value Conversions, Shadow/Indexer Properties & Inheritance

## 1️⃣ Value Conversions
Convert a property's value **before writing to** and **after reading from** the DB.

### Built-in / predefined
```csharp
entity.Property(e => e.CustomerStatus).HasConversion<string>();   // enum → "Active"/"Pending" in DB
```

### Custom converter
```csharp
public enum Status { Active, Pending }

internal class StatusConverter : ValueConverter<Status, string>
{
    public StatusConverter() : base(
        v => v.ToString(),                                                         // to DB
        v => string.IsNullOrEmpty(v) ? Status.Pending : (Status)Enum.Parse(typeof(Status), v))   // from DB (empty → Pending)
    { }
}
```

### Where to apply
| Level | How |
|-------|-----|
| **One property** — `OnModelCreating` | `modelBuilder.Entity<Customer>().Property(e => e.CustomerStatus).HasConversion(new StatusConverter());` |
| **All properties of a type** — *pre-convention* ⭐ | Override **`ConfigureConventions`**: |

```csharp
protected override void ConfigureConventions(ModelConfigurationBuilder cfg)
{
    cfg.Properties<Status>().HaveConversion<StatusConverter>();          // bulk for every Status property
    cfg.Properties<string>().HaveConversion<ShortStringConverter>();
}
```
> **Bulk conversion** = same logic for all properties of a specified type.

---

## 2️⃣ Shadow properties
Properties that **exist in the DB and change tracker, but NOT in your entity class**.
- Maintained by the EF **change tracker**.
- Use cases: audit fields (`LastUpdated`), FKs when no FK property is defined.

```csharp
modelBuilder.Entity<Author>().Property<DateTime>("LastUpdated");

// set it in SaveChanges override
entry.Property("LastUpdated").CurrentValue = DateTime.Now;
```

## 3️⃣ Indexer properties (property bags)
- Backed by an **indexer** (`this[string key]`) — class instance indexed like `arr[1]`.
- Used to implement **property bags**; map to columns, **add properties to existing entities** dynamically.
- Facilitates M:M join entities (EF's auto join table uses `Dictionary<string,object>`).

## 4️⃣ Indexes & config
```csharp
modelBuilder.Entity<Customer>().HasIndex(e => e.Name);                         // OnModelCreating
modelBuilder.Entity<Product>().Property(p => p.Name).HasMaxLength(100);
modelBuilder.Entity<Product>().Property(p => p.UnitPrice).HasColumnType("decimal(22,2)");
```
**Fluent API vs Annotations:** Fluent is **more flexible & readable** and keeps domain classes persistence-ignorant.

---

## 5️⃣ Inheritance mapping — 3 strategies

| Strategy | How stored | Pros / Cons |
|----------|-----------|-------------|
| **TPH** — Table per **Hierarchy** *(default)* | **One table** for all classes + **discriminator** column | ⚡ Simple & fast; can be **sparse** (many NULLs) |
| **TPT** — Table per **Type** | **One table per class**, joined via **foreign keys** | Normalized; slower (joins) |
| **TPC** — Table per **Concrete** type | Each concrete class has **its own full table** (base + derived columns); **no shared table / no FK** | Fast per-type queries; duplicated columns |

```csharp
public class Animal { public int Id { get; set; } public string Name { get; set; } }
public class Dog : Animal { public string Breed { get; set; } }
public class Cat : Animal { public bool IsOutdoor { get; set; } }

// TPH with discriminator
modelBuilder.Entity<Animal>()
    .HasDiscriminator<string>("AnimalType")
    .HasValue<Dog>("Dog")
    .HasValue<Cat>("Cat");

// TPC / TPT
modelBuilder.Entity<Dog>().ToTable("Dogs");
modelBuilder.Entity<Cat>().ToTable("Cats");
```
> ⭐ EF Core 7+ supports **TPC**; EF 10 continues to improve inheritance mappings.

### Base entity pattern
```csharp
public class Entity { public int Id { get; set; } }
public class Product : Entity { public string Name { get; set; } public decimal Price { get; set; } }
```

---

## 🧠 Quick recall
- Conversion per-property or **bulk via `ConfigureConventions`**.
- Shadow property = DB column not in class.
- **TPH** default (1 table + discriminator) · **TPT** (join) · **TPC** (independent tables).
