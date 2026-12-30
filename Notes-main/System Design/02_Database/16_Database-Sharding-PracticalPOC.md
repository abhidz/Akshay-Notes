# Database Sharding — Practical POC Plan (Create + Read by key)

Companion to [16_Database-Sharding.md](16_Database-Sharding.md). Conceptual POC plan — no code written yet.

---

## Setup

- 2 databases on the **same physical SQL Server** (no 2nd server available) — simulates shard *routing logic*, not real server-level scaling.
- Both databases have the **identical schema** (same `Case` table shape).
- Shard key = first letter of the case name (range-based): `A-M → Shard1`, `N-Z → Shard2`.

## Connection string configuration

A config section maps each **shard identifier** to its own connection string:

```json
"Sharding": {
  "Shards": {
    "ShardA_M": { "ConnectionString": "Server=...;Database=CaseDb_AM;..." },
    "ShardN_Z": { "ConnectionString": "Server=...;Database=CaseDb_NZ;..." }
  }
}
```

Both connection strings point to the same physical server in this POC — only the `Database=` name differs.

## How the right connection string gets picked

A small **shard resolver** sits in front of `EcDbContext` creation:

```
ResolveShard(caseName) →
    first letter A-M → "ShardA_M" → its connection string
    first letter N-Z → "ShardN_Z" → its connection string
```

- **On Create:** the case name is already part of the incoming request → resolver computes the shard *before* building the `DbContext` → `EcDbContext` is constructed with that specific connection string → normal insert happens on the correct DB. EF Core has no idea sharding exists — it just got handed a different connection string than last time.
- **On Read (`GetCase` by name):** same resolver, same logic — compute the shard from the name, query only that one DB. A completely normal, single-DB read.

## Does this (Create + Get-by-name) need Saga? No.

Since the shard key (case name) is known on both Create and Read, every operation touches **exactly one** database. Saga is irrelevant here — nothing ever needs to write to or read from two shards at once. Saga only matters if one logical operation must atomically write across 2+ shards (see main note).

## The thing that *would* break this (flagged for later)

If later you need `GetCaseById(caseId)` where the caller only has an ID (not the name) — an ID alone doesn't tell you which shard to query. Real systems solve this one of three ways:

1. **Encode the shard into the ID itself** (e.g., `"AM-00042"` — prefix tells you the shard) — cleanest, most common.
2. **A global lookup table** (`CaseId → Shard`) — but that lookup table itself needs to scale, partly reintroducing the original problem.
3. **Scatter-gather** — query both shards by ID, take whichever one has a match — works, but defeats the performance purpose of sharding for that query.

Not needed for phase one (Create + Get-by-name only) — only relevant if/when ID-based lookups are added.
