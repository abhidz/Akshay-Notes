# System Design

[Home](README.md) · ✅ notes exist · ⬜ still to learn

## 1. Foundations

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 1.1 | Docker | [Docker: Why, What, How, Crux](../System%20Design/01_Foundations/1_Docker.md)<br>[Docker Deep Dive: Database Separation Discussion](../System%20Design/01_Foundations/2_Docker-Deep-Dive.md) | ✅ |
| 1.2 | Load balancer and proxy | [Load Balancer, nginx, Reverse Proxy, Forward Proxy](../System%20Design/01_Foundations/3_Nginx-LoadBalancer-Proxy.md) | ✅ |
| 1.3 | Estimation | [Back-of-Envelope Estimation](../System%20Design/01_Foundations/24_Back-of-Envelope-Estimation.md) | ✅ |

## 2. Database

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 2.1 | Indexes and query plans | [Clustered vs Non-Clustered Index (SQL Server)](../System%20Design/02_Database/1_Clustered-vs-NonClustered-Index.md)<br>[Covering Index and Included Columns (SQL Server)](../System%20Design/02_Database/2_Covering-Index-And-Included-Columns.md)<br>[Selectivity, Seek vs Scan, SARGable Queries (SQL Server)](../System%20Design/02_Database/3_Selectivity-And-Execution-Plans.md) | ✅ |
| 2.2 | Transactions and concurrency | [Statistics, Isolation Levels, Deadlocks (SQL Server)](../System%20Design/02_Database/4_Isolation-Levels-And-Deadlocks.md)<br>[Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion](../System%20Design/02_Database/5_Concurrency-Rowversion.md) | ✅ |
| 2.3 | EF Core and paging | [EF Core N+1 Problem](../System%20Design/02_Database/6_EF-Core-N-Plus-1.md)<br>[Pagination: Offset vs Keyset](../System%20Design/02_Database/7_Pagination-Offset-vs-Keyset.md) | ✅ |
| 2.4 | Choosing a database | [SQL vs NoSQL](../System%20Design/02_Database/11_SQL-vs-NoSQL.md)<br>[Unique ID Generation](../System%20Design/02_Database/12_Unique-ID-Generation.md) | ✅ |
| 2.5 | Scaling the database | [Database Replication (Primary / Replica)](../System%20Design/02_Database/4_Database-Replication.md)<br>[Database Partitioning](../System%20Design/02_Database/15_Database-Partitioning.md)<br>[Database Sharding](../System%20Design/02_Database/16_Database-Sharding.md)<br>[Database Sharding — Cross-Shard Reads (Scatter-Gather)](../System%20Design/02_Database/16_Database-Sharding-CrossShardReads.md)<br>[Database Sharding — Practical POC Plan (Create + Read by key)](../System%20Design/02_Database/16_Database-Sharding-PracticalPOC.md)<br>[Consistent Hashing — Problem & Why Naive Sharding Fails](../System%20Design/02_Database/18_Consistent-Hashing.md)<br>[Consistent Hashing — The Ring Solution (Mechanics, Worked Example)](../System%20Design/02_Database/18_Consistent-Hashing-RingMechanics.md) | ✅ |
| 2.6 | Tenancy, files and search | [Multi-Tenancy](../System%20Design/02_Database/15_Multi-Tenancy.md)<br>[Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS](../System%20Design/02_Database/16_Object-Storage.md)<br>[Search (Inverted Index, Elasticsearch)](../System%20Design/02_Database/17_Search.md) | ✅ |

## 3. Caching and CDN

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 3.1 | Redis | [Redis: Why Cache, Basics, Cache-Aside](../System%20Design/03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md)<br>[Redis Caching (Cache-Aside)](../System%20Design/03_Caching-And-CDN/5_Redis-Caching.md)<br>[Where Redis cache is used in the EC API](../System%20Design/03_Caching-And-CDN/46_Redis-Cache-In-Our-API.md)<br>[Redis: Cache Stampede and Fixes](../System%20Design/03_Caching-And-CDN/9_Redis-Cache-Stampede.md)<br>[Redis: Eviction, Hot Key, Big Keys](../System%20Design/03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) | ✅ |
| 3.2 | CDN | [CDN (Content Delivery Network)](../System%20Design/03_Caching-And-CDN/28_CDN.md)<br>[CDN in practice: Angular and S3](../System%20Design/03_Caching-And-CDN/47_CDN-Deploy-Angular-And-S3.md) | ✅ |

## 4. APIs and real-time

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 4.1 | API styles | [REST vs gRPC vs GraphQL](../System%20Design/04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) | ✅ |
| 4.2 | Gateway and rate limiting | [API Gateway (YARP)](../System%20Design/04_APIs-And-Realtime/13_ApiGateway.md)<br>[Rate Limiting](../System%20Design/04_APIs-And-Realtime/14_RateLimiting.md) | ✅ |
| 4.3 | Real-time | [Real-Time: Polling, Long Polling, SSE, WebSocket](../System%20Design/04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md)<br>[WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out](../System%20Design/04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) | ✅ |

## 5. Auth and security

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 5.1 | Auth basics | [Auth Roadmap (OAuth2 / OIDC / JWT)](../System%20Design/05_Auth-And-Security/Auth/0_Auth-RoadMap.md)<br>[Auth Foundations: Why Authentication and Authorization Exist](../System%20Design/05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md)<br>[OAuth2 vs OIDC vs JWT (and what must exist at the IdP)](../System%20Design/05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md)<br>[OAuth2 Grant Types (overview: how a Client gets a token)](../System%20Design/05_Auth-And-Security/Auth/3_OAuth2-Grant-Types.md)<br>[Authorization Code + PKCE (Angular / mobile to API)](../System%20Design/05_Auth-And-Security/Auth/4_OAuth2-AuthCode-PKCE.md)<br>[BFF + Authorization Code with `client_secret` (browser to BFF)](../System%20Design/05_Auth-And-Security/Auth/5_OAuth2-BFF-AuthCode-With-Secret.md)<br>[Client Credentials (service to service, no human)](../System%20Design/05_Auth-And-Security/Auth/6_OAuth2-Client-Credentials.md)<br>[Refresh Token (keep the session alive without logging in again)](../System%20Design/05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md)<br>[Phase 2: OAuth2 / OIDC / JWT Auth - Implementation Plan](../System%20Design/05_Auth-And-Security/Auth/8_Implementation-Plan.md)<br>[Keycloak Setup: What We Did and Why](../System%20Design/05_Auth-And-Security/Auth/9_Keycloak-Setup.md) | ✅ |
| 5.2 | Browser to API | [Browser to API: Overview and Flow](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/1_Overview-And-Flow.md)<br>[Demo.Api: JWT Validation](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md)<br>[Angular: Login with Code + PKCE](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/3_Angular-Login-PKCE.md)<br>[Authorization: Scope and Role Policies (401 vs 403)](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md)<br>[Token Expiry and Refresh Token](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md)<br>[Case Write and Ownership (resource-based authorization)](../System%20Design/05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md) | ✅ |
| 5.3 | Browser, BFF, API | [Browser-Bff-Api: Concept and Flow](../System%20Design/05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md)<br>[Browser-Bff-Api: Boilerplate (3 apps + YARP)](../System%20Design/05_Auth-And-Security/Auth/2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md)<br>[Browser-Bff-Api: Login, token forwarding, CSRF, refresh](../System%20Design/05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md) | ✅ |
| 5.4 | API to API | [Api-To-Api: Overview and Setup](../System%20Design/05_Auth-And-Security/Auth/3-Api-To-Api/1_Overview-And-Setup.md)<br>[Api-To-Api: Worker Code (token cache and DelegatingHandler)](../System%20Design/05_Auth-And-Security/Auth/3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md) | ✅ |
| 5.5 | Security beyond auth | [Security Basics Beyond Auth: Overview](../System%20Design/05_Auth-And-Security/Security-Basics/00_Overview.md)<br>[Broken Access Control (IDOR)](../System%20Design/05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md)<br>[SQL Injection](../System%20Design/05_Auth-And-Security/Security-Basics/02_SQL-Injection.md)<br>[XSS (Cross-Site Scripting)](../System%20Design/05_Auth-And-Security/Security-Basics/03_XSS.md)<br>[CSRF and Cookies](../System%20Design/05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md)<br>[CORS](../System%20Design/05_Auth-And-Security/Security-Basics/05_CORS.md)<br>[Secrets Handling](../System%20Design/05_Auth-And-Security/Security-Basics/06_Secrets.md)<br>[TLS and Security Headers](../System%20Design/05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md)<br>[Rate Limiting, Dependency Scanning and WAF](../System%20Design/05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md) | ✅ |

## 6. .NET concurrency

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 6.1 | async, locks, channels | [Concurrency and Multithreading (.NET): Basics](../System%20Design/06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md)<br>[Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives](../System%20Design/06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md)<br>[Concurrency: CancellationToken and Channel of T](../System%20Design/06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) | ✅ |

## 7. Messaging

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 7.1 | Basics | [MassTransit -> RabbitMQ: what gets created under the hood](../System%20Design/07_Messaging/1_MassTransit-RabbitMQ-Topology.md)<br>[Domain Events](../System%20Design/07_Messaging/4_Domain-Events.md) | ✅ |
| 7.2 | Reliable delivery | [Transactional Outbox Pattern](../System%20Design/07_Messaging/2_Outbox-Pattern.md)<br>[Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)](../System%20Design/07_Messaging/3_Outbox-Pattern-Duplicate-Events.md)<br>[Inbox Pattern and Idempotent Consumers (MassTransit + EF Core)](../System%20Design/07_Messaging/43_Inbox-And-Idempotent-Consumers.md) | ✅ |
| 7.3 | Failures | [Error Queue, DLQ and Retry (consumers only)](../System%20Design/07_Messaging/5_Error-Queue-And-Retry.md)<br>[Retry: Ignore Permanent Errors (transient vs permanent)](../System%20Design/07_Messaging/44_Retry-Ignore-Permanent-Errors.md)<br>[MassTransit Hardening Topics (self-study list)](../System%20Design/07_Messaging/8_MassTransit-Hardening-Topics.md) | ✅ |
| 7.4 | Saga | [Saga V0: Concepts, Philosophy and Thought Process](../System%20Design/07_Messaging/7_Saga-V0-Concepts-And-Philosophy.md)<br>[Orchestration Saga: Customer Onboarding](../System%20Design/07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md)<br>[Saga Timeouts (concept only)](../System%20Design/07_Messaging/45_Saga-Timeouts.md)<br>[2PC vs Saga (Distributed Transactions)](../System%20Design/07_Messaging/14_2PC-vs-Saga.md) | ✅ |
| 7.5 | Kafka | [Kafka Basics](../System%20Design/07_Messaging/23_Kafka-Basics.md) | ✅ |

## 8. HTTP resilience

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 8.1 | Timeout, retry, breaker | [HTTP Resilience: Intro (What, Why, Problem, Trade-offs)](../System%20Design/08_HTTP-Resilience/29_HTTP-Resilience-Intro.md)<br>[HTTP Resilience: Timeouts](../System%20Design/08_HTTP-Resilience/30_Timeouts.md)<br>[HTTP Resilience: Retry](../System%20Design/08_HTTP-Resilience/31_Retry.md)<br>[HTTP Resilience: Backoff and Jitter](../System%20Design/08_HTTP-Resilience/32_Backoff-And-Jitter.md)<br>[HTTP Resilience: Idempotency and Safe Retries](../System%20Design/08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md)<br>[HTTP Resilience: Circuit Breaker](../System%20Design/08_HTTP-Resilience/34_Circuit-Breaker.md)<br>[HTTP Resilience: Bulkhead Isolation](../System%20Design/08_HTTP-Resilience/35_Bulkhead-Isolation.md)<br>[HTTP Resilience: Fallback](../System%20Design/08_HTTP-Resilience/36_Fallback.md)<br>[HTTP Resilience: Rate Limiter, Load Shedding, 429 and Retry-After](../System%20Design/08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md)<br>[HTTP Resilience: Combining Policies (Pipeline Order)](../System%20Design/08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md)<br>[HTTP Resilience: .NET Implementation (hands-on POC)](../System%20Design/08_HTTP-Resilience/39_DotNet-Implementation-POC.md)<br>[HTTP Resilience: Observability (what to monitor and why)](../System%20Design/08_HTTP-Resilience/40_Observability-Of-Resilience.md)<br>[HTTP Resilience: Testing Resilience (short)](../System%20Design/08_HTTP-Resilience/41_Testing-Resilience.md)<br>[HTTP Resilience: Interview Angle](../System%20Design/08_HTTP-Resilience/42_Interview-Angle.md) | ✅ |

## 9. Observability

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 9.1 | Logs, metrics, traces | [Logging 1.0 (Serilog -> Loki -> Grafana)](../System%20Design/09_Observability/7_Logging.md)<br>[CorrelationId (Request Tracing Across Services)](../System%20Design/09_Observability/8_CorrelationId.md)<br>[Metrics (Prometheus)](../System%20Design/09_Observability/9_Metrics.md)<br>[Distributed Tracing (OpenTelemetry + Tempo)](../System%20Design/09_Observability/10_DistributedTracing.md)<br>[Observability (Correlating Logs + Metrics + Traces)](../System%20Design/09_Observability/11_Observability.md) | ✅ |
| 9.2 | SLO and alerting | [SLO, SLI and Alerting](../System%20Design/09_Observability/26_SLO-SLI-And-Alerting.md) | ✅ |

## 10. Architecture and distributed theory

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 10.1 | Code architecture | [Onion vs Clean Architecture, and Hexagonal in Short](../System%20Design/10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md)<br>[CQRS (Command Query Responsibility Segregation)](../System%20Design/10_Architecture-And-Distributed-Theory/6_CQRS.md)<br>[CQRS + MediatR: Request / Handler Shapes](../System%20Design/10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md)<br>[Event Sourcing](../System%20Design/10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) | ✅ |
| 10.2 | Distributed theory | [CAP Theorem — Distributed System Trade-offs](../System%20Design/10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md)<br>[Consensus and Leader Election](../System%20Design/10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md)<br>[Multi Data Center (Geo Redundancy)](../System%20Design/10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md) | ✅ |

## 11. Design problems (HLD)

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 11.1 | URL shortener | No notes yet | ⬜ |
| 11.2 | Notification system | No notes yet | ⬜ |
| 11.3 | WhatsApp / chat | No notes yet | ⬜ |
| 11.4 | Netflix / video | No notes yet | ⬜ |
| 11.5 | Rate limiter, news feed, payments | No notes yet | ⬜ |

## 12. LLD and decisions

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 12.1 | Parking lot | No notes yet | ⬜ |
| 12.2 | Elevator | No notes yet | ⬜ |
| 12.3 | Splitwise | No notes yet | ⬜ |
| 12.4 | Monolith vs microservices, ADR | No notes yet | ⬜ |

## 13. Interview questions and answers

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 13.1 | All topics | [Interview Questions by Topic (Questions Only, No Answers)](../System%20Design/13_Interview-Questions-And-Answers/01_Interview-Questions-By-Topic.md)<br>[Interview Answers: Index](../System%20Design/13_Interview-Questions-And-Answers/Answers/00_Index.md)<br>[Single Server, Docker, Containers: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/01_Docker-Containers.md)<br>[Scaling, Load Balancer, Reverse Proxy: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/02_Scaling-LoadBalancer.md)<br>[Database Replication: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/03_Database-Replication.md)<br>[Caching (Redis): Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/04_Caching-Redis.md)<br>[CQRS and Event Sourcing: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/05_CQRS-EventSourcing.md)<br>[CDN: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/06_CDN.md)<br>[Logging, Metrics, Tracing, Observability: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/07_Observability.md)<br>[SLO, SLI, Alerting: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/08_SLO-SLI-Alerting.md)<br>[API Gateway and Rate Limiting: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/09_ApiGateway-RateLimiting.md)<br>[Partitioning, Sharding, Consistent Hashing: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/10_Sharding-ConsistentHashing.md)<br>[Multi Data Center and CAP: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/11_MultiDC-CAP.md)<br>[Consensus and Leader Election: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/12_Consensus-LeaderElection.md)<br>[Authentication and Authorization (OAuth2, OIDC, JWT): Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/13_Auth-OAuth2-OIDC-JWT.md)<br>[Messaging: RabbitMQ, Outbox, Inbox, Saga: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/14_Messaging-Outbox-Saga.md)<br>[Kafka Basics: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/15_Kafka-Basics.md)<br>[Estimation, SQL vs NoSQL, Unique IDs: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/16_Estimation-SQLvsNoSQL-UniqueIDs.md)<br>[Real-Time: Polling, SSE, WebSockets: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/17_RealTime-SSE-WebSockets.md)<br>[SQL Server Depth: Indexes and Execution Plans: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/18_SQLServer-Indexes-ExecutionPlans.md)<br>[SQL Server Depth: Transactions, Isolation, Concurrency: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/19_SQLServer-Transactions-Isolation.md)<br>[EF Core, Pagination, Multi-Tenancy: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/20_EFCore-Pagination-MultiTenancy.md)<br>[HTTP Resilience: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/21_HTTP-Resilience.md)<br>[Security Beyond Auth: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/22_Security-Beyond-Auth.md)<br>[REST vs gRPC vs GraphQL, API Design: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/23_REST-gRPC-GraphQL-API-Design.md)<br>[Object Storage and Search: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/24_ObjectStorage-Search.md)<br>[Concurrency and Multithreading in .NET: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/25_Concurrency-DotNet.md)<br>[Architecture: Onion, Clean, Hexagonal: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/26_Architecture-Onion-Clean-Hexagonal.md)<br>[Cross-Cutting Experience Questions: Answers](../System%20Design/13_Interview-Questions-And-Answers/Answers/27_Cross-Cutting-Experience.md) | ✅ |

## 14. Trackers and archive

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 14.1 | Old pages | [Roadmap Learning](../System%20Design/00_Roadmap/0_RoadMapLearning.md)<br>[Remaining Part](../System%20Design/00_Roadmap/01_Remaining-Part.md)<br>[Production-Grade DDD + MassTransit Roadmap](../System%20Design/Archive/0_ProductionPatternsRoadmap.md)<br>[Honest Position Assessment (Oct 2026)](../System%20Design/Archive/9_Honest-Position-Assessment.md)<br>[System Design Notes: Index](../System%20Design/INDEX.md) | ✅ |

