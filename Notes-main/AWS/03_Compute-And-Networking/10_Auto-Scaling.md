# 10. Auto Scaling

## Problem
Traffic isn't constant: 100 users at 3 AM, 5,000 at 8 PM, 50,000 in a sale.
| Option | Result |
|---|---|
| Run for the peak all the time | Pay for idle servers |
| Run for the average | Site crashes on sale day |
| Add servers by hand | Too slow, someone must be awake |

## Idea
**Auto Scaling** adds copies when load rises (scale **out**) and removes them when it falls (scale **in**). Rules set once. This is **horizontal scaling** (vertical = bigger machine).
```
3 AM: 2 copies | 8 PM: 6 | Sale: 20 | next day: back to 2
```

## Settings
| Setting | Example | Meaning |
|---|---|---|
| Minimum | 2 | Never below (2 copies across 2 AZs = HA) |
| Desired | 2 | Current target |
| Maximum | 20 | Never above (protects the bill) |
| Policy | Keep avg CPU 60% | Rule that triggers changes |

## Policies
1. **Target tracking** (use first): state a target, AWS does the maths. "Keep CPU at 60%": CPU 85% -> add copies; 20% -> remove. Other targets: ALB **requests per target**, memory.
2. **Step scaling**: CPU 70-85% add 2; >85% add 5.
3. **Scheduled scaling**: known pattern. Daily 7 PM min 6; Black Friday 00:00 min 30.

## Where
| Compute | Feature |
|---|---|
| ECS Fargate (API) | Service Auto Scaling (tasks) |
| EC2 | Auto Scaling Group (instances) |
| Lambda | Automatic (concurrency limits) |
| DynamoDB | On-demand / auto scaling capacity |

## With the rest
```
ALB (public subnets) -- health checks
   +-- API task  API task  API task ... (private subnets, AZ-a + AZ-b)
Auto Scaling watches CloudWatch metrics (CPU / requests)
 -> adds/removes tasks -> new tasks register in the ALB target group
 -> ALB sends traffic after they pass the health check
```
Copies are spread across AZs, so Multi-AZ holds while scaling.

## Production rules
1. **Stateless app**: sessions -> Redis, files -> S3, data -> DB. Otherwise scale-in loses data. **No sticky sessions needed.**
2. **Cooldown / warm-up**: new copies need time (image pull, .NET startup); otherwise over-scaling.
3. **Scale out fast, scale in slowly** (avoid flapping).
4. **Graceful shutdown**: ALB drains connections; handle `SIGTERM`, finish in-flight requests.
5. **Set a sensible maximum** (budget, downstream protection).
6. **DB is the bottleneck**: 20 API copies can overload SQL Server -> connection pooling, read replicas, RDS Proxy, caching.
7. Health checks give **self-healing** (unhealthy copy replaced).
8. For known spikes (flash sale) scale **before** the event; reactive scaling lags minutes.

## HA vs DR
| Term | Meaning | Example |
|---|---|---|
| High availability | Survive small failures automatically, no downtime | 2 copies in 2 AZs, Multi-AZ DB (min=2 gives this) |
| Disaster recovery | Recover from a large failure (region loss, corruption) | Backups / standby in another region, RTO/RPO |

---
# Interview Q&A

**Q1. How do you scale a web tier on AWS?**
Stateless API on Fargate/EC2 across two AZs behind an ALB, with auto scaling (target tracking on CPU or requests per target), min 2, sensible max, scheduled scaling for known peaks.

**Q2. Cart is in the API's memory and a copy is scaled in. What happens?**
Users lose their cart. Keep state outside the app (Redis/DB), making the app stateless.

**Q3. Why minimum 2?**
HA: if one copy or AZ fails the other keeps serving.

**Q4. Target tracking vs step vs scheduled?**
Target tracking keeps a metric near a target automatically; step reacts by severity bands; scheduled changes capacity at known times.

**Q5. Reactive scaling is too slow for a flash sale. What do you do?**
Scheduled scaling or pre-warm before the event, plus load test.

**Q6. Scaling out made the site slower. Why?**
The DB became the bottleneck. Pooling, replicas, caching, RDS Proxy.

**Q7. HA vs DR?**
HA = automatic survival of small failures (multi-AZ). DR = recovery from large failures (region) driven by RTO/RPO.

**Q8. What prevents flapping?**
Cooldowns / warm-up, and scaling in more slowly than out.
