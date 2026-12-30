# Database Replication (Primary / Replica)

Concept note. Not implemented in this repo (setup is infra/DevOps work, managed by RDS/Aurora on AWS).
Previous: [3_Nginx-LoadBalancer-Proxy.md](../01_Foundations/3_Nginx-LoadBalancer-Proxy.md).

---

## 1. Problem

After the load balancer, the API tier scales out but the DB is still **one instance**.

| Problem | Why it hurts |
|---|---|
| Read-heavy traffic | 80-95% of queries are reads (`GetCase`, lists, dashboards); they compete with writes for CPU/IO |
| Heavy query slows everyone | One report can slow `CreateCase` |
| Single point of failure | DB dies, all API replicas are down |
| More API replicas | More DB connections and load; the bottleneck moves to the DB |
| Backups and analytics | Run on the live server |

Scaling the DB up only delays the problem and is still one machine.

---

## 2. Solution: primary + replicas

```text
                    +------------------+
                    |  API instances   |
                    +---+----------+---+
                 writes |          | reads
                        v          v
                +---------+     +-----------------+
                | Primary |     | Reader endpoint |
                +----+----+     +----+-------+----+
                     |               |       |
                     |               v       v
                     |         +-----------+ +-----------+
                     +-------->| Replica 1 | | Replica 2 |
                     |  log    +-----------+ +-----------+
                     +----------------------------^
                          (log streamed to every replica)
```

Simplified view:

```text
Writes:  API ---------------------------> Primary
Reads:   API --> Reader endpoint --------> Replica 1 / Replica 2 / ...
Sync:    Primary --(log stream, async)--> every Replica
```

- **Primary:** the only DB that accepts writes; source of truth.
- **Replicas:** read-only copies with the **same schema and data**.
- **Sync:** the DB engine ships the transaction log from the primary; replicas replay it. No application code.
- **Failover:** if the primary dies, a replica is promoted to primary.

Reads scale by adding replicas. **Writes do not scale** (still one primary); that needs sharding.

---

## 3. Replication is not CQRS

| | Replication | CQRS / read model |
|---|---|---|
| Schema | **Identical** to the primary | **Different**, shaped for queries (denormalized, fewer joins) |
| Sync | Database engine, automatic | Your code (events/projections) |
| Solves | Read load, failover | Slow complex queries |
| Cost | Infrastructure | Extra code, duplicate data, rebuild logic |

Joins are not automatically slow; indexes and caching come first. Denormalize only for specific hot queries.

---

## 4. Sync modes and lag

| Mode | Primary waits for replica? | Result |
|---|---|---|
| Asynchronous | No | Fast writes; replica can lag; possible data loss on sudden primary failure |
| Synchronous | Yes | No lag/data loss; slower writes; replica outage can block writes |

Typical: async for read replicas, sync (or semi-sync) for one failover standby.

**Replication lag = eventual consistency.**

```text
t0  User creates case  -> Primary (committed)
t1  User reads case    -> Replica (not copied yet) -> "not found" / stale
t2  Replica catches up
```

---

## 5. Who does what in the real world

| Question | Answer |
|---|---|
| Who creates the DBs? | DevOps/platform/DBA via IaC (Terraform); on AWS: RDS / Aurora |
| Who sets up sync? | The DB engine, enabled by infrastructure ("create read replica") |
| What does the dev get? | A **writer endpoint** and a **reader endpoint** (two connection strings) |
| Which of 4 replicas to call? | You don't pick; the **reader endpoint** spreads connections across them |

Notes (AWS):
- Aurora (MySQL/PostgreSQL only): cluster endpoint = writer, reader endpoint = balanced across replicas.
- RDS for SQL Server: read replicas need Enterprise edition; standard Multi-AZ standby is for failover only (not readable).

---

## 6. What the app developer owns

| Responsibility | Example |
|---|---|
| Decide which calls may use a replica | Lists, dashboards, reports (stale is acceptable) |
| Keep on primary | Read right after a write by the same user; reads that feed a validation or money/inventory decision |
| Two connections / contexts | Write `DbContext` and a read-only `DbContext` |
| Handle lag in the UX | Return the created object in the POST response instead of re-reading |
| Never write via the read connection | Replicas reject writes |

---

## 7. Trade-offs

| Gain | Cost |
|---|---|
| Read scalability | Stale reads (lag) |
| Failover / higher availability | More infrastructure and cost |
| Isolation of reporting/backups from live traffic | Routing logic in the app; read-your-writes handling |
| | Writes still limited to one primary |

---

## 8. AWS mapping

| Concept | AWS |
|---|---|
| Primary + replicas | RDS read replicas / Aurora replicas |
| Writer / reader endpoints | Aurora cluster endpoint / reader endpoint |
| Failover | RDS Multi-AZ / Aurora automatic failover |
| Credentials/endpoints in app | Secrets Manager / config |

---

## Crux

1. **One DB is a bottleneck and a single point of failure** even with many API replicas.
2. **Primary takes writes; replicas serve reads;** the engine syncs them.
3. **Replicas are exact copies.** A different, denormalized read schema is CQRS, not replication.
4. **Async replication means lag,** so some reads must go to the primary.
5. **Reads scale with replicas; writes do not.**
6. **DevOps provisions and syncs;** the developer routes reads and writes and designs for lag.
