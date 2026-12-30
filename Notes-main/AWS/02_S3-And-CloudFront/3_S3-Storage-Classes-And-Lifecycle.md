# 3. S3 Storage Classes and Lifecycle Rules

## Problem
Invoices are opened often for 30 days, then almost never, but must be kept **7 years** (tax). Keeping everything in Standard wastes money.

## Idea
S3 charges by **how often you need the data**. Cold data = cheap to store, but costs more or takes longer to retrieve.

## Storage classes
| Class | Use for | Storage cost | Retrieval |
|---|---|---|---|
| **Standard** | Hot data: product images, active invoices | Highest | Instant, free |
| **Intelligent-Tiering** | Unknown / changing access pattern | Auto-optimized | Instant |
| **Standard-IA** (Infrequent Access) | Rare access but needs instant read | ~40% cheaper | Instant, **per-GB retrieval fee** |
| **Glacier Instant / Flexible Retrieval** | Archives, old backups | Very cheap | Instant (Instant tier) / minutes-hours (Flexible) |
| **Glacier Deep Archive** | Compliance data kept for years | Cheapest (~1/20 of Standard) | **~12 hours** |

All classes keep **11 nines durability**. Only price, speed and availability differ.

```
Storage cost:   Standard > IA > Glacier > Deep Archive
Read cost/time: Standard < IA < Glacier < Deep Archive
```

## Lifecycle rules (automation, no code)
Invoice rule:
```
Day 0-30  -> Standard
Day 30    -> Standard-IA
Day 365   -> Glacier Flexible Retrieval
Day 2555  -> Delete (7 years)
```
```json
{
  "Rules": [{
    "ID": "invoice-archive",
    "Status": "Enabled",
    "Filter": { "Prefix": "invoices/" },
    "Transitions": [
      { "Days": 30,  "StorageClass": "STANDARD_IA" },
      { "Days": 365, "StorageClass": "GLACIER" }
    ],
    "Expiration": { "Days": 2555 }
  }]
}
```
Other useful lifecycle actions:
- Delete **incomplete multipart uploads** after 7 days (silent cost otherwise).
- **Expire old versions** when versioning is on.
- Delete temp uploads (`tmp/`) after 1 day.

## Gotchas
- IA/Glacier have **minimum object size and minimum storage duration** (e.g. 30 days for IA); moving many tiny files can cost more than it saves.
- **Early deletion fee** if deleted before the minimum duration.
- **Retrieval fees** hurt if cold data turns hot; use Intelligent-Tiering for unpredictable access.
- **Glacier Flexible / Deep Archive need a restore** (minutes-hours) before reading; the API can't serve them instantly.

---
# Interview Q&A

**Q1. How do you reduce S3 cost for rarely accessed data?**
Lifecycle rules that transition objects to cheaper classes as they age (Standard -> Standard-IA at 30 days -> Glacier at 1 year), then expire after the retention period. Use Intelligent-Tiering if access is unpredictable.

**Q2. Does a colder class mean less durability?**
No. All have 11 nines. The trade-off is cost, retrieval time and fees.

**Q3. Which class when support must open 2-year-old invoices instantly?**
Standard-IA or Glacier Instant Retrieval. Flexible Retrieval and Deep Archive need a restore wait.

**Q4. When is Intelligent-Tiering better than lifecycle rules?**
When the access pattern is unknown or changes; it moves objects automatically based on actual access, avoiding retrieval-fee surprises (small per-object monitoring fee applies).

**Q5. Any traps with lifecycle transitions?**
Minimum size/duration charges, early-deletion fees, retrieval costs, and restore delay for Glacier tiers.

**Q6. Name a cheap cleanup lifecycle rule people forget.**
Abort incomplete multipart uploads after N days.
