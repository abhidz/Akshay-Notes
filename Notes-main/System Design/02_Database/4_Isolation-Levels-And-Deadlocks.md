# Statistics, Isolation Levels, Deadlocks (SQL Server)

Concept note (theory + interview prep). Follows [3_Selectivity-And-Execution-Plans.md](3_Selectivity-And-Execution-Plans.md).

---

## 1. Statistics (short)

The **optimizer** is a **built-in component of SQL Server** (not a developer or DBA). It runs automatically on every query and decides how to run it. It must choose seek vs scan **before** running the query. SQL Server keeps **statistics**: a small summary of how many rows each value has.

| Who | Job |
|---|---|
| You (developer/DBA) | Write the query, create indexes |
| Optimizer (inside SQL Server) | Automatically picks seek vs scan per query |
| Statistics | Row-count summary the optimizer reads to decide |

```
Status = 'Paid'   → ~30,000,000 rows
Status = 'Failed' → ~100,000 rows
```

The optimizer **trusts** this summary to estimate row counts and pick a plan. Statistics can go **stale** (out of date) → wrong estimate → bad plan (e.g. seek chosen for millions of rows). Not covered in depth yet.

---

## 2. Isolation Levels

### Problem
Many transactions run at once. What should one see while another is mid-way?
Example: transfer A: 1000→900, B: 500→600 not yet committed. A reader could see A=900, B=500 → ₹100 missing.

An **isolation level** = how much a transaction is protected from other transactions' uncommitted or changing data.
More protection → more locking/waiting → slower. Less protection → faster, but possibly wrong reads.

### The 3 anomalies

| Problem | Meaning |
|---|---|
| **Dirty read** | Read data another transaction hasn't committed (may roll back) |
| **Non-repeatable read** | Same row read twice in one transaction gives different values |
| **Phantom** | Same query twice returns different rows (new rows appeared) |

### Read Committed (SQL Server default)
- Reads only committed data. Reader **waits** if a writer holds the row.
- Writer takes exclusive lock; reader needs shared lock and **blocks**.
- Shared lock released right after the read → non-repeatable reads possible.

| Dirty read | Non-repeatable read | Phantom |
|---|---|---|
| Prevented | Possible | Possible |

```
Tx1: SELECT Total WHERE Id=1 → 100
Tx2: UPDATE Total=200 WHERE Id=1; COMMIT
Tx1: SELECT Total WHERE Id=1 → 200   (non-repeatable read)
```

**Trade-off:** good for most apps, but readers block writers and writers block readers → slowdowns under load.

### Snapshot / RCSI (row versioning)
Before a row changes, SQL Server keeps the **old version in tempdb**. Readers read the old committed version instead of waiting.
**Readers don't block writers, writers don't block readers.**

| Setting | Behavior |
|---|---|
| **RCSI** (`READ_COMMITTED_SNAPSHOT ON`) | Each *statement* sees a snapshot as of its start. Replaces default Read Committed, no code change. |
| **Snapshot isolation** (`SET TRANSACTION ISOLATION LEVEL SNAPSHOT`) | Whole *transaction* sees one consistent snapshot. |

**Trade-offs:**
- Fast, non-blocking reads.
- More tempdb load, +14 bytes per row.
- Full Snapshot: two transactions updating the same row → **update conflict**, one fails → code must retry.
- Reader may see slightly old data.

### Serializable (just know this)
Strictest. Prevents phantoms. Heavy blocking, rarely used. Not studied in depth.

### Who deals with this?
Choosing/configuring is often DBA/architect work, but developers need it for interviews and to understand blocking, timeouts, and `TransactionScope` / EF transaction behavior.

---

## 3. Deadlocks

### Problem
Two transactions each hold a lock the other needs → both wait forever.

```
Tx1: locks Order 1 → wants Order 2
Tx2: locks Order 2 → wants Order 1
```

SQL Server detects the cycle in seconds and **kills one (the victim)** with **error 1205**; the victim rolls back, the other continues.

Real case: transfer 1→2 and transfer 2→1 at the same time lock accounts in opposite order.

### Fixes

1. **Same lock order everywhere** (main fix):
   ```csharp
   var first  = Math.Min(fromId, toId);
   var second = Math.Max(fromId, toId);
   // update first, then second
   ```
2. **Short transactions**: no API calls, emails, or user waits inside a transaction.
3. **Right index**: no index → scan → locks many rows. Index → locks only needed rows.
4. **RCSI**: readers stop taking shared locks → removes many read-vs-write deadlocks.
5. **Retry on 1205**:
   ```csharp
   for (int i = 0; i < 3; i++)
   {
       try { await SaveAsync(); break; }
       catch (SqlException ex) when (ex.Number == 1205)
       {
           await Task.Delay(50 * (i + 1));
       }
   }
   ```
   Only retry if the operation is safe to repeat (victim was fully rolled back).

### Trade-off
Locking keeps data correct, but inconsistent lock order causes deadlocks. They can't be eliminated, so reduce and handle them. Retry adds complexity and is only safe for repeatable operations.

---

## 4. Interview One-Liners

- Default isolation: **Read Committed**. No dirty reads, but readers and writers block each other.
- Dirty read = uncommitted data. Non-repeatable = row changed. Phantom = new rows appeared.
- Snapshot/RCSI uses row versioning (tempdb) so readers don't block writers. Cost: tempdb, update conflicts.
- Deadlock = lock cycle. SQL Server kills one transaction (error 1205).
- Prevent: consistent lock order, short transactions, good indexes, RCSI. Handle: retry the victim.
