# 🛠️ Raw SQL, Stored Procedures & Views in EF Core

> **Rule of thumb:**
> **Query data** → `FromSqlRaw` / `FromSqlInterpolated`
> **Execute commands** (no result) → `ExecuteSqlRaw` / `ExecuteSqlInterpolated`

---

## 1️⃣ Query methods

| Method | Use | Parameters |
|--------|-----|-----------|
| **`FromSqlRaw`** | Raw SQL → entities; you handle parameters | `{0}`, `{1}` placeholders or `SqlParameter` |
| **`FromSqlInterpolated`** ⭐ | Same, with **C# interpolated string** → auto-parameterized | `$"... {value}"` |

```csharp
// Safe — {0} is turned into a parameter
var a = _context.Authors.FromSqlRaw("SELECT * FROM Products WHERE Price > {0}", 100).ToList();

// Safe — interpolation is converted to parameters (best!)
var b = _context.Products.FromSqlInterpolated($"SELECT * FROM Products WHERE Price > {minPrice}").ToList();

// Stored procedure that returns rows
var c = _context.Authors
    .FromSqlRaw("AuthorsPublishedinYearRange {0}, {1}", 1999, 2050).ToList();

var d = _context.Authors
    .FromSqlInterpolated($"AuthorsPublishedinYearRange {start}, {end}").ToList();
```

### Rules & limits
- Must return data for **all properties** of the entity type; column names must match mapped names.
- Only for **entities / keyless entities known by DbContext** (not arbitrary types).
- Result is an **`IQueryable`** → you can still chain `Include`, `AsNoTracking`, `Where`, `OrderBy`…
  *(composing on top of an SP isn't possible; on plain SELECT it wraps as subquery)*
- ❌ `Find()` and other `DbSet` methods don't work on raw SQL.
- Query **can't contain related data** itself — add `.Include()` afterwards.
- No compile-time checks / IntelliSense for SQL strings.
- Loses nothing on tracking — returned entities **are tracked** (unless `AsNoTracking`).

---

## 2️⃣ 🚨 Safe vs UNSAFE (SQL injection)

```csharp
// ❌ UNSAFE — concatenation
.FromSqlRaw("SELECT * FROM authors WHERE lastname LIKE '" + lastnameStart + "%'")

// ❌ UNSAFE — interpolated string stored in a variable, then passed as plain string
string sql = $"SELECT * FROM authors WHERE lastname LIKE '{lastnameStart}%'";
_context.Authors.FromSqlRaw(sql)

// ❌ STILL UNSAFE — FromSqlRaw with an interpolated string literal
.FromSqlRaw($"SELECT * FROM authors WHERE lastname LIKE '{lastnameStart}%'")

// ✅ SAFE — FromSqlInterpolated with the interpolated string directly
.FromSqlInterpolated($"SELECT * FROM authors WHERE lastname LIKE '{lastnameStart}%'")

// ✅ SAFE — FromSqlRaw with format placeholders + args
.FromSqlRaw("SELECT * FROM authors WHERE lastname LIKE {0}", lastnameStart + "%")
```

> 🧠 **Never** embed values directly into the SQL string. All concatenated queries are unsafe.
> `FromSqlInterpolated` **won't accept a plain `string`** variable — it needs the interpolated string itself.
> Use `.TagWith("...")` to label queries in logs.

**Also:** *All* EF-generated INSERT/UPDATE/DELETE are **parameterized**. And LINQ is safe because values become parameters — but use **variables**, not hard-coded literals:
```csharp
var name = "Josie";
.Where(a => a.FirstName == name)    // → WHERE FirstName = @p0   ✅ parameterized
.Where(a => a.FirstName == "Josie") // literal inline
```

---

## 3️⃣ Executing commands (no result)

```csharp
int rows = await _context.Database
    .ExecuteSqlRawAsync("UPDATE Products SET Price = 10 WHERE Price > 50");     // returns rows affected

await _context.Database.ExecuteSqlInterpolatedAsync($"DELETE FROM Books WHERE BookId = {id}");

await _context.Database.ExecuteSqlRawAsync("EXEC UpdateProductPrice @ProductId, @Price",
    new SqlParameter("@ProductId", productId), new SqlParameter("@Price", price));
```
- Best for: INSERT / UPDATE / DELETE, SPs without result sets.
- **No return value** other than rows affected; can't fetch data.
- ⚠️ By default raw SQL methods run in **their own transaction** — not part of `SaveChanges` unless you start one ([Transactions](07-Transactions-and-Interceptors.md)).

---

## 4️⃣ Stored procedures returning DTOs (not an entity)

```csharp
public class EmployeeDto { public int Id { get; set; } public decimal Salary { get; set; } }

// Register as keyless
modelBuilder.Entity<EmployeeDto>().HasNoKey();      // and add DbSet<EmployeeDto> OR use Set<T>

var result = context.Set<EmployeeDto>()
    .FromSqlRaw("EXEC GetEmployeesByDept @DeptId = {0}", 1)
    .ToList();
```

### SP with OUTPUT parameter
```csharp
var count = new SqlParameter { ParameterName = "CustomerOrderCount",
                               SqlDbType = SqlDbType.Int, Direction = ParameterDirection.Output };

var orders = _dbContext.CustomerOrders
    .FromSqlInterpolated($@"GetOrdersByCustomerId @customerId = {id}, @customerOrderCount = {count} OUTPUT")
    .ToList();

var total = count.Value;    // read AFTER enumerating
```

---

## 5️⃣ Views (keyless entities)

```csharp
public class MyView { public int Id { get; set; } public string Name { get; set; } }

public DbSet<MyView> MyViews { get; set; }

protected override void OnModelCreating(ModelBuilder mb)
{
    mb.Entity<MyView>()
      .HasNoKey()                 // views usually don't have PKs
      .ToView("MyViewName");      // map entity → SQL view
}

var data = context.MyViews.ToList();        // loads from view
```
Works great with LINQ `GroupBy`, `Sum`, etc. on top of the view.

---

## 6️⃣ Table-valued functions (TVF)
- Return a **table** (inline = like a parameterized view; multi-line = defined structure).
- Can be called **inside queries**, but can't modify DB state.
- Map with `modelBuilder.HasDbFunction(...)` or `FromSql`.

---

## 🧠 Quick recall
| Need | Use |
|------|-----|
| Query → entities | `FromSqlInterpolated` ⭐ |
| Non-query | `ExecuteSqlInterpolated` |
| SP result ≠ entity | Keyless DTO + `Set<T>()` |
| View | Keyless entity + `ToView()` |
| Never | String concatenation |
