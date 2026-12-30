# 🔄 Change Tracking & SaveChanges

> **One line:** DbContext keeps an **EntityEntry** for each tracked entity; on `SaveChanges()` it compares **current vs original values** and generates INSERT/UPDATE/DELETE.

---

## 1️⃣ Entity States

| State | Meaning |
|-------|---------|
| **Detached** | Not tracked by EF |
| **Unchanged** *(default after query)* | Tracked, no changes |
| **Added** | New → will INSERT |
| **Modified** | Changed → will UPDATE |
| **Deleted** | Will DELETE |

Peek at them: `Console.WriteLine(dbContext.ChangeTracker.DebugView.ShortView);`

---

## 2️⃣ The Tracking & Saving workflow ⭐

```
Query → EF creates a tracking object (EntityEntry) per entity
 ↓
You modify properties  (entity does NOT notify the context)
 ↓
SaveChanges() → calls DetectChanges()
 ↓
 1. DetectChanges: compares CURRENT vs ORIGINAL values → marks Modified
 2. Uses State enum to decide INSERT / UPDATE / DELETE
 3. Works with provider to compose SQL
 4. Executes on DB (all inside a transaction)
 5. Returns #affected rows + new PKs; updates PKs & FKs on entities
 6. Resets state info  (Added/Modified → Unchanged)  → calling SaveChanges again won't re-add
```

**Q: How does ChangeTracker learn about changes?**
A: Entities don't communicate back. `DetectChanges()` **reads the tracked entities' values** and updates the state of their EntityEntry. `SaveChanges()` calls it automatically (you can call it manually too).

```csharp
var empList = db.Employee.Where(x => x.Name == "Akshay").ToList();
foreach (var e in empList) e.Name = "newName";
db.SaveChanges();       // 3 modified entities → 3 separate UPDATE statements
```
- `SaveChanges` returns **rows affected**.
- **Always wrapped in a DB transaction.**
- After **Add + SaveChanges**: EF generates INSERT **plus** a query to fetch the generated PK.

---

## 3️⃣ `AsTracking` (default) vs `AsNoTracking`

| | Tracking (default) | `AsNoTracking()` |
|---|-------------------|------------------|
| Change tracking | ✅ Yes | ❌ No |
| Memory/CPU | Higher (**change tracking is expensive**) | ⚡ Lower |
| `SaveChanges` picks up edits | ✅ | ❌ |
| Use for | Read **+ update** | **Read-only** queries |

```csharp
var order = context.Orders.AsNoTracking().FirstOrDefault();   // returns a query, not a DbSet

// Make ALL queries no-tracking by default
optionsBuilder.UseSqlServer(conn).UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
// …then opt in when needed:
context.Authors.AsTracking().Where(...);
```
- With `AsNoTracking`, navigation data from `Include()` is still loaded, but lazy loading won't work.
- **Anonymous types aren't tracked** (but entities that are *properties* of an anonymous type **are** tracked).

---

## 4️⃣ `DbSet.Add()` vs `DbContext.Add()`

| | `dbContext.Employees.Add(e)` | `dbContext.Add(e)` |
|---|------------------------------|--------------------|
| Scope | Specific `DbSet` | **Generic** on DbContext |
| Type | Known at compile time (type-safe) | Resolved **dynamically** at runtime |
| Use | ✅ **Preferred** — clearer, explicit | Polymorphic / unknown type (`Add(Entity e)`) |

```csharp
public void AddEntity(Entity entity)         // works for Product, Customer, ...
{
    _context.Add(entity);                    // DbContext discovers the type
    _context.SaveChanges();
}
```

---

## 5️⃣ Updating — tracked vs disconnected ⭐

### ✅ Tracked entity (best practice)
```csharp
var emp = db.Employees.FirstOrDefault(x => x.Name == "Akshay");
emp.Name = "Akshay New";
db.SaveChanges();
// UPDATE tblEmployee SET Name = 'Akshay New' WHERE Id = @id      ← only changed column
```

### ⚠️ `Update(obj)` — marks **everything** Modified
```csharp
db.Employees.Update(emp);
db.SaveChanges();
// UPDATE tblEmployee SET Name = ..., Email = ... WHERE Id = @id  ← ALL columns
```
- Typical in **disconnected apps (web APIs)**: you get an object from a request, a **new DbContext** has no history → **all properties updated**.
- A tracked entity + `SaveChanges()` updates **only changed props** → **better**.
- Calling `Update()` on an entity already tracked by the same context still marks the whole object Modified.

### Related data when disconnected
```csharp
newContext.Books.Update(author.Books[0]);                       // or:
newContext.Entry(author.Books[0]).State = EntityState.Modified;
```

---

## 6️⃣ `Find` vs `FirstOrDefault`

| | `Find(id)` | `FirstOrDefault(x => …)` |
|---|-----------|--------------------------|
| Looks in | **Change tracker cache first**, then DB | **Always hits DB** |
| Speed | ⚡ Faster if already tracked | Always a query |
| Filter by | **Primary key only** | Any condition |
| Writes to cache | ✅ | ✅ (but only `Find` can **read** it) |

> `Find` can't be combined with `Include()` — use `Include(...).SingleOrDefault(...)`.

---

## 🧠 Quick recall
- Read-only → **`AsNoTracking`**.
- Update → load, change property, `SaveChanges()` (only changed columns). `Update(obj)` = all columns.
- Prefer `DbSet.Add()`; `context.Add()` for dynamic types.
- `SaveChanges()` = DetectChanges → SQL → one transaction → reset states.
