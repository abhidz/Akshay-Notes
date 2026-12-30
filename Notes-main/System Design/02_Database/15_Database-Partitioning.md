# Database Partitioning

Concept note (theory only, per roadmap — not implemented in this repo).

---

## 1. Problem

The `Case` table in `EcDbContext` is small today, but imagine it after years of production use — tens of millions of rows (every case, every status change, every audit record).

| Problem | Why it hurts |
|---|---|
| Queries slow down over time | Even indexed queries seek through an index spanning the *entire* table's history, including cases closed years ago |
| Index maintenance gets expensive | Rebuilding/reorganizing an index on a 50M-row table takes far longer and blocks more than on a 500K-row table |
| Archiving/deleting old data is risky | `DELETE` of "all cases closed before 2023" on one giant table is slow, lock-heavy, and a classic way to cause an outage |
| Backups/restores take longer | A single giant table inflates backup size and disaster-recovery time |
| Hot vs cold data mixed together | ~95% of real traffic touches recent/open cases, but that hot data sits physically mixed with cold historical rows — no way to treat them differently |

A single, ever-growing table eventually fights you on every operation — querying, indexing, archiving, backups — because the DB treats a row from last week identically to a row from 5 years ago.

---

## 2. Solution: partition the table

```mermaid
flowchart TD
    App[EC.Api / EcDbContext] -->|"INSERT/SELECT on Case"| PT[Case Table<br/>logically one table]

    subgraph PT_Internal["Partitioned storage (physically split)"]
        P1["Partition 1<br/>CreatedDate < 2024"]
        P2["Partition 2<br/>2024 ≤ CreatedDate < 2025"]
        P3["Partition 3<br/>2025 ≤ CreatedDate < 2026"]
        P4["Partition 4<br/>CreatedDate ≥ 2026 (hot/current)"]
    end

    PT --> P1
    PT --> P2
    PT --> P3
    PT --> P4

    P1 -.->|"slow disk / cold storage"| Cold[(Cold Filegroup)]
    P4 -.->|"fast SSD"| Hot[(Hot Filegroup)]
```

- **Still one logical table.** `EcDbContext`/LINQ code (`context.Cases.Where(...)`) doesn't change at all — the app has zero awareness partitioning exists.
- **Physically split by a partition function** (here, date ranges on `CreatedDate`) — each partition is effectively its own mini-table with its own index segment.
- **Partition elimination** — a query filtered to recent dates lets the optimizer skip scanning old partitions entirely, touching only the relevant one.
- **Independent maintenance per partition** — rebuild the index on the old, static partition without touching the hot, actively-written one.
- **Different storage tiers per partition (filegroups)** — old partitions on cheap/slow storage, current partition on fast SSD.
- **Archiving becomes near-instant** via `ALTER TABLE ... SWITCH PARTITION` instead of a slow row-by-row `DELETE`.

---

## 3. Key insight: `SWITCH PARTITION` is metadata-only, not a data copy

This is the detail that makes partitioning worth the design effort — and it's easy to assume (incorrectly) that it's just "delete + insert" under the hood. It isn't.

- **What it actually does:** partitioned tables are physically stored as separate allocation units per partition already. `SWITCH PARTITION` just updates a pointer in the system catalog — "this set of pages, which belonged to Table A's partition 2, now belongs to Table B" — no row is read or rewritten. That's why it completes in milliseconds regardless of whether the partition holds 100 or 100 million rows.
- **Analogy:** renaming a folder instead of copying every file inside it — the files never move on disk, only the "which folder owns this" label changes.
- **Strict requirements for this to work** (SQL Server refuses rather than silently falling back to a slow copy if unmet):
  - Source and target tables must have **identical schema** (same columns, types, same indexes).
  - Both aligned to the **same partition scheme/filegroup** for that partition.
  - **Check constraints** on the source table must provably match the partition's boundary values.

### The cost is front-loaded, not ongoing

| Operation | Cost | Why |
|---|---|---|
| **Converting an existing unpartitioned table → partitioned** (one-time) | **Expensive** — scans and rewrites the whole table | Every existing row must be physically reorganized into the right partition — essentially rebuilding the clustered index with a partition scheme attached. Needs a maintenance window on a large table. |
| **`SWITCH PARTITION`** (ongoing, after partitioning exists) | **Cheap** — metadata only | The data is already physically segmented from the conversion step — switching just relabels ownership of an already-separate chunk. |

**Practical implication:** partitioning is a "design it early" decision. Retrofitting it onto an already-huge table is painful (one expensive rewrite); partitioning from day one (or before the table becomes unmanageable) means every future archive/rollover (`SWITCH PARTITION`) stays cheap forever.
