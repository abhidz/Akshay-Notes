# Database Sharding

Concept note (theory only, per roadmap — not implemented in this repo).

---

## 1. Problem

Partitioning (previous topic) splits a table into chunks, but it's still **one database server**. Eventually that hits a wall partitioning alone can't fix:

- **Single server capacity ceiling** — one SQL Server instance has finite CPU/RAM/IOPS; if total traffic across *all* partitions exceeds what one machine can serve, partitioning doesn't help, you're still bottlenecked on one box.
- **Storage limits** — a single server/disk array has a hard storage ceiling; terabytes of data across thousands of tenants may not even fit.
- **Blast radius of one server going down** — if that one (partitioned) database server crashes, every tenant on it is down, no isolation between customers sharing the server.
- **Noisy neighbor at the instance level** — one heavy tenant's batch import/report competes for the same CPU/IO as every other tenant, regardless of how well tables are partitioned.
- **Geographic/compliance requirements** — data residency rules (e.g., EU data must stay in the EU) can't be satisfied by one server in one location.

**Short version:** DB Partitioning = splitting within **one** SQL Server instance. Partitioning solves "table too big for efficient querying/maintenance within one server"; sharding solves "total data/traffic too big for **any single server**, no matter how well-organized."

## 2. Why Existing Design Fails

- Vertical scaling (bigger box) has a real ceiling and sharply rising cost.
- All tenants share one failure domain — one hardware failure/bad deploy/runaway query takes down everyone.
- Read replicas scale reads, but all writes still funnel through a single primary — doesn't help if writes are the bottleneck.
- One server = one region; can't satisfy data-residency requirements or reduce latency for far-away users.
- Partitioning only reduces maintenance pain within the existing server's resource budget — it doesn't increase total available CPU/IO/storage.

## 3. Architecture

```mermaid
flowchart TD
    App[EC.Api] --> Router{Shard Router<br/>hash/range on shard key}

    Router -->|"Tenant A-H"| Shard1[(SQL Server<br/>Shard 1)]
    Router -->|"Tenant I-P"| Shard2[(SQL Server<br/>Shard 2)]
    Router -->|"Tenant Q-Z"| Shard3[(SQL Server<br/>Shard 3)]

    Shard1 -.->|"replica"| Shard1R[(Replica)]
    Shard2 -.->|"replica"| Shard2R[(Replica)]
    Shard3 -.->|"replica"| Shard3R[(Replica)]
```

- Each shard is a completely separate database server — own CPU/RAM/disk, own primary+replica set if needed.
- A **shard key** (e.g. `TenantId`, hash of `CustomerId`) decides which shard owns a row — same key always lands on the same shard.
- Routing is NOT transparent to the app like partitioning is — `EcDbContext` (or a routing layer) must know which shard/connection string to use before querying.
- Total capacity scales by adding shards (horizontal), not by making one server bigger.
- Cross-shard operations (data spanning two shards in one transaction/join) have no native DB support — becomes application-level work.

## 4. Cross-shard transactions — same server vs different servers

- **Same physical SQL Server instance, two databases:** native support exists — a single T-SQL transaction can span two databases on the same instance (shared transaction log/engine), no special coordination needed:
  ```sql
  BEGIN TRANSACTION;
      INSERT INTO DbA.dbo.Case (...) VALUES (...);
      INSERT INTO DbB.dbo.AuditLog (...) VALUES (...);
  COMMIT;
  ```
- **Different physical servers (real sharding):** this disappears. Getting atomicity across servers requires a **distributed transaction coordinator (MSDTC, two-phase commit)** — actively avoided in modern distributed systems because:
  - 2PC requires all participants to stay locked until every one confirms — one slow/down server blocks the whole transaction.
  - Doesn't scale — more shards involved = more fragile and slower.
  - Many managed/cloud SQL offerings don't support cross-server distributed transactions at all.

**Resolution: Saga pattern, not DB-level atomicity.** Instead of relying on the database for atomicity across shards, Saga handles it at the application level — a sequence of local transactions (one per shard), each followed by publishing an event; if a later step fails, compensating actions undo the earlier steps.

**Important nuance:** Saga is **not** true atomicity — it's **eventual consistency with compensation**, a weaker guarantee than 2PC:
- With 2PC: at any moment, either *all* writes exist or *none* do.
- With Saga: there's a window where shard 1 is written but shard 2/3 aren't yet — a reader during that window sees partial state. On failure, Saga doesn't roll back atomically, it runs compensating steps *after the fact* to manually undo what was already committed.

**Correct summary:** cross-shard operations are hard because there's no native atomic transaction across servers → Saga solves this by trading strict atomicity for eventual consistency + compensation, which is good enough for most real-world business processes.

## 5. Reality check — do companies actually shard?

Yes, but it's rare and treated as a last resort (why this topic stays 🟡 Theory, not hands-on).

**Who actually hand-rolls SQL sharding:** mostly hyperscale companies where even a replicated, partitioned single database genuinely can't hold the traffic/data anymore — Instagram, Discord, Notion, Shopify (per-merchant sharding), Uber. A deliberate, expensive investment, not a default choice.

**What most companies do instead, in order, before ever reaching sharding:**
1. Vertical scaling (bigger server).
2. Read replicas (solves read-heavy scaling).
3. Caching (Redis) — removes load from the DB entirely for hot reads.
4. Indexing/query optimization — often the actual bottleneck, not raw scale.
5. Partitioning — solves "table too big" within one server.
6. Only then, if write volume or total data size genuinely exceeds one server → sharding.

**Common shortcut that avoids hand-rolled sharding:** pick a database that shards for you under the hood (DynamoDB, Cosmos DB, MongoDB, Cassandra) — pick a good partition/shard key and the engine handles routing/rebalancing/distribution automatically.

**Honest takeaway:** sharding is an important interview topic, but very few engineers — even senior ones — ever build a hand-rolled SQL sharding layer in their career. Most "experience" with it stays conceptual.
