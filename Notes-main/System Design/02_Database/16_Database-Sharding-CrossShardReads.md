# Database Sharding — Cross-Shard Reads (Scatter-Gather)

Companion to [16_Database-Sharding.md](16_Database-Sharding.md) and [16_Database-Sharding-PracticalPOC.md](16_Database-Sharding-PracticalPOC.md). Concept only.

---

## The scenario

A query like **"get all cases across every tenant"** (admin report, search without knowing the shard key) can't be satisfied by a single query spanning 2 separate databases/servers.

```mermaid
flowchart TD
    Client -->|"GetAllCases (no shard key known)"| App[Application]
    App -->|"same query, in parallel"| ShardA[(Shard A-M)]
    App -->|"same query, in parallel"| ShardB[(Shard N-Z)]
    ShardA -->|"partial results"| Merge[Merge / Sort / Aggregate<br/>in application memory]
    ShardB -->|"partial results"| Merge
    Merge --> Client
```

## Step by step

1. **Fan-out** — the app sends the *same* query to every shard, in parallel (not one after another, otherwise the latency cost is paid N times).
2. **Each shard returns its own partial result** — independently; no shard knows the other exists.
3. **Gather/merge in application memory** — combining the result sets is where it gets tricky:
   - **Sorting** — can't let each DB sort independently and just concatenate; must re-sort the combined set in memory after gathering everything.
   - **Pagination** — "page 2 of 20 results" is hard: the correct page 2 overall might be 15 rows from shard A and 5 from shard B, not "page 2 from each shard." Often requires over-fetching from every shard and trimming in memory.
   - **Aggregation (COUNT, SUM, AVG)** — each shard computes its own partial aggregate (shard A: count=120, shard B: count=95), then the app sums the partials (`120 + 95 = 215`) — the DB engine never sees the full picture, only the app does.
4. **Overall latency = slowest shard**, not the sum of all shards (since it's parallel) — but if one shard is slow/down, the whole combined query waits on it unless a timeout/fallback strategy exists.

## Why this is "the issue" with cross-shard reads

Not atomicity (that's the write/Saga problem) — it's **cost and complexity**: you've re-implemented part of what a single database's query engine normally does for you (sorting, pagination, aggregation), except now it's application code running across network calls to multiple servers instead of one in-process engine operation.

## How real systems avoid doing this often

Cross-shard aggregate reads are made rare by design:
- Most reads should be single-shard (the common case, by design of the shard key).
- Cross-shard aggregate reporting gets pushed to a separate, precomputed **read model** (a nightly or near-real-time job that aggregates all shards into one reporting database) rather than doing live scatter-gather on every request.
