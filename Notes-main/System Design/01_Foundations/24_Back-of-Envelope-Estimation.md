# Back-of-Envelope Estimation

## Piece 1: What it is

Working out **rough numbers on paper in a couple of minutes** to answer: "How big will my system get, and what do I need to handle it?"

- Skip it: you over-build (Kafka for 20 users) or under-build (crash on launch day).
- Do it: you pick the right size and can defend the design with numbers.
- In an interview, it is the first step of any "Design X" question.

We estimate 3 things: **Traffic (QPS)**, **Storage**, **Bandwidth**.

## Piece 2: Traffic (QPS)

**QPS** = queries (requests) per second.

Steps:
1. Users -> daily active users (DAU)
2. DAU x requests per user per day = requests per day
3. Requests per day / 100,000 = average QPS (a day is ~86,400 s, round to 100,000)
4. Average QPS x 2 or 3 = peak QPS

| Fact | Value |
| --- | --- |
| Seconds per day | ~100,000 |
| 1 million requests/day | ~12 req/sec |
| Peak | 2x to 3x average |

### Example: Case Management
- 1,000,000 registered users, 10% active daily -> DAU = 100,000
- 20 requests per user per day -> 2,000,000 requests/day
- Average QPS = 2,000,000 / 100,000 = **20**
- Peak QPS = ~**60**

Conclusion: one API instance and one SQL Server cope easily. The 3 instances behind Nginx are for availability, not load.

Also split **reads vs writes** (e.g. 90% reads): 60 peak QPS = 54 reads + 6 writes. This tells you where a cache helps.

Check: 10M DAU x 20 = 200M requests/day -> 2,000 avg QPS -> 6,000 peak QPS. A .NET API instance handles roughly 500 to 1,000 QPS (measure your own), so you need 6 to 12 instances, a Redis cache and read replicas. Scale changes the design.

## Piece 3: Storage

Steps:
1. New records per day = DAU x writes per user per day
2. Size of one record (bytes)
3. Per day = records x size; per year = x 365 (round to 400)
4. Multiply by replication copies (and ~1.5x for indexes)

| Unit | Bytes |
| --- | --- |
| 1 KB | 10^3 |
| 1 MB | 10^6 |
| 1 GB | 10^9 |
| 1 TB | 10^12 |

### Example: Case Management
- 100,000 DAU, 2 new cases/day each -> 200,000 cases/day
- 1 case row ~ 2 KB (text fields, status, dates, ids)
- Per day = 200,000 x 2 KB = 400 MB
- Per year = 400 MB x 365 = ~146 GB (round to 150 GB)
- 5 years = ~750 GB; with indexes (x1.5) ~ 1.1 TB

Conclusion: fits on one SQL Server. Attachments (files) are the real storage risk: put them in blob storage, not the DB.

Attachments warning: 2 MB file per case x 200,000 cases/day = 400 GB/day. Far bigger than row data -> use blob storage, not SQL.

## Piece 4: Bandwidth

Bandwidth = data moved per second = QPS x size of one response.

| Step | Our numbers |
| --- | --- |
| Peak QPS | 6,000 (10M DAU case) |
| Average response size | 5 KB (JSON list or case) |
| Outgoing | 6,000 x 5 KB = 30 MB/s |
| In bits | 30 MB/s x 8 = 240 Mbps |

Network cards are measured in bits (1 Gbps NIC = ~125 MB/s), so 240 Mbps is fine for one 1 Gbps NIC, but spread across instances anyway.

Gotchas:
- Response size matters: returning full case lists (no paging) can be 100 KB, which is 20x the bandwidth. Use paging and gzip/brotli (JSON compresses 5x to 10x).
- File downloads dominate bandwidth: serve via CDN / blob SAS URLs, not through the API.
- Cost: cloud egress is billed per GB. 30 MB/s = ~2.6 TB/day.

## Estimation cheat sheet
1. QPS = requests/day / 100,000; peak = x3
2. Storage = records/day x size x 365 x 1.5 (indexes) x replicas
3. Bandwidth = peak QPS x response size
4. Compare to what one server handles, then decide: scale out, cache, replicas, blob storage, CDN

## Worked example: URL shortener

Assumptions: 100M new URLs/month, read:write = 100:1, 500 B per record, keep 5 years.

| Step | Calculation | Result |
| --- | --- | --- |
| Writes | 100M / 2.5M s | ~40/s |
| Reads | 40 x 100 | ~4,000/s, peak ~12,000/s |
| Storage | 50 GB/month x 60 = 3 TB, x 1.5 | ~4.5 TB |
| Bandwidth | 12,000 x 0.5 KB | ~6 MB/s (trivial) |
| Key length | 6B URLs over 5 years; base62^6 = 56B | 6 chars ok, 7 safer |
| Cache | 400M reads/day, cache 20% x 500 B | ~40 GB Redis |

Design: LB -> API x N -> Redis (hit) / sharded DB by key hash (miss); separate unique key generator.

Trade-offs:
- Cache: fast reads, protects DB; stale data, extra component.
- Sharding by key hash: handles 4.5 TB; harder queries, painful resharding.
- Random key vs counter: random is unguessable but needs collision check; counter is collision-free but predictable and needs a coordinated generator.
- 301 vs 302: 301 is browser-cached (less load, no click analytics); 302 hits every time.

Beyond the 4 steps: read:write ratio, cache memory (80/20), latency/availability targets, number of servers (peak QPS / per-server capacity).

## Extras beyond the 4 steps

1. **Read:write ratio.** It drives the design, and we used it above.
2. **Memory for the cache.** This is the 80/20 rule shown above.
3. **Latency and availability targets**, such as "redirect under 100 ms, 99.99% uptime". This connects to the SLO topic coming later.
4. **Number of servers.** Peak QPS divided by what one server handles.
