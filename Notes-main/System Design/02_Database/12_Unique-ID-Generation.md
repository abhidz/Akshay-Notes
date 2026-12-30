# Unique ID Generation

Concept note (theory + interview prep). Follows [11_SQL-vs-NoSQL.md](11_SQL-vs-NoSQL.md).
Related: [1_Clustered-vs-NonClustered-Index.md](1_Clustered-vs-NonClustered-Index.md) (GUIDs and page splits).

---

## 1. Problem

Every row needs an ID that is never repeated.

```sql
Id BIGINT IDENTITY(1,1)    -- 1, 2, 3 ... one counter in one DB
```

Fine with **one database**. It breaks with **many databases / writers**, each with its own counter:

```
DB 1: 1, 2, 3 ...
DB 2: 1, 2, 3 ...     ← same IDs again
DB 3: 1, 2, 3 ...
```

Other problems with plain auto-increment:
- **Guessable** (`/orders/101`, `/orders/102`): the IDOR issue.
- **Bottleneck:** one counter, every insert depends on one server.
- **ID needed before the insert** (e.g. to put in an event first).

### What we want from a good ID

| Property | Meaning |
|---|---|
| Unique | Never repeated, even across servers |
| No coordination | Any server generates it without asking a central one |
| Sortable (roughly by time) | New IDs are bigger → inserts append (no page splits) |
| Small | 8 bytes if possible |

## 2. Getting the ID before the insert

With `IDENTITY` the ID exists only **after** `SaveChanges()`. Options:

```csharp
// 1. Generate in the app (GUID / UUID v7): known immediately
var order = new Order { Id = Guid.CreateVersion7() };
await bus.Publish(new OrderCreated(order.Id));
db.Orders.Add(order);
await db.SaveChangesAsync();

// 2. SQL Server SEQUENCE: fetch the next number first
//    CREATE SEQUENCE OrderSeq START WITH 1 INCREMENT BY 1;
var id = await db.Database.SqlQuery<long>($"SELECT NEXT VALUE FOR OrderSeq").SingleAsync();

// 3. EF Core HiLo: EF takes a block of IDs (e.g. 100) from a sequence and hands them out in memory
modelBuilder.Entity<Order>().Property(o => o.Id).UseHiLo("OrderHiLo");
```

## 3. UUID / GUID

128-bit, generated anywhere with no coordination. Collisions practically impossible.

**v4: fully random**
```csharp
var id = Guid.NewGuid();
```
- Unique, no coordination.
- Random order → as clustered key causes page splits and fragmentation.
- 16 bytes (double a `bigint`).

**v7: time-ordered** (first part is a timestamp, rest random)
```csharp
var id = Guid.CreateVersion7();   // .NET 9+
```
- Unique **and sortable**, inserts append, good clustered key.
- Slightly predictable (rough creation time).

| | v4 | v7 |
|---|---|---|
| Unique without coordination | Yes | Yes |
| Sorted by time | No | Yes |
| Index friendly | No | Yes |

## 4. Snowflake ID (Twitter)

Not related to Snowflake the data-warehouse company (same name only). Named after snowflakes: no two alike.

ID = **current time + which server made it + counter**, packed into one 64-bit `long`:

```
| 41 bits: timestamp (ms) | 10 bits: machine ID | 12 bits: sequence |
```

Why it never collides:
- Different time → different ID.
- Same time, different server → different ID.
- Same time and same server → the counter differs (up to 4,096 per ms).

Like a receipt number: `date + shop number + bill number`.

```csharp
public class Snowflake
{
    const long Epoch = 1700000000000L;     // custom start date
    readonly long _machineId;              // 0..1023, assigned per instance
    long _lastTs = -1, _seq = 0;
    readonly object _lock = new();

    public Snowflake(long machineId) => _machineId = machineId;

    public long NextId()
    {
        lock (_lock)
        {
            var ts = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
            if (ts == _lastTs) _seq = (_seq + 1) & 4095;   // same ms → bump sequence
            else _seq = 0;
            // if _seq wrapped to 0 within the same ms, wait for the next ms
            _lastTs = ts;
            return ((ts - Epoch) << 22) | (_machineId << 12) | _seq;
        }
    }
}
```

Pros: small (8 bytes), time-sorted, no coordination at runtime.
Cons: you must assign **unique machine IDs**, and it depends on the **clock**.

Clock problems:
- **Clock skew:** servers' clocks differ slightly → ordering only roughly correct.
- **Clock going backwards** (NTP correction): could repeat an ID. Real implementations detect it and wait or fail.

## 5. ULID, KSUID, Ticket Server

- **ULID / KSUID:** like UUID v7 (timestamp + random), written as a 26 / 27-char sortable string. Not built into .NET, use a library.
- **Ticket server:** one central DB hands out ID **ranges** to app servers (A: 1-1000, B: 1001-2000). Simple, plain numbers, but a **single point of failure**.

## 6. Comparison

| Option | Size | Sorted | Needs coordination | Notes |
|---|---|---|---|---|
| Auto-increment | 8 B | Yes | Yes (one DB) | Breaks with many DBs |
| UUID v4 | 16 B | No | No | Index unfriendly |
| UUID v7 | 16 B | Yes | No | Built into .NET 9 |
| Snowflake | **8 B** | Yes | Machine IDs only | Clock dependent |
| ULID / KSUID | 16 B / string | Yes | No | Library needed |
| Ticket server | 8 B | Yes | Yes (central) | Single point of failure |

## 7. Interview Answer

"For a distributed system I'd use **Snowflake** if I need small numeric IDs, or **UUID v7** for zero coordination in .NET. I'd avoid UUID v4 as a clustered key because of page splits."

Compare with this repo: `Guid` in `BaseEntity` and `NEWSEQUENTIALID` (sequential GUID in SQL Server, not callable from C#). `Guid.CreateVersion7()` is the app-side equivalent.

## 8. Interview One-Liners

- Auto-increment collides across multiple databases and is guessable.
- Snowflake = time + machine ID + sequence in a 64-bit `long`.
- UUID v7 = time-ordered GUID, built into .NET 9.
- UUID v4 as clustered key → page splits. Avoid.
- Snowflake risks: unique machine IDs and clock going backwards.
- Need the ID before insert → generate in app (GUID / v7 / Snowflake), SEQUENCE, or EF HiLo.
