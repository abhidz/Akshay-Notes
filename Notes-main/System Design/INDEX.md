# System Design Notes: Index

Notes are grouped by topic. File numbers are the original learning-order numbers and are kept, so "note 11" in the roadmap still means 11_SQL-vs-NoSQL.md. Start with the roadmap trackers.

## Roadmap and trackers

- [Roadmap Learning + Reading Tracker](00_Roadmap/0_RoadMapLearning.md) (0_RoadMapLearning.md): learning order, status, and every note with monthly read ticks
- [01. Remaining Part](00_Roadmap/01_Remaining-Part.md) (01_Remaining-Part.md): what is not done yet
- Archive (old snapshots, not study notes): [Production-Grade DDD + MassTransit Roadmap](Archive/0_ProductionPatternsRoadmap.md), [Honest Position Assessment (Oct 2026)](Archive/9_Honest-Position-Assessment.md)

## Infrastructure and scaling

- [Docker: Why, What, How, Crux](01_Foundations/1_Docker.md) (1_Docker.md)
- [Docker Deep Dive: Database Separation Discussion](01_Foundations/2_Docker-Deep-Dive.md) (2_Docker-Deep-Dive.md)
- [Load Balancer, nginx, Reverse Proxy, Forward Proxy](01_Foundations/3_Nginx-LoadBalancer-Proxy.md) (3_Nginx-LoadBalancer-Proxy.md)
- [Multi Data Center (Geo Redundancy)](10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md) (17_Multi-Data-Center.md)
- [Consistent Hashing — The Ring Solution (Mechanics, Worked Example)](02_Database/18_Consistent-Hashing-RingMechanics.md) (18_Consistent-Hashing-RingMechanics.md)
- [Consistent Hashing — Problem & Why Naive Sharding Fails](02_Database/18_Consistent-Hashing.md) (18_Consistent-Hashing.md)
- [CAP Theorem — Distributed System Trade-offs](10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md) (19_CAP-Theorem.md)
- [Back-of-Envelope Estimation](01_Foundations/24_Back-of-Envelope-Estimation.md) (24_Back-of-Envelope-Estimation.md)
- [Consensus and Leader Election](10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md) (25_Consensus-And-Leader-Election.md)
- [CDN (Content Delivery Network)](03_Caching-And-CDN/28_CDN.md) (28_CDN.md)
- [CDN in practice: Angular and S3](03_Caching-And-CDN/47_CDN-Deploy-Angular-And-S3.md) (47_CDN-Deploy-Angular-And-S3.md)

## Data, caching and storage

- [Clustered vs Non-Clustered Index (SQL Server)](02_Database/1_Clustered-vs-NonClustered-Index.md) (1_Clustered-vs-NonClustered-Index.md)
- [Covering Index and Included Columns (SQL Server)](02_Database/2_Covering-Index-And-Included-Columns.md) (2_Covering-Index-And-Included-Columns.md)
- [Selectivity, Seek vs Scan, SARGable Queries (SQL Server)](02_Database/3_Selectivity-And-Execution-Plans.md) (3_Selectivity-And-Execution-Plans.md)
- [Database Replication (Primary / Replica)](02_Database/4_Database-Replication.md) (4_Database-Replication.md)
- [Statistics, Isolation Levels, Deadlocks (SQL Server)](02_Database/4_Isolation-Levels-And-Deadlocks.md) (4_Isolation-Levels-And-Deadlocks.md)
- [Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion](02_Database/5_Concurrency-Rowversion.md) (5_Concurrency-Rowversion.md)
- [Redis Caching (Cache-Aside)](03_Caching-And-CDN/5_Redis-Caching.md) (5_Redis-Caching.md)
- [EF Core N+1 Problem](02_Database/6_EF-Core-N-Plus-1.md) (6_EF-Core-N-Plus-1.md)
- [Pagination: Offset vs Keyset](02_Database/7_Pagination-Offset-vs-Keyset.md) (7_Pagination-Offset-vs-Keyset.md)
- [Redis: Why Cache, Basics, Cache-Aside](03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md) (8_Redis-Basics-And-Cache-Aside.md)
- [Redis: Cache Stampede and Fixes](03_Caching-And-CDN/9_Redis-Cache-Stampede.md) (9_Redis-Cache-Stampede.md)
- [Redis: Eviction, Hot Key, Big Keys](03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) (10_Redis-Eviction-HotKey-BigKey.md)
- [SQL vs NoSQL](02_Database/11_SQL-vs-NoSQL.md) (11_SQL-vs-NoSQL.md)
- [Unique ID Generation](02_Database/12_Unique-ID-Generation.md) (12_Unique-ID-Generation.md)
- [2PC vs Saga (Distributed Transactions)](07_Messaging/14_2PC-vs-Saga.md) (14_2PC-vs-Saga.md)
- [Database Partitioning](02_Database/15_Database-Partitioning.md) (15_Database-Partitioning.md)
- [Multi-Tenancy](02_Database/15_Multi-Tenancy.md) (15_Multi-Tenancy.md)
- [Database Sharding — Cross-Shard Reads (Scatter-Gather)](02_Database/16_Database-Sharding-CrossShardReads.md) (16_Database-Sharding-CrossShardReads.md)
- [Database Sharding — Practical POC Plan (Create + Read by key)](02_Database/16_Database-Sharding-PracticalPOC.md) (16_Database-Sharding-PracticalPOC.md)
- [Database Sharding](02_Database/16_Database-Sharding.md) (16_Database-Sharding.md)
- [Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS](02_Database/16_Object-Storage.md) (16_Object-Storage.md)
- [Search (Inverted Index, Elasticsearch)](02_Database/17_Search.md) (17_Search.md)
- [Where Redis cache is used in the EC API](03_Caching-And-CDN/46_Redis-Cache-In-Our-API.md) (46_Redis-Cache-In-Our-API.md)

## Observability and SLOs

- [7. Logging 1.0 (Serilog -> Loki -> Grafana)](09_Observability/7_Logging.md) (7_Logging.md)
- [8. CorrelationId (Request Tracing Across Services)](09_Observability/8_CorrelationId.md) (8_CorrelationId.md)
- [9. Metrics (Prometheus)](09_Observability/9_Metrics.md) (9_Metrics.md)
- [10. Distributed Tracing (OpenTelemetry + Tempo)](09_Observability/10_DistributedTracing.md) (10_DistributedTracing.md)
- [11. Observability (Correlating Logs + Metrics + Traces)](09_Observability/11_Observability.md) (11_Observability.md)
- [SLO, SLI and Alerting](09_Observability/26_SLO-SLI-And-Alerting.md) (26_SLO-SLI-And-Alerting.md)

## APIs, gateway and real-time

- [13. API Gateway (YARP)](04_APIs-And-Realtime/13_ApiGateway.md) (13_ApiGateway.md)
- [REST vs gRPC vs GraphQL](04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) (13_REST-vs-gRPC-vs-GraphQL.md)
- [14. Rate Limiting](04_APIs-And-Realtime/14_RateLimiting.md) (14_RateLimiting.md)
- [Real-Time: Polling, Long Polling, SSE, WebSocket](04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md) (21_Real-Time-Polling-SSE-WebSocket.md)
- [WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out](04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) (22_WebSocket-Scaling-Backplane-And-Reliability.md)

## Messaging (MassTransit, outbox, saga, Kafka)

- [MassTransit -> RabbitMQ: what gets created under the hood](07_Messaging/1_MassTransit-RabbitMQ-Topology.md) (1_MassTransit-RabbitMQ-Topology.md)
- [Transactional Outbox Pattern](07_Messaging/2_Outbox-Pattern.md) (2_Outbox-Pattern.md)
- [Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)](07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (3_Outbox-Pattern-Duplicate-Events.md)
- [Domain Events](07_Messaging/4_Domain-Events.md) (4_Domain-Events.md)
- [Error Queue, DLQ and Retry (consumers only)](07_Messaging/5_Error-Queue-And-Retry.md) (5_Error-Queue-And-Retry.md)
- [Orchestration Saga: Customer Onboarding](07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md) (6_Orchestration-Saga-Customer-Onboarding.md)
- [Saga V0: Concepts, Philosophy and Thought Process](07_Messaging/7_Saga-V0-Concepts-And-Philosophy.md) (7_Saga-V0-Concepts-And-Philosophy.md)
- [MassTransit Hardening Topics (self-study list)](07_Messaging/8_MassTransit-Hardening-Topics.md) (8_MassTransit-Hardening-Topics.md)
- [Inbox Pattern and Idempotent Consumers](07_Messaging/43_Inbox-And-Idempotent-Consumers.md) (43_Inbox-And-Idempotent-Consumers.md)
- [Retry: Ignore Permanent Errors](07_Messaging/44_Retry-Ignore-Permanent-Errors.md) (44_Retry-Ignore-Permanent-Errors.md)
- [Saga Timeouts](07_Messaging/45_Saga-Timeouts.md) (45_Saga-Timeouts.md)
- [Kafka Basics](07_Messaging/23_Kafka-Basics.md) (23_Kafka-Basics.md)

## HTTP Resilience (all 14 topics done)

| # | Subtopic | Status |
| --- | --- | --- |
| 1 | [Intro: why HTTP calls fail, problem, industry, trade-offs](08_HTTP-Resilience/29_HTTP-Resilience-Intro.md) | ✅ |
| 2 | [Timeouts](08_HTTP-Resilience/30_Timeouts.md) | ✅ |
| 3 | [Retry](08_HTTP-Resilience/31_Retry.md) | ✅ |
| 4 | [Backoff and jitter](08_HTTP-Resilience/32_Backoff-And-Jitter.md) | ✅ |
| 5 | [Idempotency and safe retries](08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md) | ✅ |
| 6 | [Circuit breaker](08_HTTP-Resilience/34_Circuit-Breaker.md) | ✅ |
| 7 | [Bulkhead isolation](08_HTTP-Resilience/35_Bulkhead-Isolation.md) | ✅ |
| 8 | [Fallback](08_HTTP-Resilience/36_Fallback.md) | ✅ |
| 9 | [Rate limiter, load shedding, 429 and Retry-After](08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md) | ✅ |
| 10 | [Combining policies (pipeline order)](08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md) | ✅ |
| 11 | [.NET implementation (HttpClientFactory, Polly v8), hands-on POC](08_HTTP-Resilience/39_DotNet-Implementation-POC.md) | ✅ done (steps 0-5 coded; step 6 idempotency key is notes only, see note 33) |
| 12 | [Observability of resilience: what to monitor and why](08_HTTP-Resilience/40_Observability-Of-Resilience.md) | ✅ notes (Polly metrics not wired into Grafana) |
| 13 | [Testing resilience (fault injection)](08_HTTP-Resilience/41_Testing-Resilience.md) | ✅ notes (tested manually, no automated tests built) |
| 14 | [Interview angle](08_HTTP-Resilience/42_Interview-Angle.md) | ✅ |

## Architecture patterns

- [CQRS + MediatR: Request / Handler Shapes](10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md) (6_CQRS-MediatR-Examples.md)
- [CQRS (Command Query Responsibility Segregation)](10_Architecture-And-Distributed-Theory/6_CQRS.md) (6_CQRS.md)
- [Onion vs Clean Architecture, and Hexagonal in Short](10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md) (21_Onion-vs-Clean-Hexagonal.md)
- [Event Sourcing](10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) (27_Event-Sourcing.md)

## Concurrency (.NET)

- [Concurrency and Multithreading (.NET): Basics](06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md) (18_Concurrency-DotNet-Basics.md)
- [Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives](06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md) (19_Concurrency-Starvation-And-Synchronization.md)
- [Concurrency: CancellationToken and Channel of T](06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) (20_Concurrency-CancellationToken-And-Channel.md)

## Security basics beyond auth

- [Security Basics Beyond Auth: Overview](05_Auth-And-Security/Security-Basics/00_Overview.md) (00_Overview.md)
- [1. Broken Access Control (IDOR)](05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md) (01_Broken-Access-Control.md)
- [2. SQL Injection](05_Auth-And-Security/Security-Basics/02_SQL-Injection.md) (02_SQL-Injection.md)
- [3. XSS (Cross-Site Scripting)](05_Auth-And-Security/Security-Basics/03_XSS.md) (03_XSS.md)
- [4. CSRF and Cookies](05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md) (04_CSRF-And-Cookies.md)
- [5. CORS](05_Auth-And-Security/Security-Basics/05_CORS.md) (05_CORS.md)
- [6. Secrets Handling](05_Auth-And-Security/Security-Basics/06_Secrets.md) (06_Secrets.md)
- [7. TLS and Security Headers](05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md) (07_TLS-And-Security-Headers.md)
- [8. Rate Limiting, Dependency Scanning and WAF](05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md) (08_RateLimiting-DependencyScanning-WAF.md)

## Auth (sandbox POC notes)

- [Auth roadmap and index](05_Auth-And-Security/Auth/0_Auth-RoadMap.md). Subfolders: 1-Browser-To-Api, 2-Browser-Bff-Api, 3-Api-To-Api.

## Other

- images/ holds diagrams used by the architecture and logging notes. Messaging/MassTranist-RabbitMQ-Cmd&Event Mapping/ holds the RabbitMQ screenshots.
