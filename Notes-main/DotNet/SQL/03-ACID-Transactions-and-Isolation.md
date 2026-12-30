# 🔒 ACID, Transactions, Locks & Isolation Levels

## 1️⃣ ACID — reliable transactions

| Letter | Property | Meaning | How SQL Server does it |
|:------:|----------|---------|------------------------|
| **A** | **Atomicity** | **All or nothing** — fully completed or fully rolled back. No partial updates (e.g. money deducted but not credited). | `BEGIN TRAN / COMMIT / ROLLBACK` |
| **C** | **Consistency** | DB stays **valid** before & after a transaction. | Constraints (PK, FK, CHECK, UNIQUE) |
| **I** | **Isolation** | Concurrent transactions don't interfere. | Locks, isolation levels, row versioning |
| **D** | **Durability** | Once committed, data **survives crashes**. | Transaction log + checkpoints |

```sql
BEGIN TRANSACTION;
    UPDATE Accounts SET Balance = Balance - 100 WHERE AccountID = 1;
    UPDATE Accounts SET Balance = Balance + 100 WHERE AccountID = 2;
IF @@ERROR <> 0  ROLLBACK;
ELSE             COMMIT;
```
> Best practice: use `TRY...CATCH` + `XACT_ABORT ON`. Keep transactions **short** to avoid blocking.

**Use full ACID when:** data integrity is critical (banking) and transaction volume is high.

---

## 2️⃣ Concurrency problems

| Problem | What happens |
|---------|--------------|
| **Dirty read** | Reads **uncommitted** changes (other transaction may roll back) |
| **Non-repeatable read** | Same row read twice → **different values** (another tx updated it) |
| **Phantom read** | Same query re-run → **new/missing rows** (another tx inserted/deleted) |

---

## 3️⃣ Isolation levels

| Level | Prevents | Allows | Notes |
|-------|----------|--------|-------|
| **Read Uncommitted** | nothing | Dirty, Non-repeatable, Phantom | Fastest, least safe. (`NOLOCK`) |
| **Read Committed** ⭐ *default* | Dirty reads | Non-repeatable, Phantom | Most used |
| **Repeatable Read** | Dirty + Non-repeatable | Phantom | Holds read locks |
| **Serializable** | All three | — | Strictest, highest blocking |
| **Snapshot** / **RCSI** | All (via versions) | — | Best concurrency, uses **TempDB** |

---

## 4️⃣ Two concurrency control styles

### 🔐 Locks — Pessimistic
- Locks applied at **row / page / table** level.
- **Shared (S)** locks for reads · **Exclusive (X)** for writes · **Update (U)** to avoid deadlocks.
- Readers can block writers and vice-versa.

### 🔄 Row Versioning — Optimistic
- SQL Server keeps **versions of modified rows in tempdb**; readers see the **old committed** value.
- **No locks** for readers.
- Used by **Snapshot Isolation** and **Read Committed Snapshot Isolation (RCSI)**.

---

## 5️⃣ Transaction Log (LDF) — how durability works

A **sequential log file** recording every change → integrity, recovery, rollback.

```
1. Transaction starts → operation is LOGGED FIRST   (WAL – Write-Ahead Logging)
2. Every INSERT/UPDATE/DELETE written to the log before commit
3. COMMIT   → changes made permanent
   ROLLBACK → log is used to UNDO changes
4. Checkpoint → moves committed changes to disk, frees log space
5. Truncation → log size managed by backups & checkpoints
```
Also supports: crash recovery, **point-in-time restore** (full recovery model), replication, mirroring, AlwaysOn.

---

## 6️⃣ Transaction modes
| Mode | Behaviour |
|------|-----------|
| **Autocommit** *(default)* | Each statement is its own transaction |
| **Explicit** | `BEGIN TRAN … COMMIT/ROLLBACK` (you control) |
| **Implicit** | `SET IMPLICIT_TRANSACTIONS ON` → new tx starts automatically; **you must COMMIT/ROLLBACK** |

---

## 🧠 Quick recall
- **ACID** = Atomic, Consistent, Isolated, Durable.
- Default isolation = **Read Committed**.
- Row versioning (RCSI/Snapshot) = readers don't block writers, costs TempDB.
- Durability = **WAL transaction log**.
