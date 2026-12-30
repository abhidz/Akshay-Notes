# Roadmap Learning

This is the one page to track both **what to learn** and **what to read**. The tables below follow the learning order. The last column of every row links to the reading list for that topic, and the **Reading Tracker** at the bottom lists every note, in the same order, with a tick box for each monthly pass.

Planning trackers: [01_Remaining-Part.md](01_Remaining-Part.md) (what is not done yet). Old career and roadmap snapshots are in [../Archive/](../Archive/).

| Sr No | Topic | Practical / Theory | What to Learn | What to Implement in Your Case Management POC | Status | Reading list |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Single Server Setup | ✅ Practical | How a monolithic app works | API + SQL Server running together | ✅ Done (see [1_Docker.md](../01_Foundations/1_Docker.md)) | [#1: 1 note, 15 min](#r1) |
| 2 | Database Separation | ✅ Practical | Why app and DB are separated | API container + SQL container | ✅ Done (see [2_Docker-Deep-Dive.md](../01_Foundations/2_Docker-Deep-Dive.md)) | [#2: 1 note, 20 min](#r2) |
| 3 | Vertical vs Horizontal Scaling | ✅ Practical | Scale Up vs Scale Out | Run 3 API instances | ✅ Done (see [2_Docker-Deep-Dive.md](../01_Foundations/2_Docker-Deep-Dive.md)) | [#2: 1 note, 20 min](#r2) |
| 4 | Load Balancer | ✅ Practical | Request distribution, health checks | Nginx/YARP in front of APIs | ✅ Done (see [3_Nginx-LoadBalancer-Proxy.md](../01_Foundations/3_Nginx-LoadBalancer-Proxy.md)) | [#3: 1 note, 20 min](#r4) |
| 5 | Database Replication | 🟡 Semi Practical | Primary/Replica databases | Write DB + Read DB simulation | ✅ Done (concept only, see [4_Database-Replication.md](../02_Database/4_Database-Replication.md)) | [#4: 1 note, 10 min](#r5) |
| 6 | Redis Caching | ✅ Practical | Cache Aside, TTL, Cache Invalidation | Cache GetCase/GetCases APIs | ✅ Done (GetCase by id, see [5_Redis-Caching.md](../03_Caching-And-CDN/5_Redis-Caching.md)) | [#5 to #8: 4 notes, 45 min](#r6) |
| 7 | CQRS | ✅ Practical | Separate Reads and Writes | Commands → Write DB, Queries → Read DB | ✅ Done (same DB, separate read path, see [6_CQRS.md](../10_Architecture-And-Distributed-Theory/6_CQRS.md)) | [#9 to #11: 3 notes, 30 min](#r7) |
| 8 | CDN | 🟡 Theory | Serving static content globally, cache headers, invalidation | Understand architecture only | ✅ Done (concept only, see [28_CDN.md](../03_Caching-And-CDN/28_CDN.md)) | [#12: 1 note, 15 min](#r8) |
| 9 | Logging | ✅ Practical | Structured logging | Serilog | ✅ Done (Serilog JSON stdout, Alloy, Loki, Grafana, see [7_Logging.md](../09_Observability/7_Logging.md)) | [#13 to #14: 2 notes, 30 min](#r9) |
| 10 | Metrics | ✅ Practical | API health and performance | Prometheus | ✅ Done (ec-api + ec-notification instrumented, Prometheus scraping, Grafana dashboard verified, see [9_Metrics.md](../09_Observability/9_Metrics.md)) | [#15: 1 note, 15 min](#r10) |
| 11 | Distributed Tracing | ✅ Practical | Trace request journey | OpenTelemetry | ✅ Done (ec-api + ec-notification instrumented, Tempo + Grafana, verified cross-service trace, see [10_DistributedTracing.md](../09_Observability/10_DistributedTracing.md)) | [#16: 1 note, 15 min](#r11) |
| 12 | Observability | ✅ Practical | Logs + Metrics + Traces | Grafana dashboards | ✅ Done (concept only — trace-ID-in-logs + Grafana derived fields explained, exemplars assessed as not worth it for this POC, see [11_Observability.md](../09_Observability/11_Observability.md)) | [#17: 1 note, 10 min](#r12) |
| 13 | API Gateway | ✅ Practical | Single entry point | YARP Gateway | ✅ Done (path-based routing to ec-api + sales-api, verified with curl, see [13_ApiGateway.md](../04_APIs-And-Realtime/13_ApiGateway.md)) | [#18: 1 note, 10 min](#r13) |
| 14 | Rate Limiting | ✅ Practical | Prevent abuse | 100 req/min rule | ✅ Done (fixed-window, per-client-IP, `Microsoft.AspNetCore.RateLimiting` in `EC.ApiGateway`, see [14_RateLimiting.md](../04_APIs-And-Realtime/14_RateLimiting.md)) | [#19: 1 note, 30 min](#r14) |
| 15 | Database Partitioning | 🟡 Theory | Split large tables | Concept only | ✅ Done (concept only, see [15_Database-Partitioning.md](../02_Database/15_Database-Partitioning.md)) | [#20: 1 note, 10 min](#r15) |
| 16 | Database Sharding | 🟡 Theory | Scale databases horizontally | Concept only | ✅ Done (concept only, see [16_Database-Sharding.md](../02_Database/16_Database-Sharding.md), [16_Database-Sharding-PracticalPOC.md](../02_Database/16_Database-Sharding-PracticalPOC.md), [16_Database-Sharding-CrossShardReads.md](../02_Database/16_Database-Sharding-CrossShardReads.md)) | [#21 to #23: 3 notes, 20 min](#r16) |
| 17 | Multi Data Center | ❌ Theory | Geo redundancy | Interview discussion only | ✅ Done (concept only, see [17_Multi-Data-Center.md](../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md)) | [#24: 1 note, 5 min](#r17) |
| 18 | Consistent Hashing | ❌ Theory | Request distribution | Concept only | ✅ Done (concept only, see [18_Consistent-Hashing.md](../02_Database/18_Consistent-Hashing.md), [18_Consistent-Hashing-RingMechanics.md](../02_Database/18_Consistent-Hashing-RingMechanics.md)) | [#25 to #26: 2 notes, 20 min](#r18) |
| 19 | CAP Theorem | ❌ Theory | Distributed system trade-offs | Concept only | ✅ Done (concept only, see [19_CAP-Theorem.md](../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md)) | [#27: 1 note, 30 min](#r19) |
| 20 | Stateless API / JWT / OAuth2 / OIDC | ✅ Practical | OAuth2, OIDC, JWT, Refresh Token, PKCE, Service-to-Service Auth | JWT validation, Code + PKCE, BFF login, client credentials, refresh token (in `AuthPoc/` sandbox, `EC.Api` not changed) | ✅ Done (in `AuthPoc/` sandbox, see [Auth/0_Auth-RoadMap.md](../05_Auth-And-Security/Auth/0_Auth-RoadMap.md)) | [#28 to #48: 21 notes, 3.9 hrs](#r20) |
| 23 | Messaging Hardening (**do now**) | ✅ Practical | Inbox, ignore permanent errors, saga timeouts, saga `Ignore`. Skip test harness and tuning for now | Inbox on NotificationService email consumer | ✅ Done, core (inbox implemented in `NotificationService`, see [43_Inbox-And-Idempotent-Consumers.md](../07_Messaging/43_Inbox-And-Idempotent-Consumers.md); other topics concept notes only, see [8_MassTransit-Hardening-Topics.md](../07_Messaging/8_MassTransit-Hardening-Topics.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 24 | Back-of-envelope Estimation | 🟡 Theory | Latency numbers, QPS from DAU, storage, bandwidth, cache sizing, server and shard count. Learn first: every design problem starts here | Estimate for the Case Management POC | ✅ Done (QPS, storage, bandwidth, URL shortener example, see [24_Back-of-Envelope-Estimation.md](../01_Foundations/24_Back-of-Envelope-Estimation.md)). Latency numbers and shard count not covered yet | [#61: 1 note, 10 min](#r24) |
| 25 | SQL vs NoSQL | 🟡 Theory | When each wins, partition key, consistency trade-offs, how to answer in an interview | Why Case Management uses SQL Server | ✅ Done, basics (see [11_SQL-vs-NoSQL.md](../02_Database/11_SQL-vs-NoSQL.md)) | [#62: 1 note, 15 min](#r25) |
| 26 | Unique ID Generation | 🟡 Theory | Auto-increment limits, UUID, Snowflake and similar, ordering, clock issues | Compare with the Guid ids in `BaseEntity` | ✅ Done, basics (see [12_Unique-ID-Generation.md](../02_Database/12_Unique-ID-Generation.md)) | [#63: 1 note, 10 min](#r26) |
| 27 | WebSockets / Real-time | 🟡 Theory | WebSocket vs long polling vs SSE, connection state, scaling, presence. One page | Live case updates (concept only) | ✅ Done (notes 21 and 22 in `APIs-and-Realtime/`) | [#64 to #65: 2 notes, 25 min](#r27) |

## Later (Messaging / MassTransit)

Implemented in the repo already (see notes 1-7 in `System Design/Messaging/`). Remaining deep-dive topics are tracked in [8_MassTransit-Hardening-Topics.md](../07_Messaging/8_MassTransit-Hardening-Topics.md).

| Sr No | Topic | Practical / Theory | What to Learn | What to Implement in Your Case Management POC | Status | Reading list |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | RabbitMQ | ✅ Practical | Async communication without blocking the caller | Already implemented | ✅ Done (MassTransit + RabbitMQ topology, see [1_MassTransit-RabbitMQ-Topology.md](../07_Messaging/1_MassTransit-RabbitMQ-Topology.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 2 | Publish/Subscribe | ✅ Practical | Event-driven systems | CaseCreated event | ✅ Done (domain events to integration events, see [4_Domain-Events.md](../07_Messaging/4_Domain-Events.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 3 | Outbox Pattern | ✅ Practical | Reliable message delivery | Already implemented | ✅ Done (see [2_Outbox-Pattern.md](../07_Messaging/2_Outbox-Pattern.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 4 | Inbox Pattern | ✅ Practical | Idempotent consumers | Inbox on NotificationService email consumer | ✅ Done (inbox on `NotificationService` in its own `notification` schema, dedupe proved with a fixed `MessageId`, see [43_Inbox-And-Idempotent-Consumers.md](../07_Messaging/43_Inbox-And-Idempotent-Consumers.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 5 | Saga Pattern | ✅ Practical | Distributed workflow | Case lifecycle workflow | ✅ Done (customer onboarding saga, see [6_Orchestration-Saga-Customer-Onboarding.md](../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 6 | Messaging Hardening | ✅ Practical | Delayed redelivery, circuit breaker, saga timeouts, inbox for side effects | Inbox on NotificationService email consumer | ✅ Done, core (inbox implemented; ignore permanent errors, saga timeouts, saga `Ignore` are concept notes only; rest skipped on purpose, see [8_MassTransit-Hardening-Topics.md](../07_Messaging/8_MassTransit-Hardening-Topics.md)) | [#49 to #60: 12 notes, 3.1 hrs](#r23) |
| 7 | JWT Security | ✅ Practical | Authentication basics | JWT implementation | ✅ Done in the `AuthPoc/` sandbox (`EC.Api` itself not changed, see [Auth/0_Auth-RoadMap.md](../05_Auth-And-Security/Auth/0_Auth-RoadMap.md)) | [#28 to #48: 21 notes, 3.9 hrs](#r20) |
| 8 | OAuth/OIDC/PKCE | 🟡 Theory | Enterprise authentication flow | Understand flow only | ✅ Done (concepts, see [Auth/2_OAuth2-vs-OIDC-vs-JWT.md](../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md) and notes 3 to 7) | [#28 to #48: 21 notes, 3.9 hrs](#r20) |

## Next Phases (tracking)

Order matters: finish a phase before starting the next. The task checklist for each item is in "Task details" further down this page.

### Phase 1: Fundamentals and messaging hardening (now)

Lives in the main table above, in this learning order: **23** Messaging Hardening, **24** Estimation, **25** SQL vs NoSQL, **26** Unique IDs, **CDN (row 8)**, **27** WebSockets. Finish these before Phase 2.

### Phase 2: Depth (after Phase 1)

| # | Topic | Type | What to cover | Status | Reading list |
| --- | --- | --- | --- | --- | --- |
| P2.1 | Data depth | ✅ Practical | Indexes and execution plans, isolation levels, deadlocks, optimistic vs pessimistic concurrency, EF N+1, keyset pagination, Redis stampede / hot key / eviction | ✅ Done, theory (notes 1 to 10 in `Data/`; practical lab skipped) | [#66 to #73: 8 notes, 1.5 hrs](#p21) |
| P2.2 | HTTP resilience (1 week) | ✅ Practical | Polly (timeout, retry with jitter, circuit breaker, bulkhead), `Idempotency-Key` on `POST /Case`, health endpoints, `ProblemDetails`, API versioning | ✅ Done, core (notes 29 to 42 in `HTTP-Resilience/`, see [INDEX](../INDEX.md); timeout, retry with jitter, breaker, bulkhead, fallback built and tested in `ResiliencePoc/`, not in `EC.Api`; `Idempotency-Key` is notes only; Polly metrics not wired into Grafana; health endpoints and API versioning not covered yet; `ProblemDetails` only used in the POC) | [#74 to #87: 14 notes, 2.9 hrs](#p22) |
| P2.3 | Kafka basics | 🟡 Semi Practical | Topic, partition, offset, consumer groups, ordering by key, delivery semantics, Kafka vs RabbitMQ decision rule | ✅ Done, basics (note 23 in `Messaging/`) | [#88: 1 note, 10 min](#p23) |

### Phase 2b: Smaller gaps (a few hours each, after Phase 2)

| # | Topic | Type | What to cover | Status | Reading list |
| --- | --- | --- | --- | --- | --- |
| P2b.1 | Consensus and leader election | 🟡 Theory | Why consensus is needed, Raft idea (leader, term, majority vote), where it shows up (etcd, Kafka KRaft, SQL Server AG) | ✅ Done, concept only (see [25_Consensus-And-Leader-Election.md](../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md)) | [#89: 1 note, 10 min](#p2b1) |
| P2b.2 | SLO, SLI and alerting | 🟡 Theory | SLI vs SLO vs SLA, error budget, what to alert on (symptoms not causes), alert fatigue. Builds on rows 10 to 12 | ✅ Done, theory (see [26_SLO-SLI-And-Alerting.md](../09_Observability/26_SLO-SLI-And-Alerting.md); alert rules and Grafana panels not built) | [#90: 1 note, 10 min](#p2b2) |
| P2b.3 | Object storage and search | 🟡 Theory | Blob storage (why not in the DB, pre-signed URLs), inverted index and Elasticsearch idea, when to add a search store | ✅ Done, basics (notes [16](../02_Database/16_Object-Storage.md) and [17](../02_Database/17_Search.md) in `Data/`) | [#91 to #92: 2 notes, 25 min](#p2b3) |
| P2b.4 | REST vs gRPC vs GraphQL | 🟡 Theory | What each is good at, when to choose which, versioning and payload trade-offs | ✅ Done (see [13_REST-vs-gRPC-vs-GraphQL.md](../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md)) | [#93: 1 note, 10 min](#p2b4) |
| P2b.5 | Security basics beyond auth | 🟡 Theory | OWASP top 10, SQL injection, XSS, CSRF, secrets handling, least privilege | ✅ Done, theory (notes in [Security Basics/](../05_Auth-And-Security/Security-Basics/00_Overview.md); EC.Api review not done yet) | [#94 to #102: 9 notes, 45 min](#p2b5) |
| P2b.6 | Concurrency and multithreading (.NET) | ✅ Practical | async/await and the thread pool, locks, race conditions, deadlocks in code, `Channel` / producer-consumer, `ConcurrentDictionary` | ✅ Done, theory (notes 18 to 20 in `Concurrency/`; labs skipped) | [#103 to #105: 3 notes, 55 min](#p2b6) |

### Phase 3: Design problems (after Phase 2)

| # | Topic | Type | What to cover | Status | Reading list |
| --- | --- | --- | --- | --- | --- |
| P3.1 | HLD: URL shortener | 🟡 Design | The original "week 8" real examples. Use the 9-point template below | ⬜ Not Done | No notes yet (see [01_Remaining-Part.md](01_Remaining-Part.md)) |
| P3.2 | HLD: Notification system | 🟡 Design | Queues, retries, idempotency (builds on row 23) | ⬜ Not Done | No notes yet (see [01_Remaining-Part.md](01_Remaining-Part.md)) |
| P3.3 | HLD: WhatsApp / chat | 🟡 Design | WebSockets, ordering, delivery receipts, presence (builds on row 27) | ⬜ Not Done | No notes yet (see [01_Remaining-Part.md](01_Remaining-Part.md)) |
| P3.4 | HLD: Netflix / video | 🟡 Design | CDN, blob storage, transcoding (builds on row 8) | ⬜ Not Done | No notes yet (see [01_Remaining-Part.md](01_Remaining-Part.md)) |
| P3.5 | HLD: rate limiter, news feed, payments | 🟡 Design | Distributed rate limiter, fan-out on write vs read, ledger and idempotency | ⬜ Not Done | No notes yet (see [01_Remaining-Part.md](01_Remaining-Part.md)) |
| P3.6 | LLD problems and architecture decisions | 🟡 Design | Parking lot, elevator, Splitwise, monolith vs microservices, ADR | ⬜ Not Done | [#106: 1 note, 25 min](#p36) |

---

## Reading Tracker (every note, in roadmap order)

**106 notes, about 21 hrs per pass.** Read start to end, once a month for 4 months, about 1 hour a day (roughly 20 days a pass). Repetition is what moves this into memory, so do not skip notes in later months. Time assumes slow reading for understanding (100 words a minute).

Status: ⬜ not read, ✅ read. Replace a ⬜ with ✅ in the M1 to M4 columns when you finish a note.

Where a topic has a concept note and a POC note, the concept note is listed first (for example Redis: basics, then the POC, then stampede and eviction).


<a id="r1"></a>
### Row 1: Single server setup

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [Docker: Why, What, How, Crux](../01_Foundations/1_Docker.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 15 min

<a id="r2"></a>
### Rows 2 and 3: Database separation, vertical vs horizontal scaling

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | [Docker Deep Dive: Database Separation Discussion](../01_Foundations/2_Docker-Deep-Dive.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 20 min

<a id="r4"></a>
### Row 4: Load balancer

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | [Load Balancer, nginx, Reverse Proxy, Forward Proxy](../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 20 min

<a id="r5"></a>
### Row 5: Database replication

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | [Database Replication (Primary / Replica)](../02_Database/4_Database-Replication.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r6"></a>
### Row 6: Redis caching

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | [Redis: Why Cache, Basics, Cache-Aside](../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 6 | [Redis Caching (Cache-Aside)](../03_Caching-And-CDN/5_Redis-Caching.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 7 | [Redis: Cache Stampede and Fixes](../03_Caching-And-CDN/9_Redis-Cache-Stampede.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 8 | [Redis: Eviction, Hot Key, Big Keys](../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 45 min

<a id="r7"></a>
### Row 7: CQRS

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 9 | [CQRS (Command Query Responsibility Segregation)](../10_Architecture-And-Distributed-Theory/6_CQRS.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 10 | [CQRS + MediatR: Request / Handler Shapes](../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 11 | [Event Sourcing](../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 30 min

<a id="r8"></a>
### Row 8: CDN

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 12 | [CDN (Content Delivery Network)](../03_Caching-And-CDN/28_CDN.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 15 min

<a id="r9"></a>
### Row 9: Logging

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 13 | [7. Logging 1.0 (Serilog -> Loki -> Grafana)](../09_Observability/7_Logging.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 14 | [8. CorrelationId (Request Tracing Across Services)](../09_Observability/8_CorrelationId.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 30 min

<a id="r10"></a>
### Row 10: Metrics

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 15 | [9. Metrics (Prometheus)](../09_Observability/9_Metrics.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 15 min

<a id="r11"></a>
### Row 11: Distributed tracing

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | [10. Distributed Tracing (OpenTelemetry + Tempo)](../09_Observability/10_DistributedTracing.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 15 min

<a id="r12"></a>
### Row 12: Observability

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 17 | [11. Observability (Correlating Logs + Metrics + Traces)](../09_Observability/11_Observability.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r13"></a>
### Row 13: API gateway

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 18 | [13. API Gateway (YARP)](../04_APIs-And-Realtime/13_ApiGateway.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r14"></a>
### Row 14: Rate limiting

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 19 | [14. Rate Limiting](../04_APIs-And-Realtime/14_RateLimiting.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 30 min

<a id="r15"></a>
### Row 15: Database partitioning

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 20 | [Database Partitioning](../02_Database/15_Database-Partitioning.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r16"></a>
### Row 16: Database sharding

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 21 | [Database Sharding](../02_Database/16_Database-Sharding.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 22 | [Database Sharding — Cross-Shard Reads (Scatter-Gather)](../02_Database/16_Database-Sharding-CrossShardReads.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 23 | [Database Sharding — Practical POC Plan (Create + Read by key)](../02_Database/16_Database-Sharding-PracticalPOC.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 20 min

<a id="r17"></a>
### Row 17: Multi data center

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 24 | [Multi Data Center (Geo Redundancy)](../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 5 min

<a id="r18"></a>
### Row 18: Consistent hashing

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 25 | [Consistent Hashing — Problem & Why Naive Sharding Fails](../02_Database/18_Consistent-Hashing.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 26 | [Consistent Hashing — The Ring Solution (Mechanics, Worked Example)](../02_Database/18_Consistent-Hashing-RingMechanics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 20 min

<a id="r19"></a>
### Row 19: CAP theorem

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 27 | [CAP Theorem — Distributed System Trade-offs](../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 30 min

<a id="r20"></a>
### Row 20 (and Later rows 7, 8): Stateless API, JWT, OAuth2, OIDC (Auth)

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 28 | [Auth Roadmap (OAuth2 / OIDC / JWT)](../05_Auth-And-Security/Auth/0_Auth-RoadMap.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 29 | [Auth Foundations: Why Authentication and Authorization Exist](../05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 30 | [2. OAuth2 vs OIDC vs JWT (and what must exist at the IdP)](../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |
| 31 | [3. OAuth2 Grant Types (overview: how a Client gets a token)](../05_Auth-And-Security/Auth/3_OAuth2-Grant-Types.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 32 | [4. Authorization Code + PKCE (Angular / mobile to API)](../05_Auth-And-Security/Auth/4_OAuth2-AuthCode-PKCE.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 33 | [5. BFF + Authorization Code with `client_secret` (browser to BFF)](../05_Auth-And-Security/Auth/5_OAuth2-BFF-AuthCode-With-Secret.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 34 | [6. Client Credentials (service to service, no human)](../05_Auth-And-Security/Auth/6_OAuth2-Client-Credentials.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 35 | [7. Refresh Token (keep the session alive without logging in again)](../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 36 | [Phase 2: OAuth2 / OIDC / JWT Auth - Implementation Plan](../05_Auth-And-Security/Auth/8_Implementation-Plan.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 37 | [9. Keycloak Setup: What We Did and Why](../05_Auth-And-Security/Auth/9_Keycloak-Setup.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 38 | [1. Browser to API: Overview and Flow](../05_Auth-And-Security/Auth/1-Browser-To-Api/1_Overview-And-Flow.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 39 | [2. Demo.Api: JWT Validation](../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 40 | [3. Angular: Login with Code + PKCE](../05_Auth-And-Security/Auth/1-Browser-To-Api/3_Angular-Login-PKCE.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 41 | [4. Authorization: Scope and Role Policies (401 vs 403)](../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 42 | [5. Token Expiry and Refresh Token](../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 43 | [6. Case Write and Ownership (resource-based authorization)](../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 44 | [1. Browser-Bff-Api: Concept and Flow](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 45 | [2. Browser-Bff-Api: Boilerplate (3 apps + YARP)](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 46 | [3. Browser-Bff-Api: Login, token forwarding, CSRF, refresh](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 47 | [1. Api-To-Api: Overview and Setup](../05_Auth-And-Security/Auth/3-Api-To-Api/1_Overview-And-Setup.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 48 | [2. Api-To-Api: Worker Code (token cache and DelegatingHandler)](../05_Auth-And-Security/Auth/3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 3.9 hrs

<a id="r23"></a>
### Row 23 (and Later rows 1 to 6): Messaging (RabbitMQ, outbox, inbox, saga, hardening)

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 49 | [MassTransit -> RabbitMQ: what gets created under the hood](../07_Messaging/1_MassTransit-RabbitMQ-Topology.md) | 25 | ⬜ | ⬜ | ⬜ | ⬜ |
| 50 | [Domain Events](../07_Messaging/4_Domain-Events.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 51 | [Transactional Outbox Pattern](../07_Messaging/2_Outbox-Pattern.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 52 | [Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)](../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 53 | [Inbox Pattern and Idempotent Consumers (MassTransit + EF Core)](../07_Messaging/43_Inbox-And-Idempotent-Consumers.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 54 | [Orchestration Saga: Customer Onboarding](../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) | 35 | ⬜ | ⬜ | ⬜ | ⬜ |
| 55 | [Saga V0: Concepts, Philosophy and Thought Process](../07_Messaging/7_Saga-V0-Concepts-And-Philosophy.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 56 | [2PC vs Saga (Distributed Transactions)](../07_Messaging/14_2PC-vs-Saga.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 57 | [Error Queue, DLQ and Retry (consumers only)](../07_Messaging/5_Error-Queue-And-Retry.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 58 | [MassTransit Hardening Topics (self-study list)](../07_Messaging/8_MassTransit-Hardening-Topics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 59 | [Retry: Ignore Permanent Errors (transient vs permanent)](../07_Messaging/44_Retry-Ignore-Permanent-Errors.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 60 | [Saga Timeouts (concept only)](../07_Messaging/45_Saga-Timeouts.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 3.1 hrs

<a id="r24"></a>
### Row 24: Back-of-envelope estimation

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 61 | [Back-of-Envelope Estimation](../01_Foundations/24_Back-of-Envelope-Estimation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r25"></a>
### Row 25: SQL vs NoSQL

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 62 | [SQL vs NoSQL](../02_Database/11_SQL-vs-NoSQL.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 15 min

<a id="r26"></a>
### Row 26: Unique ID generation

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 63 | [Unique ID Generation](../02_Database/12_Unique-ID-Generation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="r27"></a>
### Row 27: WebSockets and real-time

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 64 | [Real-Time: Polling, Long Polling, SSE, WebSocket](../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 65 | [WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out](../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 25 min

<a id="p21"></a>
### P2.1: Data depth

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 66 | [Clustered vs Non-Clustered Index (SQL Server)](../02_Database/1_Clustered-vs-NonClustered-Index.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 67 | [Covering Index and Included Columns (SQL Server)](../02_Database/2_Covering-Index-And-Included-Columns.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 68 | [Selectivity, Seek vs Scan, SARGable Queries (SQL Server)](../02_Database/3_Selectivity-And-Execution-Plans.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 69 | [Statistics, Isolation Levels, Deadlocks (SQL Server)](../02_Database/4_Isolation-Levels-And-Deadlocks.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 70 | [Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion](../02_Database/5_Concurrency-Rowversion.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 71 | [EF Core N+1 Problem](../02_Database/6_EF-Core-N-Plus-1.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 72 | [Pagination: Offset vs Keyset](../02_Database/7_Pagination-Offset-vs-Keyset.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 73 | [Multi-Tenancy](../02_Database/15_Multi-Tenancy.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 1.5 hrs

<a id="p22"></a>
### P2.2: HTTP resilience

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 74 | [HTTP Resilience: Intro (What, Why, Problem, Trade-offs)](../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 75 | [HTTP Resilience: Timeouts](../08_HTTP-Resilience/30_Timeouts.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 76 | [HTTP Resilience: Retry](../08_HTTP-Resilience/31_Retry.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 77 | [HTTP Resilience: Backoff and Jitter](../08_HTTP-Resilience/32_Backoff-And-Jitter.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 78 | [HTTP Resilience: Idempotency and Safe Retries](../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |
| 79 | [HTTP Resilience: Circuit Breaker](../08_HTTP-Resilience/34_Circuit-Breaker.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 80 | [HTTP Resilience: Bulkhead Isolation](../08_HTTP-Resilience/35_Bulkhead-Isolation.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 81 | [HTTP Resilience: Fallback](../08_HTTP-Resilience/36_Fallback.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 82 | [HTTP Resilience: Rate Limiter, Load Shedding, 429 and Retry-After](../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 83 | [HTTP Resilience: Combining Policies (Pipeline Order)](../08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 84 | [HTTP Resilience: .NET Implementation (hands-on POC)](../08_HTTP-Resilience/39_DotNet-Implementation-POC.md) | 35 | ⬜ | ⬜ | ⬜ | ⬜ |
| 85 | [HTTP Resilience: Observability (what to monitor and why)](../08_HTTP-Resilience/40_Observability-Of-Resilience.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 86 | [HTTP Resilience: Testing Resilience (short)](../08_HTTP-Resilience/41_Testing-Resilience.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 87 | [HTTP Resilience: Interview Angle](../08_HTTP-Resilience/42_Interview-Angle.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 2.9 hrs

<a id="p23"></a>
### P2.3: Kafka basics

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 88 | [Kafka Basics](../07_Messaging/23_Kafka-Basics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="p2b1"></a>
### P2b.1: Consensus and leader election

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 89 | [Consensus and Leader Election](../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="p2b2"></a>
### P2b.2: SLO, SLI and alerting

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 90 | [SLO, SLI and Alerting](../09_Observability/26_SLO-SLI-And-Alerting.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="p2b3"></a>
### P2b.3: Object storage and search

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 91 | [Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS](../02_Database/16_Object-Storage.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 92 | [Search (Inverted Index, Elasticsearch)](../02_Database/17_Search.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 25 min

<a id="p2b4"></a>
### P2b.4: REST vs gRPC vs GraphQL

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 93 | [REST vs gRPC vs GraphQL](../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 10 min

<a id="p2b5"></a>
### P2b.5: Security basics beyond auth

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 94 | [Security Basics Beyond Auth: Overview](../05_Auth-And-Security/Security-Basics/00_Overview.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 95 | [1. Broken Access Control (IDOR)](../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 96 | [2. SQL Injection](../05_Auth-And-Security/Security-Basics/02_SQL-Injection.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 97 | [3. XSS (Cross-Site Scripting)](../05_Auth-And-Security/Security-Basics/03_XSS.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 98 | [4. CSRF and Cookies](../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 99 | [5. CORS](../05_Auth-And-Security/Security-Basics/05_CORS.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 100 | [6. Secrets Handling](../05_Auth-And-Security/Security-Basics/06_Secrets.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 101 | [7. TLS and Security Headers](../05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 102 | [8. Rate Limiting, Dependency Scanning and WAF](../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 45 min

<a id="p2b6"></a>
### P2b.6: Concurrency and multithreading (.NET)

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 103 | [Concurrency and Multithreading (.NET): Basics](../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 104 | [Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives](../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 105 | [Concurrency: CancellationToken and Channel of T](../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 55 min

<a id="p36"></a>
### P3.6 (prep): LLD and architecture decisions

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 106 | [Onion vs Clean Architecture, and Hexagonal in Short](../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) | 25 | ⬜ | ⬜ | ⬜ | ⬜ |

Topic time: about 25 min


Not study notes, so not in the tracker: [01_Remaining-Part.md](01_Remaining-Part.md) and the archived snapshots in [../Archive/](../Archive/) (`0_ProductionPatternsRoadmap.md`, `9_Honest-Position-Assessment.md`).
