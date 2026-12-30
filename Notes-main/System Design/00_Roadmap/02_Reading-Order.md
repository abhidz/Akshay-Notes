# Reading Order: read every note, once a month, for 4 months

Read start to end, in this order. Tick the month column when you finish a note. Reading time assumes slow reading for understanding (100 words a minute), not skimming.

**Plan:** read every note, start to end, once a month for 4 months, about 1 hour a day (roughly 20 days a pass). Repetition is what moves this into memory, so do not skip notes in later months. Later passes will simply go faster because the content starts to stick.

Status: ⬜ not read, ✅ read. Replace a ⬜ with ✅ in the M1 to M4 columns.

## Totals

| Part | Notes | Time |
| --- | --- | --- |
| Part 1: Numbers and core trade-offs | 4 | 1.1 hrs |
| Part 2: From one server to a scaled system | 18 | 3.4 hrs |
| Part 3: Database depth | 8 | 1.5 hrs |
| Part 4: Architecture patterns | 4 | 0.9 hrs |
| Part 5: Messaging and distributed workflows | 11 | 2.9 hrs |
| Part 6: APIs and real-time | 5 | 1.2 hrs |
| Part 7: Observability and operations | 6 | 1.3 hrs |
| Part 8: Concurrency (.NET) | 3 | 0.9 hrs |
| Part 9: Security basics | 9 | 0.8 hrs |
| Part 10: Auth (OAuth2, OIDC, JWT, BFF) | 21 | 3.9 hrs |
| **All parts** | **89** | **18 hrs per pass** |

One pass is about 18 hrs. Spread over about 20 reading days a month, that is roughly 54 minutes a day. Passes 2 to 4 should be faster as the notes become familiar.

## Part 1: Numbers and core trade-offs

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [Back-of-Envelope Estimation](../Infrastructure-and-Scaling/24_Back-of-Envelope-Estimation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 2 | [CAP Theorem — Distributed System Trade-offs](../Infrastructure-and-Scaling/19_CAP-Theorem.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |
| 3 | [SQL vs NoSQL](../Data/11_SQL-vs-NoSQL.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 4 | [Unique ID Generation](../Data/12_Unique-ID-Generation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 1.1 hrs

## Part 2: From one server to a scaled system

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | [Docker: Why, What, How, Crux](../Infrastructure-and-Scaling/1_Docker.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 6 | [Docker Deep Dive: Database Separation Discussion](../Infrastructure-and-Scaling/2_Docker-Deep-Dive.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 7 | [Load Balancer, nginx, Reverse Proxy, Forward Proxy](../Infrastructure-and-Scaling/3_Nginx-LoadBalancer-Proxy.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 8 | [Database Replication (Primary / Replica)](../Data/4_Database-Replication.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 9 | [Redis Caching (Cache-Aside)](../Data/5_Redis-Caching.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 10 | [Redis: Why Cache, Basics, Cache-Aside](../Data/8_Redis-Basics-And-Cache-Aside.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 11 | [Redis: Cache Stampede and Fixes](../Data/9_Redis-Cache-Stampede.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 12 | [Redis: Eviction, Hot Key, Big Keys](../Data/10_Redis-Eviction-HotKey-BigKey.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 13 | [Database Partitioning](../Data/15_Database-Partitioning.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 14 | [Database Sharding](../Data/16_Database-Sharding.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 15 | [Database Sharding — Cross-Shard Reads (Scatter-Gather)](../Data/16_Database-Sharding-CrossShardReads.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 16 | [Database Sharding — Practical POC Plan (Create + Read by key)](../Data/16_Database-Sharding-PracticalPOC.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 17 | [Consistent Hashing — Problem & Why Naive Sharding Fails](../Infrastructure-and-Scaling/18_Consistent-Hashing.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 18 | [Consistent Hashing — The Ring Solution (Mechanics, Worked Example)](../Infrastructure-and-Scaling/18_Consistent-Hashing-RingMechanics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 19 | [Multi Data Center (Geo Redundancy)](../Infrastructure-and-Scaling/17_Multi-Data-Center.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 20 | [CDN (Content Delivery Network)](../Infrastructure-and-Scaling/28_CDN.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 21 | [Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS](../Data/16_Object-Storage.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 22 | [Search (Inverted Index, Elasticsearch)](../Data/17_Search.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 3.4 hrs

## Part 3: Database depth

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 23 | [Clustered vs Non-Clustered Index (SQL Server)](../Data/1_Clustered-vs-NonClustered-Index.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 24 | [Covering Index and Included Columns (SQL Server)](../Data/2_Covering-Index-And-Included-Columns.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 25 | [Selectivity, Seek vs Scan, SARGable Queries (SQL Server)](../Data/3_Selectivity-And-Execution-Plans.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 26 | [Statistics, Isolation Levels, Deadlocks (SQL Server)](../Data/4_Isolation-Levels-And-Deadlocks.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 27 | [Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion](../Data/5_Concurrency-Rowversion.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 28 | [EF Core N+1 Problem](../Data/6_EF-Core-N-Plus-1.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 29 | [Pagination: Offset vs Keyset](../Data/7_Pagination-Offset-vs-Keyset.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 30 | [Multi-Tenancy](../Data/15_Multi-Tenancy.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 1.5 hrs

## Part 4: Architecture patterns

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 31 | [CQRS (Command Query Responsibility Segregation)](../Architecture/6_CQRS.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 32 | [CQRS + MediatR: Request / Handler Shapes](../Architecture/6_CQRS-MediatR-Examples.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 33 | [Onion vs Clean Architecture, and Hexagonal in Short](../Architecture/21_Onion-vs-Clean-Hexagonal.md) | 25 | ⬜ | ⬜ | ⬜ | ⬜ |
| 34 | [Event Sourcing](../Architecture/27_Event-Sourcing.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 0.9 hrs

## Part 5: Messaging and distributed workflows

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 35 | [MassTransit -> RabbitMQ: what gets created under the hood](../Messaging/1_MassTransit-RabbitMQ-Topology.md) | 25 | ⬜ | ⬜ | ⬜ | ⬜ |
| 36 | [Transactional Outbox Pattern](../Messaging/2_Outbox-Pattern.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 37 | [Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)](../Messaging/3_Outbox-Pattern-Duplicate-Events.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 38 | [Domain Events](../Messaging/4_Domain-Events.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 39 | [Error Queue, DLQ and Retry (consumers only)](../Messaging/5_Error-Queue-And-Retry.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 40 | [Orchestration Saga: Customer Onboarding](../Messaging/6_Orchestration-Saga-Customer-Onboarding.md) | 35 | ⬜ | ⬜ | ⬜ | ⬜ |
| 41 | [Saga V0: Concepts, Philosophy and Thought Process](../Messaging/7_Saga-V0-Concepts-And-Philosophy.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 42 | [MassTransit Hardening Topics (self-study list)](../Messaging/8_MassTransit-Hardening-Topics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 43 | [Kafka Basics](../Messaging/23_Kafka-Basics.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 44 | [2PC vs Saga (Distributed Transactions)](../Data/14_2PC-vs-Saga.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 45 | [Consensus and Leader Election](../Infrastructure-and-Scaling/25_Consensus-And-Leader-Election.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 2.9 hrs

## Part 6: APIs and real-time

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 46 | [13. API Gateway (YARP)](../APIs-and-Realtime/13_ApiGateway.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 47 | [14. Rate Limiting](../APIs-and-Realtime/14_RateLimiting.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |
| 48 | [REST vs gRPC vs GraphQL](../APIs-and-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 49 | [Real-Time: Polling, Long Polling, SSE, WebSocket](../APIs-and-Realtime/21_Real-Time-Polling-SSE-WebSocket.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 50 | [WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out](../APIs-and-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 1.2 hrs

## Part 7: Observability and operations

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 51 | [7. Logging 1.0 (Serilog -> Loki -> Grafana)](../Observability/7_Logging.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 52 | [8. CorrelationId (Request Tracing Across Services)](../Observability/8_CorrelationId.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 53 | [9. Metrics (Prometheus)](../Observability/9_Metrics.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 54 | [10. Distributed Tracing (OpenTelemetry + Tempo)](../Observability/10_DistributedTracing.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 55 | [11. Observability (Correlating Logs + Metrics + Traces)](../Observability/11_Observability.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 56 | [SLO, SLI and Alerting](../Observability/26_SLO-SLI-And-Alerting.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 1.3 hrs

## Part 8: Concurrency (.NET)

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 57 | [Concurrency and Multithreading (.NET): Basics](../Concurrency/18_Concurrency-DotNet-Basics.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 58 | [Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives](../Concurrency/19_Concurrency-Starvation-And-Synchronization.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 59 | [Concurrency: CancellationToken and Channel of T](../Concurrency/20_Concurrency-CancellationToken-And-Channel.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 0.9 hrs

## Part 9: Security basics

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 60 | [Security Basics Beyond Auth: Overview](../Security%20Basics/00_Overview.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 61 | [1. Broken Access Control (IDOR)](../Security%20Basics/01_Broken-Access-Control.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 62 | [2. SQL Injection](../Security%20Basics/02_SQL-Injection.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 63 | [3. XSS (Cross-Site Scripting)](../Security%20Basics/03_XSS.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 64 | [4. CSRF and Cookies](../Security%20Basics/04_CSRF-And-Cookies.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 65 | [5. CORS](../Security%20Basics/05_CORS.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 66 | [6. Secrets Handling](../Security%20Basics/06_Secrets.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 67 | [7. TLS and Security Headers](../Security%20Basics/07_TLS-And-Security-Headers.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 68 | [8. Rate Limiting, Dependency Scanning and WAF](../Security%20Basics/08_RateLimiting-DependencyScanning-WAF.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 0.8 hrs

## Part 10: Auth (OAuth2, OIDC, JWT, BFF)

| # | Note | Min | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- | --- | --- |
| 69 | [Auth Roadmap (OAuth2 / OIDC / JWT)](../Auth/0_Auth-RoadMap.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 70 | [Auth Foundations: Why Authentication and Authorization Exist](../Auth/1_Why-AuthN-AuthZ.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 71 | [2. OAuth2 vs OIDC vs JWT (and what must exist at the IdP)](../Auth/2_OAuth2-vs-OIDC-vs-JWT.md) | 30 | ⬜ | ⬜ | ⬜ | ⬜ |
| 72 | [3. OAuth2 Grant Types (overview: how a Client gets a token)](../Auth/3_OAuth2-Grant-Types.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 73 | [4. Authorization Code + PKCE (Angular / mobile to API)](../Auth/4_OAuth2-AuthCode-PKCE.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 74 | [5. BFF + Authorization Code with `client_secret` (browser to BFF)](../Auth/5_OAuth2-BFF-AuthCode-With-Secret.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 75 | [6. Client Credentials (service to service, no human)](../Auth/6_OAuth2-Client-Credentials.md) | 20 | ⬜ | ⬜ | ⬜ | ⬜ |
| 76 | [7. Refresh Token (keep the session alive without logging in again)](../Auth/7_OAuth2-Refresh-Token.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 77 | [Phase 2: OAuth2 / OIDC / JWT Auth - Implementation Plan](../Auth/8_Implementation-Plan.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 78 | [9. Keycloak Setup: What We Did and Why](../Auth/9_Keycloak-Setup.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 79 | [1. Browser to API: Overview and Flow](../Auth/1-Browser-To-Api/1_Overview-And-Flow.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 80 | [2. Demo.Api: JWT Validation](../Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 81 | [3. Angular: Login with Code + PKCE](../Auth/1-Browser-To-Api/3_Angular-Login-PKCE.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 82 | [4. Authorization: Scope and Role Policies (401 vs 403)](../Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 83 | [5. Token Expiry and Refresh Token](../Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 84 | [6. Case Write and Ownership (resource-based authorization)](../Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 85 | [1. Browser-Bff-Api: Concept and Flow](../Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |
| 86 | [2. Browser-Bff-Api: Boilerplate (3 apps + YARP)](../Auth/2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 87 | [3. Browser-Bff-Api: Login, token forwarding, CSRF, refresh](../Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md) | 15 | ⬜ | ⬜ | ⬜ | ⬜ |
| 88 | [1. Api-To-Api: Overview and Setup](../Auth/3-Api-To-Api/1_Overview-And-Setup.md) | 10 | ⬜ | ⬜ | ⬜ | ⬜ |
| 89 | [2. Api-To-Api: Worker Code (token cache and DelegatingHandler)](../Auth/3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md) | 5 | ⬜ | ⬜ | ⬜ | ⬜ |

Part time: about 3.9 hrs

Not included on purpose: the planning documents in `00_Roadmap/` (`0_RoadMapLearning.md`, `01_Remaining-Part.md`, `0_ProductionPatternsRoadmap.md`, `9_Honest-Position-Assessment.md`). They are trackers and dated snapshots, not study notes.
