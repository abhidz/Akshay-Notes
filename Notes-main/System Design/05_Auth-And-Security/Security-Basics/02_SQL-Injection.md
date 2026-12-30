# 2. SQL Injection

An attacker puts SQL into an input and your app runs it as part of the query.

## Bad

```csharp
var sql = $"SELECT * FROM Cases WHERE Title = '{title}'";
var cases = await _db.Cases.FromSqlRaw(sql).ToListAsync();
```

Input `' OR 1=1 --` makes the SQL `... WHERE Title = '' OR 1=1 --'`, which returns every row. `'; DROP TABLE Cases; --` can delete data.

## Fix: parameterised queries

```csharp
// 1. EF Core LINQ (automatic)
var cases = await _db.Cases.Where(c => c.Title == title).ToListAsync();

// 2. Raw SQL with FromSqlInterpolated (becomes a parameter)
var cases = await _db.Cases
    .FromSqlInterpolated($"SELECT * FROM Cases WHERE Title = {title}")
    .ToListAsync();

// 3. Dapper / ADO.NET
var cases = await conn.QueryAsync<Case>(
    "SELECT * FROM Cases WHERE Title = @title", new { title });
```

## Watch out

- `FromSqlRaw` with `$"..."` is dangerous: the string is built before EF sees it.
- Parameters work for values, not table or column names. Allow-list dynamic sort columns.
- Use a least-privilege DB login. If the app cannot `DROP TABLE`, the worst case is smaller.

**Interview line:** "I always use parameterised queries; string-concatenated SQL is a code-review red flag."
