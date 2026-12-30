# Multi Data Center (Geo Redundancy)

Concept note (theory only, lower priority per roadmap — not implemented in this repo).

---

## What it is

Running your app + DB in more than one physical location (region/datacenter), instead of just one.

## Why real companies do it

1. **Disaster recovery** — if one region has an outage, traffic fails over to another region instead of the whole app going down.
2. **Latency** — a user in India hitting a server in the US pays ~200ms round trip just for network; a nearby region cuts that dramatically.
3. **Compliance** — some data must legally stay in a specific country/region (GDPR-style residency rules).

## Two realistic patterns

- **Active-Passive (most common, simplest):** one region handles all real traffic ("active"); a second region sits on standby with replicated data ("passive"). If active goes down, fail over (manual or automatic) to passive. Cheaper, simpler — but the passive region is "wasted" capacity most of the time, and failover usually loses a few seconds/minutes of the most recent data (replication lag).
- **Active-Active (harder, rarer):** both regions serve real traffic simultaneously, each writing to its own local DB, data syncs between them. Lower latency for users near either region, no wasted capacity — but now you have to handle **conflicting writes** (same record edited in both regions at once) and sync lag between regions. Genuinely hard; most companies avoid this unless they really need it (Netflix, big global SaaS).

## Practical trade-off

Active-Passive = pay a bit more for safety, keep it simple. Active-Active = pay a lot more engineering complexity for lower latency and zero idle capacity. Most companies stop at active-passive unless operating at genuinely global scale.

**Interview one-liner:** "Multi-DC is about trading cost/complexity for availability and latency — active-passive for simple DR, active-active only when you truly need low latency everywhere and can handle conflict resolution."
