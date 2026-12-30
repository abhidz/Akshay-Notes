# Consistent Hashing — Problem & Why Naive Sharding Fails

Concept note (theory only, per roadmap — not implemented in this repo).
Companion: [18_Consistent-Hashing-RingMechanics.md](18_Consistent-Hashing-RingMechanics.md) (the actual ring solution, walked through with numbers).

---

## 1. Real Production Problem

Imagine a distributed cache (Redis Cluster) or a sharded database with, say, 4 servers. Data is distributed using the simplest possible approach: `server = hash(key) % 4`.

- **Scaling out hurts instead of helps.** Add a 5th server, and every lookup now computes `hash(key) % 5` instead of `% 4` — for almost every key, the result is a *completely different* server than before. A cache that was 95% full of useful data effectively becomes empty overnight (every key now "belongs" to a different server than where it's actually stored) — a **cache stampede**: all clients suddenly miss cache simultaneously and hit the database directly, often hard enough to take the database down.
- **A server dying is just as bad.** If one of 4 servers crashes, `% 4` becomes `% 3` for every remaining request — nearly all keys remap to a different server, even though 3 of the 4 servers never failed or lost any data.
- **Scaling becomes something you dread, not something you do casually.** Since adding/removing a single server causes a near-total data reshuffle, teams delay scaling decisions or over-provision upfront to avoid resizing later.
- **This breaks systems you already rely on.** Redis cache, a future sharded database, DynamoDB-style systems, load balancers doing sticky session routing — all face this if they use naive modulo-based distribution.

**The core issue:** `hash(key) % N` ties every key's location to the *total count* of servers — the moment that count changes (by 1, in either direction), the mapping for nearly every key breaks, even though only one server actually changed.

### Concrete proof (worked example)

Say `hash("V") = 23` (a fixed number — hashing "V" always gives 23, that never changes).

| Servers (N) | Calculation | Result | Which server owns "V" |
|---|---|---|---|
| N = 5 | `23 % 5` | `3` | Server index 3 (DB L1) |
| N = 6 (added a server) | `23 % 6` | `5` | Server index 5 (DB L2) |

`hash("V")` itself never changed — what changed is the divisor (5 → 6), and modulo is sensitive to the divisor, so the remainder flips to a totally different value. Every case whose name starts with "V" was in DB L1; the instant a 6th server is added, the formula says it belongs in L2 — even though nothing about "V" or its data changed, and L1/L2 didn't fail or move. This isn't special to "V" — it happens to almost every key simultaneously.

## 2. Why Existing Design Fails (including range-based sharding)

This same structural weakness applies to **range-based sharding too** (e.g., the repo's own POC design: case names A-M → Shard1, N-Z → Shard2):

- **The mapping formula itself is the problem, not the servers.** Neither `hash(key) % N` nor "A-M / N-Z" ranges were designed to tolerate the server count changing — both assume a fixed, known count from the start.
- **Range sharding has the same issue, just expressed differently.** Adding a 3rd shard means redrawing boundaries, e.g. A-H / I-Q / R-Z. That redraw moves letters that used to be in shard 1 (like "I", "J", "K", "L", "M") into a different shard now — a large chunk of existing data physically has to move, even though no server crashed and nothing about the data itself changed.
- **No incremental growth path.** You can't add "just one more shard" cheaply — every scaling event is effectively a full data migration.
- **Same failure mode for server loss as for server growth.** A crashed server causes the same kind of mass-remap as adding one.
- **Manually redrawing boundaries doesn't fix the structural problem — it just moves the pain to a human** who has to decide new boundaries and migrate data by hand.

**Bottom line:** adding or removing a shard/server breaks the existing logic/approach, because both schemes compute "which server owns this key" as a function of the *current total count/boundaries* — consistent hashing is the fix (see companion note).
