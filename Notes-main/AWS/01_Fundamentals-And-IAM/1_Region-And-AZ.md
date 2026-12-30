# 1. Region and Availability Zone (AZ)

## Concept
- **Region**: isolated geographic area (`ap-south-1` Mumbai, `us-east-1` N. Virginia). Fully isolated from other regions.
- **AZ**: one or more separate data centers inside a region (`ap-south-1a`, `1b`, `1c`). Independent power and network, linked by low-latency connections. A region has 3+ AZs.

```
Region: ap-south-1
 ├── AZ ap-south-1a
 ├── AZ ap-south-1b
 └── AZ ap-south-1c
```

## Rule of thumb
**Everything Multi-AZ. Almost nothing Multi-Region.**

## Why Multi-AZ by default
1. AZ-level failures (power, network, cooling, bad deploy) are the common large failure.
2. Cheap and automatic: AZs are a few ms apart, replication is **synchronous** -> no data loss on failover. Cost is about 2x for that resource.
3. No app change needed (except retry on connection failure).

## Example: e-commerce
```
Normal:
 User -> ALB -> API container (AZ-a)
              -> API container (AZ-b)
 RDS Primary (AZ-a) ==sync==> RDS Standby (AZ-b)

AZ-a dies:
 1. ALB health check fails -> traffic goes to AZ-b only; Auto Scaling launches replacements in AZ-b
 2. RDS promotes standby in AZ-b (same DNS endpoint) -> ~60-120 s failover, no data loss
```
.NET must retry on failover:
```csharp
options.UseSqlServer(conn, sql => sql.EnableRetryOnFailure(maxRetryCount: 5));
```

## Why Multi-Region is rare
| Problem | Why |
|---|---|
| Async replication | Regions far apart (Mumbai <-> Virginia ~200 ms) -> lag / possible data loss |
| Writes | Same order written in two regions -> conflicts |
| Cost | 2x+ everything, plus cross-region transfer |
| Complexity | Global routing, config sync, deploy to both, failover testing |
| Rarity | Full-region outage is very rare |

## When to choose what
| Situation | Choice |
|---|---|
| Normal e-commerce, SaaS, internal apps | Single region + Multi-AZ (~95% of systems) |
| Cannot tolerate region outage (banking core, payments, Black Friday scale) | Multi-region |
| Global users needing low latency | Multi-region (CloudFront alone for static content) |
| Legal data in 2 countries | Multi-region |
| Relaxed DR | Single region + backups copied to another region |

## DR strategies (multi-region levels)
| Strategy | Cost | Recovery |
|---|---|---|
| Backup & restore | Low | Hours |
| Pilot light (tiny DB copy running) | Low-Med | Tens of minutes |
| Warm standby (scaled-down full copy) | Medium | Minutes |
| Active-active | Very high | Near zero |

**RTO** = how fast we recover. **RPO** = how much data we can afford to lose.

## Choosing a region
1. Latency (close to users) 2. Compliance / data residency 3. Service availability 4. Cost (`us-east-1` cheapest, gets features first).

## Gotchas
- Cross-AZ data transfer costs money.
- Most resources are regional (S3 bucket, Lambda, DynamoDB table). **IAM is global.**
- In C#, region comes from config / `AWS_REGION`, not hardcoded:
```csharp
var client = new AmazonS3Client(RegionEndpoint.APSouth1);
```

## Interview answers
**Region vs AZ?**
A region is an isolated geographic area. An AZ is one or more data centers inside it with independent power and networking. We deploy across multiple AZs for HA, and go multi-region only for DR or global latency.

**How do you make an app highly available on AWS?**
At least two AZs behind a load balancer, auto scaling, and Multi-AZ databases.

**Single region or multi-region?**
Single region + Multi-AZ for most apps. Multi-region only when the business requires strict RTO/RPO, global users, or compliance, and even then start with pilot light / warm standby before active-active.
