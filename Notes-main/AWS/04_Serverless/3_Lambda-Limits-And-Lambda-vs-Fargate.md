# 3. Lambda Limits, When NOT to Use It, Lambda vs Fargate

(Fargate is covered on Day 8. For now: "a container that keeps running".)

## Key limits
| Limit | Value | Meaning |
|---|---|---|
| Max run time | **15 minutes** | Longer jobs don't fit |
| Memory | 128 MB - 10 GB | CPU scales with memory (128 MB is the minimum setting, not a payload limit) |
| Package | 50 MB zipped / 250 MB unzipped | Container image up to **10 GB** |
| Payload | **6 MB** sync, **256 KB** async | Pass the S3 key, never the file (API Gateway caps bodies at 10 MB) |
| /tmp | 512 MB default, up to 10 GB | Temporary, gone with the environment |
| Concurrency | ~1,000 per region default | Shared, raisable |

## Weak spots
Runs >15 min; state between calls; long-lived connections; always-low latency (cold starts); heavy steady load cheaply.

## When NOT to use Lambda
| Situation | Better |
|---|---|
| Job runs hours | Fargate/ECS task, AWS Batch |
| Steady high constant traffic | Fargate / EC2 (cheaper at scale) |
| Strict latency, no cold starts | Fargate |
| Large existing ASP.NET monolith | Fargate (container) |
| WebSockets / long connections | Fargate (or API Gateway WebSocket + Lambda) |
| GPU / special hardware | EC2 |

## Cost crossover
```
Low / spiky traffic:   Lambda bills only for use      -> cheaper
Constant high traffic: per-ms billing adds up         -> a container running 24/7 is cheaper
```
Idle most of the time -> Lambda. Busy most of the time -> container.

## Lambda vs Fargate
| | Lambda | Fargate |
|---|---|---|
| Unit | Function | Container (whole app) |
| Runs | Only on events | Always on |
| Scaling | Automatic, to zero | Configured (Auto Scaling), min 1-2 |
| Max duration | 15 min | Unlimited |
| Cold start | Yes | No |
| Idle cost | $0 | You pay for running tasks |
| Ops effort | Lowest | Low |
| Existing app | Needs adaptation | Dockerize, run as-is |
| Best for | Event-driven, scheduled, spiky | Steady APIs, long jobs, monoliths |

## E-commerce: use both
```
Core REST API (orders, catalog)  -> Fargate (steady, no cold start)
Thumbnail on upload              -> Lambda
Order confirmation email         -> Lambda (SQS trigger)
Nightly cleanup (5 min)          -> Lambda (scheduled)
2-hour nightly report            -> Fargate task / Batch
```

## Large uploads: presigned URL, not Lambda
50 MB through API Gateway -> Lambda fails on the 6 MB limit. Fix:
```
1. Client -> API (Lambda): "I want to upload"
2. Lambda returns a presigned PUT URL (after authorizing)
3. Client uploads directly to S3 (single PUT up to 5 GB; multipart for larger / >100 MB)
4. S3 ObjectCreated event -> Lambda/SQS processes using the key
```
Keeps transfers off Lambda: no payload limit, no Lambda cost for the transfer.

---
# Interview Q&A

**Q1. Lambda vs Fargate: how do you choose?**
Lambda for event-driven, short, spiky or scheduled work with zero idle cost and no servers. Fargate for steady traffic, latency-sensitive APIs, existing apps, jobs over 15 minutes. In practice both: Fargate for the core API, Lambda for async/event parts.

**Q2. When would you avoid Lambda?**
>15-minute tasks, steady high-volume traffic where a container is cheaper, strict latency without paying for provisioned concurrency, persistent connections or local state.

**Q3. Main Lambda limits?**
15-minute timeout, up to 10 GB memory, 6 MB sync payload, ~1,000 default concurrency, ephemeral /tmp.

**Q4. A 50 MB upload through API Gateway + Lambda fails. Why and fix?**
6 MB payload limit. Use a presigned S3 URL so the client uploads directly, then process via S3 event.

**Q5. 40-minute export job: where?**
Fargate task (or Batch): exceeds Lambda's 15 minutes.

**Q6. Why is a busy Lambda more expensive than a container?**
Per-millisecond billing accumulates under constant load; an always-on task has a flat cost.
