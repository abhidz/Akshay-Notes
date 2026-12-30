# 19. SQL Server Depth: Transactions, Isolation, Concurrency: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 19)
Notes: [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md), [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and code to open for detail.

Real code in my repo for this topic: the Onboarding saga uses `IsRowVersion()` with MassTransit optimistic concurrency ([OnboardingStateMap.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMap.cs), [ServiceRegistration.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs)). The rest of the code below is illustrative C#/T-SQL, not from my repo.

---

## 1. 🔥 Two users edit the same record at the same time. What do you do and what does each approach cost?

**Say it:**
"First I ask what kind of edit it is, because that picks the tool. If the new value is calculated, like stock minus 2 or balance plus 100, I use an atomic update, `SET Stock = Stock - 2`, so there is no stale read at all. If it is a person editing a form for minutes, I use optimistic concurrency: a `rowversion` column, and the update says `WHERE Id = @id AND RowVer = @old`. If zero rows are updated, someone else changed it, and I tell the user or merge. If the operation is short and conflicts are common, like a transfer between two accounts, I use a pessimistic lock, `UPDLOCK`, inside a short transaction. The costs: atomic is cheapest but only fits arithmetic. Optimistic has no locks and scales, but the loser sees a failure and I must design that experience. Pessimistic is simple to reason about but blocks other users and can deadlock, so I keep it very short."

**Why it's true:**
- Isolation levels do not fix this. The read and the save happen minutes apart, outside any transaction.
- Last-write-wins is acceptable only when it is a deliberate business rule.
- Optimistic costs an 8-byte column and a retry or merge path. It is poor when the same row is edited constantly.
- Pessimistic during user think-time is a bug: you cannot hold a database lock for 10 minutes.
- In an API, expose the version as an ETag and require `If-Match`, so a stale client gets `412 Precondition Failed` (or 409).

```sql
-- atomic
UPDATE Products SET Stock = Stock - @qty WHERE Id = @id AND Stock >= @qty;   -- 0 rows = not enough

-- optimistic
UPDATE Cases SET Status = @s WHERE Id = @id AND RowVer = @old;               -- 0 rows = conflict

-- pessimistic (short transaction)
BEGIN TRAN;
SELECT Balance FROM Accounts WITH (UPDLOCK, ROWLOCK) WHERE Id = @id;
UPDATE Accounts SET Balance = Balance - @amt WHERE Id = @id;
COMMIT;
```

**Trap:** *"Two users edit different fields of the same row. Is that a conflict?"* → "If we write the whole row, yes, one reverts the other. If we write only changed columns, no data loss, but a business rule across columns may still break, for example editing a case that was just closed."

**More:** [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md) (sections 1 to 5). Real code: [OnboardingStateMap.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMap.cs).

---

## 2. Optimistic vs pessimistic concurrency: when is each right? How does `rowversion` and `DbUpdateConcurrencyException` work in EF Core?

**Say it:**
"Optimistic assumes conflicts are rare. No lock is held, and at save time I check that the row is still as I read it. Pessimistic assumes conflicts are likely, so it locks when reading. Web apps use optimistic by default, because a form can stay open for minutes. In SQL Server, `rowversion` is an 8-byte value that the database changes automatically on every update of the row. In EF Core I map it with `[Timestamp]` or `IsRowVersion()`. EF then adds `AND RowVer = @original` to every UPDATE and DELETE. If it affects zero rows, EF throws `DbUpdateConcurrencyException`. I catch it, and either tell the user to reload, apply a merge policy, or retry with fresh data. Pessimistic is right for short, high-contention work where retrying would be wasteful."

**Why it's true:**
- `rowversion` is unique per database, it is not a time. Do not try to read a date from it. Compare the whole byte array.
- Handling options: database wins (reload and discard), client wins (copy the database's current token into the entry and save again), or merge by field.
- Keep the retry loop small and bounded. An unbounded retry on a hot row is a livelock.
- Other providers: PostgreSQL uses `xmin`. Any database can use `[ConcurrencyCheck]` on a version int that the app increments.
- In MassTransit saga state, `ConcurrencyMode.Optimistic` uses that same `RowVersion` column to detect two messages updating one saga at the same time. The losing message is retried by the message retry policy.

```csharp
public class Case
{
    public int Id { get; set; }
    public string Status { get; set; } = "";
    [Timestamp] public byte[] RowVer { get; set; } = default!;
}

try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync(ct);
    if (dbValues is null) return Results.NotFound();        // deleted by someone else

    // Policy: tell the client. Return current values so the UI can show a diff.
    return Results.Conflict(dbValues.ToObject());
}
```

```csharp
// Fluent form, as used in the Onboarding saga map
entity.Property(x => x.RowVersion).IsRowVersion();
```

**Trap:** *"Does `rowversion` stop two people from editing at the same time?"* → "No. It does not block anyone. It only detects that the second save is based on stale data, and rejects it."

**More:** [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md) (sections 3 and 5.2). Code: [OnboardingState.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingState.cs), [OnboardingStateMap.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/OnboardingStateMap.cs), [ServiceRegistration.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs) (`ConcurrencyMode.Optimistic`).

---

## 3. Read Committed vs Snapshot vs Read Committed Snapshot: what anomalies does each allow?

**Say it:**
"Default Read Committed uses locks. It prevents dirty reads, but allows non-repeatable reads and phantoms, and readers can block writers. Read Committed Snapshot, RCSI, is a database option that changes the same level to use row versions from tempdb. Each statement sees data as of the statement start, so readers do not block writers, and no code change is needed. It still allows non-repeatable reads and phantoms between two statements. Snapshot isolation is opt-in per transaction. The whole transaction sees one consistent point in time, so it prevents non-repeatable reads and phantoms for reads, but two transactions updating the same row cause an update conflict, error 3960, and the code must retry. Snapshot is not the same as serializable: it still allows write skew."

**Why it's true:**
- Cost of row versioning: tempdb version store, 14 extra bytes per row, and a long-running transaction stops version cleanup, so tempdb can grow.
- RCSI changes behaviour: a query that used to wait for a writer now returns the old committed value. Code that relied on blocking as a queue or lock can break.
- Write skew: two doctors both see two on call, both go off call, none remain. Snapshot allows it, Serializable does not.
- Enable: `ALTER DATABASE X SET READ_COMMITTED_SNAPSHOT ON` (needs exclusive access to flip), `ALLOW_SNAPSHOT_ISOLATION ON` for full snapshot. Azure SQL Database has RCSI on by default.

| Level | Dirty | Non-repeatable | Phantom | Notes |
|---|---|---|---|---|
| Read Committed (locks) | No | Yes | Yes | readers block writers |
| RCSI | No | Yes | Yes | statement-level snapshot, no blocking |
| Snapshot | No | No | No (for reads) | transaction-level, update conflict, write skew possible |
| Serializable | No | No | No | range locks, heavy blocking |

```csharp
await using var tx = await db.Database.BeginTransactionAsync(IsolationLevel.Snapshot, ct);
```

**Trap:** *"Is RCSI the same as Snapshot?"* → "No. RCSI is per statement and replaces Read Committed. Snapshot is per transaction and must be requested."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 2).

---

## 4. 🔥 You see deadlocks in production. How do you find the cause and fix it?

**Say it:**
"A deadlock is two transactions each holding a lock the other needs. SQL Server detects the cycle, kills the cheaper one as the victim with error 1205, and rolls it back. To find the cause I need the deadlock graph. The built-in `system_health` Extended Events session already captures `xml_deadlock_report`, so I read that, or use Query Store and the app logs for the 1205 errors. The graph shows both statements, the resources, and the lock modes. Most of the time it is one of three things: two code paths touching the same rows in opposite order, a missing index so a statement scans and locks too much, or readers taking shared locks against writers. The fixes are consistent lock order everywhere, shorter transactions, the right index, RCSI for read-write deadlocks, and a bounded retry in the app for 1205, only when the operation is safe to repeat."

**Why it's true:**
- Victim choice: the transaction with the lowest rollback cost, or `SET DEADLOCK_PRIORITY`.
- Deadlocks cannot be removed fully. They must be reduced and handled.
- Retry must restart the whole unit of work, including re-reading data. It must be idempotent, or the whole transaction rolled back so nothing is half done.
- Lock escalation and key-lookup patterns also cause deadlocks: a reader that seeks the nonclustered index then locks the clustered row, while a writer locks the clustered row then the index. A covering index removes it.
- Never "fix" it with `NOLOCK` or by raising the lock timeout.

```sql
-- find recent deadlock graphs from system_health
SELECT x.value('(@timestamp)[1]', 'datetime2') AS at_utc, x.query('.') AS graph
FROM (SELECT CAST(target_data AS xml) AS t
      FROM sys.dm_xe_session_targets st
      JOIN sys.dm_xe_sessions s ON s.address = st.event_session_address
      WHERE s.name = 'system_health' AND st.target_name = 'ring_buffer') d
CROSS APPLY t.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') n(x);
```

```csharp
// Same order for every transfer: lock lower id first
var (first, second) = fromId < toId ? (fromId, toId) : (toId, fromId);

// Bounded retry on 1205
for (var attempt = 1; ; attempt++)
{
    try { await TransferAsync(from, to, amount, ct); return; }
    catch (SqlException ex) when (ex.Number == 1205 && attempt < 3)
    {
        await Task.Delay(Random.Shared.Next(20, 80) * attempt, ct);   // jitter
    }
}
```

**Trap:** *"Why not just retry forever on 1205?"* → "A systematic deadlock will keep happening and add load. Bounded retry with jitter buys time, the real fix is the lock order or index."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 3). Same idea of bounded retry with jitter in HTTP: [32_Backoff-And-Jitter](../../08_HTTP-Resilience/32_Backoff-And-Jitter.md).

---

## 5. Readers block writers in your app. What are your options?

**Say it:**
"First I confirm it is really blocking, not slow queries, using `sys.dm_exec_requests` and the blocking session. Under default Read Committed, readers take shared locks, so a long report blocks updates. My options in order: make the reader cheaper, so it holds locks for a shorter time, with a proper index and a narrower query. Enable RCSI, so readers use row versions and do not block, which is the standard fix and needs no code change. Use snapshot isolation for a report that needs a consistent view. Move heavy reads to a read replica or a reporting copy. And shorten write transactions. I do not use `NOLOCK` to solve it, because it trades blocking for wrong data."

**Why it's true:**
- RCSI costs tempdb space and I/O for the version store. Size and monitor tempdb, and watch long-running open transactions.
- Under RCSI, writers still block writers. Only read-write blocking goes away.
- A read replica has replication lag, so it is not for read-your-own-writes screens.
- Lock escalation (5,000+ locks on one statement, roughly) can turn row locks into a table lock. Fix the query or batch the update.
- Measure with wait stats: `LCK_M_S`, `LCK_M_U`, `LCK_M_X`.

```sql
ALTER DATABASE Shop SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;  -- needs a maintenance window
```

**Trap:** *"After RCSI a job that polled for 'pending' rows started double-processing. Why?"* → "It used to block on rows being processed. Now it reads the old committed value. Such queue-like tables need `UPDLOCK, READPAST` or an atomic claim update."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 2, Snapshot / RCSI trade-offs). Replication: [4_Database-Replication](../../02_Database/4_Database-Replication.md).

---

## 6. Explain a lost update with a real example from a banking or inventory flow.

**Say it:**
"A lost update is when two transactions read the same value, both compute a new value from it, and the second write silently overwrites the first. Inventory: stock is 10. Request A reads 10, request B reads 10. A sells 3 and writes 7. B sells 2 and writes 8, because it calculated 10 minus 2 from its stale read. The truth is 5, the database says 8, and no error was raised. Banking is the same with a balance: two deposits read 1000, one writes 1100, the other 1050. Each transaction was individually correct and committed, which is why it is hard to see. The cure is to not compute from a stale read: do the arithmetic in the database, `Stock = Stock - 2`, or detect staleness with `rowversion`."

**Why it's true:**
- It happens even at Read Committed. The shared lock is released right after the read, so nothing protects the gap before the write.
- Whole-row writes from `db.Update(dto)` make it worse. They overwrite columns the user never touched.
- Repeatable Read or Serializable would turn it into a deadlock or block, not a clean fix. Snapshot would make one fail with an update conflict.
- Sneaky variant: read-modify-write in application code, such as `account.Balance += x; Save()` on two app instances.

```csharp
// BUG: read-modify-write
var p = await db.Products.FindAsync(id);
p.Stock -= qty;                       // based on a read that may be stale
await db.SaveChangesAsync();

// FIX: atomic in the database
var rows = await db.Products
    .Where(x => x.Id == id && x.Stock >= qty)
    .ExecuteUpdateAsync(s => s.SetProperty(x => x.Stock, x => x.Stock - qty), ct);
```

**Trap:** *"Does wrapping it in a transaction fix it?"* → "No. A plain transaction at Read Committed still lets both read 10. I need an atomic statement, a version check, or a lock held across read and write."

**More:** [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md) (section 1, examples 1 and 2).

---

## 7. How do you decrement stock safely when 1,000 people buy the last item?

**Say it:**
"One conditional atomic update in the database: `UPDATE Products SET Stock = Stock - 1 WHERE Id = @id AND Stock >= 1`. If it affects one row, that buyer got the item. If zero rows, sold out. SQL Server takes an update lock on that row, so the 1,000 requests are serialised on that one row, and exactly one wins. No read first, so no oversell and no stale value. Keep the transaction tiny, so the lock is held for microseconds. If one hot row becomes the bottleneck, I put a queue in front and process purchases in order, or reserve stock with an expiry, or split the stock into a few buckets. For a flash sale I also rate limit and show the sold-out state from cache, so most of the 1,000 never reach the database."

**Why it's true:**
- A check-then-update (`if (stock > 0) stock--`) in C# oversells, even inside a transaction at the default level.
- A single hot row means throughput is bounded by commit latency, roughly hundreds to a few thousand updates per second for a row, depending on hardware (*verify* by load test). That is why queueing or bucketing helps.
- Reservation pattern: `Reserved = Reserved + 1` on add to cart, with a TTL job releasing it. Payment confirms. This avoids selling what is in an abandoned cart, at the cost of complexity.
- Add a `CHECK (Stock >= 0)` constraint as a safety net. A bug then fails loudly instead of selling negative stock.
- If the order and stock are in different services, use a saga with a compensating release, not a distributed transaction.

```csharp
var rows = await db.Products
    .Where(p => p.Id == id && p.Stock >= qty)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Stock, p => p.Stock - qty), ct);

if (rows == 0) return Results.Conflict("Sold out");
```

```sql
ALTER TABLE Products ADD CONSTRAINT CK_Products_Stock CHECK (Stock >= 0);
```

**Trap:** *"Can I use rowversion here instead?"* → "I can, but with 1,000 buyers 999 fail and retry, which is a retry storm on one row. The atomic update lets the database queue them instead."

**More:** [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md) (sections 4 and 5.1). Saga alternative: [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md).

---

## 8. 🧠 What does `NOLOCK` really do and why do seniors object to it?

**Say it:**
"`NOLOCK` is the same as `READ UNCOMMITTED` for that table. The query takes no shared locks and ignores other transactions' exclusive locks. People think it is just 'faster reads', but it means I can read dirty data that is later rolled back. It can also read the same row twice or skip rows entirely, because while it scans in allocation order, a page split can move rows under it. So a report can show wrong totals with no error. It can even fail with an error that data moved. Seniors object because it hides a blocking problem by giving up correctness. The right fix is RCSI or snapshot, which also avoids blocking but returns only committed data. I accept it only for rough, throw-away counts, like an approximate row count in an admin screen."

**Why it's true:**
- Dirty reads, duplicate rows, missing rows, and phantom data are all documented behaviours of read uncommitted scans.
- `NOLOCK` still takes a schema stability lock (`Sch-S`), so it can be blocked by DDL.
- Money, inventory, anything feeding a decision: never.
- ORM code that adds `NOLOCK` everywhere is a code smell, it usually means the real blocking cause was never found.
- Using it at database level through `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` has the same effect.

```sql
-- what people write
SELECT SUM(Total) FROM Orders WITH (NOLOCK);
-- what I enable instead
ALTER DATABASE Shop SET READ_COMMITTED_SNAPSHOT ON;
```

**Trap:** *"But we have used it for years without issues."* → "The errors are silent and rare, so nobody notices. The wrong total might have been in a report that somebody used."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 2, "Dirty read").

---

## 9. How long should a transaction be and what do you never do inside one (HTTP calls, user input)?

**Say it:**
"As short as possible: milliseconds, not seconds. A transaction holds locks and, under row versioning, keeps the version store from being cleaned. The longer it lives, the more blocking, deadlocks and log growth. So inside a transaction I only do database work on already-prepared data. I never make an HTTP call, publish to a broker directly, send an email, wait for user input, or call something slow, because I cannot roll those back, and a slow downstream would hold my locks hostage. I do the reads and validation first, then open the transaction, write, and commit. For side effects I use the outbox pattern: write the message row in the same transaction, and a relay publishes it after commit."

**Why it's true:**
- External calls inside a transaction also make the timeout of one service become lock time of another. It is a cascade path.
- If the HTTP call succeeds and the commit fails, the outside world has changed but the database has not. The inverse failure needs the outbox or a saga.
- Batch big updates, for example 1,000 to 5,000 rows per transaction, to avoid lock escalation and huge log records.
- Set `CommandTimeout`, and in EF Core use an execution strategy carefully: with `EnableRetryOnFailure`, user-started transactions must be wrapped in `strategy.ExecuteAsync`, so the whole unit retries.
- Watch for long open transactions: `sys.dm_tran_active_transactions`, and `DBCC OPENTRAN`.
- In my Onboarding saga the state change and outgoing messages commit together through the MassTransit EF outbox.

```csharp
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await using var tx = await db.Database.BeginTransactionAsync(ct);
    // DB work only
    db.Outbox.Add(new OutboxMessage(evt));   // side effect recorded, sent after commit
    await db.SaveChangesAsync(ct);
    await tx.CommitAsync(ct);
});
```

**Trap:** *"EF `SaveChanges` already wraps in a transaction. Do I need my own?"* → "Only when I need several `SaveChanges` calls or raw SQL to be atomic. One `SaveChanges` is already one transaction."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (deadlock fix 2), [14_2PC-vs-Saga](../../07_Messaging/14_2PC-vs-Saga.md). Code: [ServiceRegistration.cs](../../../../Onboarding/EC.OnboardingService/EC.OnboardingService/ServiceRegistration.cs) (EF outbox), [UnitOfWork.cs](../../../../CoreApplication/EC.Persistance/UnitOfWork.cs).

---

## 10. Phantom read vs non-repeatable read: show me with two sessions.

**Say it:**
"A non-repeatable read is the same row giving a different value when I read it twice in one transaction. A phantom is the same query returning a different set of rows, because another transaction inserted or deleted rows that match my filter. Session 1 starts a transaction and reads order 1, total 100. Session 2 updates order 1 to 200 and commits. Session 1 reads order 1 again and sees 200. That is non-repeatable. For a phantom, session 1 counts orders for customer 7 and gets 5. Session 2 inserts a new order for customer 7 and commits. Session 1 counts again and gets 6. Repeatable Read stops the first, because it holds shared locks on rows read, but not the second, since the new row was not locked. Serializable takes range locks and stops both. Snapshot avoids both by reading from one version of the data."

**Why it's true:**
- Locks on existing rows cannot protect rows that do not exist yet. That is why phantoms need range locks (key-range locks).
- Serializable cost: heavy blocking and deadlocks. Use it only for small critical sections, or enforce the rule another way, such as a unique constraint.
- Often the right answer to a phantom-based business rule ("only one active booking per room") is a unique filtered index, not a higher isolation level.

```sql
-- Session 1
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN TRAN;
SELECT Total FROM Orders WHERE Id = 1;                          -- 100
SELECT COUNT(*) FROM Orders WHERE CustomerId = 7;               -- 5

-- Session 2 (while session 1 is open)
UPDATE Orders SET Total = 200 WHERE Id = 1;                      -- commits
INSERT Orders (CustomerId, Total) VALUES (7, 10);                -- commits

-- Session 1 again
SELECT Total FROM Orders WHERE Id = 1;                          -- 200  non-repeatable
SELECT COUNT(*) FROM Orders WHERE CustomerId = 7;               -- 6    phantom
COMMIT;
```

```sql
-- enforce the rule without Serializable
CREATE UNIQUE INDEX UX_Booking_Active ON Bookings(RoomId) WHERE IsActive = 1;
```

**Trap:** *"Does Repeatable Read prevent phantoms in SQL Server?"* → "No. It locks the rows already read, not the gaps. Serializable does."

**More:** [4_Isolation-Levels-And-Deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md) (section 2, "The 3 anomalies").

---

### Quick recall
Pick the tool by edit type: atomic update for calculated values, `rowversion` for form edits, `UPDLOCK` for short high-conflict work. EF adds the version to the WHERE, zero rows means `DbUpdateConcurrencyException`. RCSI is statement level, Snapshot is transaction level with update conflicts and write skew. Deadlocks: read the `system_health` graph, fix lock order, indexes, short transactions, bounded retry on 1205. Readers blocking writers: RCSI, not `NOLOCK`. Lost update is a stale read-modify-write. Last item: conditional atomic `UPDATE ... WHERE Stock >= 1`. `NOLOCK` allows dirty, duplicate and missing rows. Keep transactions short, no HTTP or user input inside, use the outbox. Non-repeatable is a changed row, phantom is a changed set, Serializable stops both.

Next: Topic 20, EF Core, Pagination, Multi-Tenancy.
