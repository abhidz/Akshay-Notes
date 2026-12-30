# Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion

Concept note (theory + interview prep). Follows [4_Isolation-Levels-And-Deadlocks.md](4_Isolation-Levels-And-Deadlocks.md).

---

## 1. Problem: Lost Update

> Two users read the same row, both edit it, and the second save overwrites the first without any error.

### Is every overwrite a problem?

| Case | Problem? |
|---|---|
| B knowingly overwrites the same field ("last write wins") | No, normal behavior |
| Different fields, app writes the **whole row** | Yes, B's stale values revert A's change |
| Different fields, app writes **only changed columns** | No data loss, but a business rule may still break |
| B's new value is **calculated from what B read** | **Yes, the real problem** |

Whole-row writes happen with `db.Cases.Update(dto)` (EF marks all columns modified) or a repository `Save(entity)`. EF `SaveChanges()` on a tracked entity updates only changed columns.

### Example 1: calculated value (stock)

```
Stock = 10
A reads 10, B reads 10
A sells 3 → writes 7
B sells 2 → writes 8      (computed 10 - 2 from stale read)
True stock = 5, DB says 8
```

### Example 2: business rule across columns (case management)

```
Priya closes the case (Status = Closed).
Amit's form still says Open → he reassigns it to Sneha (only AssignedTo written).
Result: closed case assigned to a new person. Amit should have been told it was closed.
```

### Test
Is B's new value calculated from what B read, or does it depend on other fields? Yes → conflict detection matters.

### Why isolation levels don't help
Isolation levels protect reads **inside one transaction**. Here the reads happened minutes apart, and each `UPDATE` transaction was short. The gap between read and save is outside any transaction.

## 2. Two Approaches

| | Pessimistic | Optimistic |
|---|---|---|
| Idea | Lock the row when reading | No lock, check at save time whether the row changed |
| Locks held | Yes (blocking, deadlocks) | No |
| Scales | Poorly | Well |
| Cost | Waiting | A failed save + retry/reload |

Web apps use **optimistic**: a user may keep a form open for 10 minutes, and a DB lock cannot be held that long.

## 3. rowversion (Optimistic Concurrency)

Every row has a version that SQL Server changes **automatically** on each update. Save only if the version is still the one you read.

```sql
CREATE TABLE Orders (
    Id BIGINT PRIMARY KEY,
    Total DECIMAL(18,2),
    RowVer ROWVERSION
);
```

```
A reads: Total=100, RowVer=5
B reads: Total=100, RowVer=5

A saves: UPDATE ... SET Total=150 WHERE Id=1 AND RowVer=5   → 1 row updated, RowVer = 6
B saves: UPDATE ... SET Total=120 WHERE Id=1 AND RowVer=5   → 0 rows updated (RowVer is 6)
```

B sees "0 rows updated", so it knows someone else changed the row: show "modified by someone else, please reload".

### EF Core

```csharp
public class Order
{
    public long Id { get; set; }
    public decimal Total { get; set; }

    [Timestamp]
    public byte[] RowVer { get; set; }   // EF adds "AND RowVer = @old" to every UPDATE
}
```

0 rows updated → EF throws `DbUpdateConcurrencyException`. Catch it → tell the user, or reload and retry.

### Trade-offs
- No locks, scales well.
- One extra 8-byte column per row.
- The loser must handle the conflict.
- Good when conflicts are rare. If the same row is edited constantly, many failures → use another approach.

## 4. rowversion Is Not the Only Solution

| Solution | How | Best for |
|---|---|---|
| **Atomic update** | `UPDATE ... SET Stock = Stock - 2 WHERE Id = 1` | Counters, stock, balances. No stale read. Simplest. |
| **rowversion (optimistic)** | `WHERE RowVer = @old`, 0 rows → reject/retry | User edits via forms, long read-to-save gap |
| **Pessimistic lock** | `SELECT ... WITH (UPDLOCK)` in a short transaction | Short read-then-update, high contention (e.g. transfer) |
| **Snapshot isolation** | DB detects update conflict, fails one transaction | Already using snapshot and can retry |

How to choose:
- Calculated value (stock, balance) → atomic update first.
- User edits a record over minutes → `rowversion`.
- Short transaction, many conflicts → pessimistic lock.

## 5. How to Prevent It: SQL Server + EF Core

### 5.1 Atomic update (SQL Server) / `ExecuteUpdateAsync` (EF Core 7+)

```sql
UPDATE Products SET Stock = Stock - 2 WHERE Id = 1 AND Stock >= 2
```

```csharp
var rows = await db.Products
    .Where(p => p.Id == id && p.Stock >= qty)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - qty));
// rows == 0 → not enough stock
```

No read first → no stale data. Returns rows affected.

### 5.2 rowversion (optimistic)

SQL Server: `RowVer ROWVERSION` column, `UPDATE ... WHERE Id = 1 AND RowVer = @old`, 0 rows → conflict.

EF Core:

```csharp
// Attribute
[Timestamp] public byte[] RowVer { get; set; }

// or Fluent API (OnModelCreating)
modelBuilder.Entity<Order>().Property(o => o.RowVer).IsRowVersion();

try { await db.SaveChangesAsync(); }
catch (DbUpdateConcurrencyException) { /* tell user to reload, or retry */ }
```

- `rowversion` is SQL Server only. PostgreSQL: use `xmin` as the concurrency token. Any DB: `[ConcurrencyCheck]` on a column like `Version` (int you increment) or `UpdatedAt`.
- Not on by default. Many apps never add it (conflicts are rare or nobody notices), so it is "used only where it matters": banking, inventory, orders, shared-record editing (CRM, case management).

### 5.3 Pessimistic lock: `UPDLOCK`

EF Core has no built-in lock hint, so use raw SQL inside a transaction:

```csharp
await using var tx = await db.Database.BeginTransactionAsync();

var account = await db.Accounts
    .FromSqlInterpolated($"SELECT * FROM Accounts WITH (UPDLOCK) WHERE Id = {id}")
    .SingleAsync();

account.Balance -= amount;
await db.SaveChangesAsync();
await tx.CommitAsync();
```

Row stays locked until commit, others wait. Keep the transaction short. Watch lock order (see deadlocks in note 4).

### 5.4 Snapshot isolation

```csharp
await using var tx = await db.Database.BeginTransactionAsync(IsolationLevel.Snapshot);
// ... work ...
await db.SaveChangesAsync();
await tx.CommitAsync();
```

Needs `ALLOW_SNAPSHOT_ISOLATION ON`. If another transaction changed the same row, SQL Server throws update-conflict error 3960 → retry.

### 5.5 Which is best?

No single best, but a default per viewpoint:

| Viewpoint | Default |
|---|---|
| **EF Core** | `[Timestamp]` rowversion for entity edits (one attribute, EF does the check). `ExecuteUpdateAsync` for counters/stock/balances. |
| **SQL Server** | Atomic `UPDATE ... SET x = x - n`: one statement, shortest lock time, no stale-read window. Then rowversion for record edits. `UPDLOCK` / snapshot for special cases. |

| Situation | Best choice |
|---|---|
| Stock, balance, counter | Atomic update (`ExecuteUpdateAsync`) |
| Editing a record (forms, admin screens) | `[Timestamp]` rowversion |
| Short, high-conflict, multi-row (transfer) | `UPDLOCK` in a short transaction |
| Already on snapshot | Snapshot transaction + retry on conflict |

Interview answer: "Atomic update for calculated values, `rowversion` for record edits."

*(To dig deeper later: handling `DbUpdateConcurrencyException` with client-wins / database-wins / merge, retry policies, `UPDLOCK` + `ROWLOCK` + `HOLDLOCK` hint differences.)*

## 6. Interview One-Liners

- Lost update = second save overwrites the first because it was based on stale data.
- Isolation levels don't fix it, since the read-to-save gap is outside a transaction.
- Atomic update first for calculated values (`Stock = Stock - 2`).
- `rowversion` + `[Timestamp]` for optimistic concurrency. 0 rows updated → `DbUpdateConcurrencyException`.
- Pessimistic (`UPDLOCK`) only for short, high-contention operations.
