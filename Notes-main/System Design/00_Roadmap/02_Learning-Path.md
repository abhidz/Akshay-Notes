# Learning Path: start to end

Follow the steps from top to bottom. The old [Roadmap Learning](0_RoadMapLearning.md) page is unchanged and still holds the monthly reading ticks.

✅ = notes exist (revise them) · 🟡 = some topics left · ⬜ = still to learn

## Big picture

| Step | Area | Topics with notes | Status |
|---|---|---|---|
| 1 | [Foundations](#step-1) | 3 / 3 | ✅ Notes ready |
| 2 | [Database](#step-2) | 6 / 6 | ✅ Notes ready |
| 3 | [Caching and CDN](#step-3) | 2 / 2 | ✅ Notes ready |
| 4 | [APIs and real-time](#step-4) | 3 / 3 | ✅ Notes ready |
| 5 | [Auth and security](#step-5) | 5 / 5 | ✅ Notes ready |
| 6 | [.NET concurrency](#step-6) | 1 / 1 | ✅ Notes ready |
| 7 | [Messaging](#step-7) | 5 / 5 | ✅ Notes ready |
| 8 | [HTTP resilience](#step-8) | 1 / 1 | ✅ Notes ready |
| 9 | [Observability](#step-9) | 2 / 2 | ✅ Notes ready |
| 10 | [Architecture and distributed theory](#step-10) | 2 / 2 | ✅ Notes ready |
| 11 | [Kubernetes](#step-11) | 1 / 1 | ✅ Notes ready |
| 12 | [AWS](#step-12) | 8 / 14 | 🟡 Some left |
| 13 | [Terraform and Helm](#step-13) | 0 / 2 | ⬜ To learn |
| 14 | [Design problems (HLD)](#step-14) | 0 / 5 | ⬜ To learn |
| 15 | [LLD and decisions](#step-15) | 0 / 4 | ⬜ To learn |
| 16 | [AI essentials](#step-16) | 0 / 11 | ⬜ To learn |

## What to learn next

1. AWS gaps (Step 12): DynamoDB, RDS and cache, messaging, observability, architecture
2. Design problems (Step 14) and LLD (Step 15)
3. Terraform and Helm basics (Step 13)
4. AI essentials (Step 16)

<a id="step-1"></a>

## Step 1: Foundations

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 1.1 | Docker | [Docker: Why, What, How, Crux](../01_Foundations/1_Docker.md)<br>[Docker Deep Dive: Database Separation Discussion](../01_Foundations/2_Docker-Deep-Dive.md) | ✅ |
| 1.2 | Load balancer and proxy | [Load Balancer, nginx, Reverse Proxy, Forward Proxy](../01_Foundations/3_Nginx-LoadBalancer-Proxy.md) | ✅ |
| 1.3 | Estimation | [Back-of-Envelope Estimation](../01_Foundations/24_Back-of-Envelope-Estimation.md) | ✅ |

<a id="step-2"></a>

## Step 2: Database

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 2.1 | Indexes and query plans | [Clustered vs Non-Clustered Index (SQL Server)](../02_Database/1_Clustered-vs-NonClustered-Index.md)<br>[Covering Index and Included Columns (SQL Server)](../02_Database/2_Covering-Index-And-Included-Columns.md)<br>[Selectivity, Seek vs Scan, SARGable Queries (SQL Server)](../02_Database/3_Selectivity-And-Execution-Plans.md) | ✅ |
| 2.2 | Transactions and concurrency | [Statistics, Isolation Levels, Deadlocks (SQL Server)](../02_Database/4_Isolation-Levels-And-Deadlocks.md)<br>[Concurrency: Lost Update, Optimistic vs Pessimistic, rowversion](../02_Database/5_Concurrency-Rowversion.md) | ✅ |
| 2.3 | EF Core and paging | [EF Core N+1 Problem](../02_Database/6_EF-Core-N-Plus-1.md)<br>[Pagination: Offset vs Keyset](../02_Database/7_Pagination-Offset-vs-Keyset.md) | ✅ |
| 2.4 | Choosing a database | [SQL vs NoSQL](../02_Database/11_SQL-vs-NoSQL.md)<br>[Unique ID Generation](../02_Database/12_Unique-ID-Generation.md) | ✅ |
| 2.5 | Scaling the database | [Database Replication (Primary / Replica)](../02_Database/4_Database-Replication.md)<br>[Database Partitioning](../02_Database/15_Database-Partitioning.md)<br>[Database Sharding](../02_Database/16_Database-Sharding.md)<br>[Database Sharding — Cross-Shard Reads (Scatter-Gather)](../02_Database/16_Database-Sharding-CrossShardReads.md)<br>[Database Sharding — Practical POC Plan (Create + Read by key)](../02_Database/16_Database-Sharding-PracticalPOC.md)<br>[Consistent Hashing — Problem & Why Naive Sharding Fails](../02_Database/18_Consistent-Hashing.md)<br>[Consistent Hashing — The Ring Solution (Mechanics, Worked Example)](../02_Database/18_Consistent-Hashing-RingMechanics.md) | ✅ |
| 2.6 | Tenancy, files and search | [Multi-Tenancy](../02_Database/15_Multi-Tenancy.md)<br>[Object Storage (S3 / Azure Blob), Pre-signed URLs, CORS](../02_Database/16_Object-Storage.md)<br>[Search (Inverted Index, Elasticsearch)](../02_Database/17_Search.md) | ✅ |

<a id="step-3"></a>

## Step 3: Caching and CDN

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 3.1 | Redis | [Redis: Why Cache, Basics, Cache-Aside](../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md)<br>[Redis Caching (Cache-Aside)](../03_Caching-And-CDN/5_Redis-Caching.md)<br>[Where Redis cache is used in the EC API](../03_Caching-And-CDN/46_Redis-Cache-In-Our-API.md)<br>[Redis: Cache Stampede and Fixes](../03_Caching-And-CDN/9_Redis-Cache-Stampede.md)<br>[Redis: Eviction, Hot Key, Big Keys](../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md) | ✅ |
| 3.2 | CDN | [CDN (Content Delivery Network)](../03_Caching-And-CDN/28_CDN.md)<br>[CDN in practice: Angular and S3](../03_Caching-And-CDN/47_CDN-Deploy-Angular-And-S3.md) | ✅ |

<a id="step-4"></a>

## Step 4: APIs and real-time

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 4.1 | API styles | [REST vs gRPC vs GraphQL](../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) | ✅ |
| 4.2 | Gateway and rate limiting | [API Gateway (YARP)](../04_APIs-And-Realtime/13_ApiGateway.md)<br>[Rate Limiting](../04_APIs-And-Realtime/14_RateLimiting.md) | ✅ |
| 4.3 | Real-time | [Real-Time: Polling, Long Polling, SSE, WebSocket](../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md)<br>[WebSocket: Scaling, Backplane, Heartbeats, Reconnect, Fan-out](../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md) | ✅ |

<a id="step-5"></a>

## Step 5: Auth and security

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 5.1 | Auth basics | [Auth Roadmap (OAuth2 / OIDC / JWT)](../05_Auth-And-Security/Auth/0_Auth-RoadMap.md)<br>[Auth Foundations: Why Authentication and Authorization Exist](../05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md)<br>[OAuth2 vs OIDC vs JWT (and what must exist at the IdP)](../05_Auth-And-Security/Auth/2_OAuth2-vs-OIDC-vs-JWT.md)<br>[OAuth2 Grant Types (overview: how a Client gets a token)](../05_Auth-And-Security/Auth/3_OAuth2-Grant-Types.md)<br>[Authorization Code + PKCE (Angular / mobile to API)](../05_Auth-And-Security/Auth/4_OAuth2-AuthCode-PKCE.md)<br>[BFF + Authorization Code with `client_secret` (browser to BFF)](../05_Auth-And-Security/Auth/5_OAuth2-BFF-AuthCode-With-Secret.md)<br>[Client Credentials (service to service, no human)](../05_Auth-And-Security/Auth/6_OAuth2-Client-Credentials.md)<br>[Refresh Token (keep the session alive without logging in again)](../05_Auth-And-Security/Auth/7_OAuth2-Refresh-Token.md)<br>[Phase 2: OAuth2 / OIDC / JWT Auth - Implementation Plan](../05_Auth-And-Security/Auth/8_Implementation-Plan.md)<br>[Keycloak Setup: What We Did and Why](../05_Auth-And-Security/Auth/9_Keycloak-Setup.md) | ✅ |
| 5.2 | Browser to API | [Browser to API: Overview and Flow](../05_Auth-And-Security/Auth/1-Browser-To-Api/1_Overview-And-Flow.md)<br>[Demo.Api: JWT Validation](../05_Auth-And-Security/Auth/1-Browser-To-Api/2_Demo-Api-JWT-Validation.md)<br>[Angular: Login with Code + PKCE](../05_Auth-And-Security/Auth/1-Browser-To-Api/3_Angular-Login-PKCE.md)<br>[Authorization: Scope and Role Policies (401 vs 403)](../05_Auth-And-Security/Auth/1-Browser-To-Api/4_Authorization-401-vs-403.md)<br>[Token Expiry and Refresh Token](../05_Auth-And-Security/Auth/1-Browser-To-Api/5_Token-Expiry-And-Refresh.md)<br>[Case Write and Ownership (resource-based authorization)](../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md) | ✅ |
| 5.3 | Browser, BFF, API | [Browser-Bff-Api: Concept and Flow](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/1_Concept-And-Flow.md)<br>[Browser-Bff-Api: Boilerplate (3 apps + YARP)](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/2_Boilerplate-3-Apps-YARP.md)<br>[Browser-Bff-Api: Login, token forwarding, CSRF, refresh](../05_Auth-And-Security/Auth/2-Browser-Bff-Api/3_Login-Token-Forwarding-Csrf-Refresh.md) | ✅ |
| 5.4 | API to API | [Api-To-Api: Overview and Setup](../05_Auth-And-Security/Auth/3-Api-To-Api/1_Overview-And-Setup.md)<br>[Api-To-Api: Worker Code (token cache and DelegatingHandler)](../05_Auth-And-Security/Auth/3-Api-To-Api/2_Worker-Token-Cache-And-Handler.md) | ✅ |
| 5.5 | Security beyond auth | [Security Basics Beyond Auth: Overview](../05_Auth-And-Security/Security-Basics/00_Overview.md)<br>[Broken Access Control (IDOR)](../05_Auth-And-Security/Security-Basics/01_Broken-Access-Control.md)<br>[SQL Injection](../05_Auth-And-Security/Security-Basics/02_SQL-Injection.md)<br>[XSS (Cross-Site Scripting)](../05_Auth-And-Security/Security-Basics/03_XSS.md)<br>[CSRF and Cookies](../05_Auth-And-Security/Security-Basics/04_CSRF-And-Cookies.md)<br>[CORS](../05_Auth-And-Security/Security-Basics/05_CORS.md)<br>[Secrets Handling](../05_Auth-And-Security/Security-Basics/06_Secrets.md)<br>[TLS and Security Headers](../05_Auth-And-Security/Security-Basics/07_TLS-And-Security-Headers.md)<br>[Rate Limiting, Dependency Scanning and WAF](../05_Auth-And-Security/Security-Basics/08_RateLimiting-DependencyScanning-WAF.md) | ✅ |

<a id="step-6"></a>

## Step 6: .NET concurrency

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 6.1 | async, locks, channels | [Concurrency and Multithreading (.NET): Basics](../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md)<br>[Concurrency: Thread Pool Starvation, Race Conditions, and Synchronization Primitives](../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md)<br>[Concurrency: CancellationToken and Channel of T](../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md) | ✅ |

<a id="step-7"></a>

## Step 7: Messaging

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 7.1 | Basics | [MassTransit -> RabbitMQ: what gets created under the hood](../07_Messaging/1_MassTransit-RabbitMQ-Topology.md)<br>[Domain Events](../07_Messaging/4_Domain-Events.md) | ✅ |
| 7.2 | Reliable delivery | [Transactional Outbox Pattern](../07_Messaging/2_Outbox-Pattern.md)<br>[Outbox Pattern: Duplicate Event Processing (Idempotent Consumers)](../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md)<br>[Inbox Pattern and Idempotent Consumers (MassTransit + EF Core)](../07_Messaging/43_Inbox-And-Idempotent-Consumers.md) | ✅ |
| 7.3 | Failures | [Error Queue, DLQ and Retry (consumers only)](../07_Messaging/5_Error-Queue-And-Retry.md)<br>[Retry: Ignore Permanent Errors (transient vs permanent)](../07_Messaging/44_Retry-Ignore-Permanent-Errors.md)<br>[MassTransit Hardening Topics (self-study list)](../07_Messaging/8_MassTransit-Hardening-Topics.md) | ✅ |
| 7.4 | Saga | [Saga V0: Concepts, Philosophy and Thought Process](../07_Messaging/7_Saga-V0-Concepts-And-Philosophy.md)<br>[Orchestration Saga: Customer Onboarding](../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md)<br>[Saga Timeouts (concept only)](../07_Messaging/45_Saga-Timeouts.md)<br>[2PC vs Saga (Distributed Transactions)](../07_Messaging/14_2PC-vs-Saga.md) | ✅ |
| 7.5 | Kafka | [Kafka Basics](../07_Messaging/23_Kafka-Basics.md) | ✅ |

<a id="step-8"></a>

## Step 8: HTTP resilience

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 8.1 | Timeout, retry, breaker | [HTTP Resilience: Intro (What, Why, Problem, Trade-offs)](../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md)<br>[HTTP Resilience: Timeouts](../08_HTTP-Resilience/30_Timeouts.md)<br>[HTTP Resilience: Retry](../08_HTTP-Resilience/31_Retry.md)<br>[HTTP Resilience: Backoff and Jitter](../08_HTTP-Resilience/32_Backoff-And-Jitter.md)<br>[HTTP Resilience: Idempotency and Safe Retries](../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md)<br>[HTTP Resilience: Circuit Breaker](../08_HTTP-Resilience/34_Circuit-Breaker.md)<br>[HTTP Resilience: Bulkhead Isolation](../08_HTTP-Resilience/35_Bulkhead-Isolation.md)<br>[HTTP Resilience: Fallback](../08_HTTP-Resilience/36_Fallback.md)<br>[HTTP Resilience: Rate Limiter, Load Shedding, 429 and Retry-After](../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md)<br>[HTTP Resilience: Combining Policies (Pipeline Order)](../08_HTTP-Resilience/38_Combining-Policies-Pipeline-Order.md)<br>[HTTP Resilience: .NET Implementation (hands-on POC)](../08_HTTP-Resilience/39_DotNet-Implementation-POC.md)<br>[HTTP Resilience: Observability (what to monitor and why)](../08_HTTP-Resilience/40_Observability-Of-Resilience.md)<br>[HTTP Resilience: Testing Resilience (short)](../08_HTTP-Resilience/41_Testing-Resilience.md)<br>[HTTP Resilience: Interview Angle](../08_HTTP-Resilience/42_Interview-Angle.md) | ✅ |

<a id="step-9"></a>

## Step 9: Observability

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 9.1 | Logs, metrics, traces | [Logging 1.0 (Serilog -> Loki -> Grafana)](../09_Observability/7_Logging.md)<br>[CorrelationId (Request Tracing Across Services)](../09_Observability/8_CorrelationId.md)<br>[Metrics (Prometheus)](../09_Observability/9_Metrics.md)<br>[Distributed Tracing (OpenTelemetry + Tempo)](../09_Observability/10_DistributedTracing.md)<br>[Observability (Correlating Logs + Metrics + Traces)](../09_Observability/11_Observability.md) | ✅ |
| 9.2 | SLO and alerting | [SLO, SLI and Alerting](../09_Observability/26_SLO-SLI-And-Alerting.md) | ✅ |

<a id="step-10"></a>

## Step 10: Architecture and distributed theory

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 10.1 | Code architecture | [Onion vs Clean Architecture, and Hexagonal in Short](../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md)<br>[CQRS (Command Query Responsibility Segregation)](../10_Architecture-And-Distributed-Theory/6_CQRS.md)<br>[CQRS + MediatR: Request / Handler Shapes](../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md)<br>[Event Sourcing](../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md) | ✅ |
| 10.2 | Distributed theory | [CAP Theorem — Distributed System Trade-offs](../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md)<br>[Consensus and Leader Election](../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md)<br>[Multi Data Center (Geo Redundancy)](../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md) | ✅ |

<a id="step-11"></a>

## Step 11: Kubernetes

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 11.1 | Kubernetes basics | [Kubernetes basics and Pod](../../Kubernetes/01_Basics-and-Pod.md)<br>[Deployment](../../Kubernetes/02_Deployment.md)<br>[Service and Ingress](../../Kubernetes/03_Service-and-Ingress.md)<br>[ConfigMap and Secret](../../Kubernetes/04_ConfigMap-and-Secret.md)<br>[Health probes](../../Kubernetes/05_Health-Probes.md)<br>[CPU/memory and autoscaling](../../Kubernetes/06_Resources-and-Autoscaling.md)<br>[Rolling, blue-green, canary and rollback](../../Kubernetes/07_Release-Strategies.md)<br>[Troubleshooting](../../Kubernetes/08_Troubleshooting.md)<br>[Deploy a .NET API end to end](../../Kubernetes/09_Deploy-DotNet-API-End-to-End.md) | ✅ |

<a id="step-12"></a>

## Step 12: AWS

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 12.1 | Plan | [AWS 12-Day Interview Plan (3 hrs/day)](../../AWS/00_Roadmap/0_12-Day-Plan.md) | ✅ |
| 12.2 | Fundamentals and IAM | [Region and Availability Zone (AZ)](../../AWS/01_Fundamentals-And-IAM/1_Region-And-AZ.md)<br>[Shared Responsibility Model](../../AWS/01_Fundamentals-And-IAM/2_Shared-Responsibility-Model.md)<br>[IAM: Users, Groups, Roles, Policies](../../AWS/01_Fundamentals-And-IAM/3_IAM-Users-Roles-Policies.md)<br>[Roles vs Access Keys, and how the C# SDK finds credentials](../../AWS/01_Fundamentals-And-IAM/4_Roles-vs-Access-Keys-And-SDK-Credentials.md)<br>[Least Privilege + Day 1 Rapid-Fire Q&A](../../AWS/01_Fundamentals-And-IAM/5_Least-Privilege-And-Day1-QnA.md) | ✅ |
| 12.3 | S3 and CloudFront | [S3 Core Concepts](../../AWS/02_S3-And-CloudFront/1_S3-Core-Concepts.md)<br>[S3 Presigned URLs](../../AWS/02_S3-And-CloudFront/2_S3-Presigned-URLs.md)<br>[S3 Storage Classes and Lifecycle Rules](../../AWS/02_S3-And-CloudFront/3_S3-Storage-Classes-And-Lifecycle.md)<br>[S3 Versioning, Bucket Policy, S3 Events](../../AWS/02_S3-And-CloudFront/4_S3-Versioning-BucketPolicy-Events.md)<br>[CloudFront (CDN) with S3, and Invalidation](../../AWS/02_S3-And-CloudFront/5_CloudFront-With-S3-And-Invalidation.md)<br>[Day 2 Rapid-Fire Q&A (S3 + CloudFront)](../../AWS/02_S3-And-CloudFront/6_Day2-Rapid-Fire-QnA.md) | ✅ |
| 12.4 | Compute and networking | [EC2 Basics and "Where do I host my app?"](../../AWS/03_Compute-And-Networking/1_EC2-Basics-And-Hosting-Decision.md)<br>[VPC Foundations: VPC, CIDR, Subnets](../../AWS/03_Compute-And-Networking/2_VPC-Foundations-CIDR-Subnets.md)<br>[Route Tables](../../AWS/03_Compute-And-Networking/3_Route-Tables.md)<br>[Internet Gateway (IGW) and what "public" means](../../AWS/03_Compute-And-Networking/4_Internet-Gateway-And-Public-Subnet.md)<br>[Private Subnets](../../AWS/03_Compute-And-Networking/5_Private-Subnets.md)<br>[NAT Gateway](../../AWS/03_Compute-And-Networking/6_NAT-Gateway.md)<br>[VPC All Together: Full Design, Flows, Troubleshooting](../../AWS/03_Compute-And-Networking/7_VPC-All-Together-And-Troubleshooting.md)<br>[Security Groups vs NACLs](../../AWS/03_Compute-And-Networking/8_Security-Groups-vs-NACLs.md)<br>[Load Balancers: ALB vs NLB](../../AWS/03_Compute-And-Networking/9_Load-Balancers-ALB-vs-NLB.md)<br>[Auto Scaling](../../AWS/03_Compute-And-Networking/10_Auto-Scaling.md)<br>[Day 3 Wrap-Up: Compute and Networking](../../AWS/03_Compute-And-Networking/11_Day3-Wrap-Up-And-Rapid-Fire-QnA.md) | ✅ |
| 12.5 | Serverless | [What Lambda Is](../../AWS/04_Serverless/1_Lambda-What-It-Is.md)<br>[How Lambda Runs: Cold Start and Concurrency](../../AWS/04_Serverless/2_Lambda-Cold-Start-And-Concurrency.md)<br>[Lambda Limits, When NOT to Use It, Lambda vs Fargate](../../AWS/04_Serverless/3_Lambda-Limits-And-Lambda-vs-Fargate.md)<br>[Lambda in C# / .NET 8](../../AWS/04_Serverless/4_Lambda-In-CSharp-DotNet8.md)<br>[Lambda Settings: IAM Role, Environment Variables, VPC](../../AWS/04_Serverless/5_Lambda-IAM-Role-EnvVars-VPC.md)<br>[API Gateway](../../AWS/04_Serverless/6_API-Gateway.md)<br>[Serverless API Example, When to Use It (and When Not), Day 4 Q&A](../../AWS/04_Serverless/7_Serverless-API-Example-When-To-Use-And-Day4-QnA.md) | ✅ |
| 12.6 | DynamoDB | No notes yet | ⬜ |
| 12.7 | RDS and cache | No notes yet | ⬜ |
| 12.8 | Messaging: SQS, SNS, EventBridge | No notes yet | ⬜ |
| 12.9 | Containers | [Containers on AWS: ECR, ECS, Fargate](../../AWS/08_Containers/1_Containers-On-AWS-ECR-ECS-Fargate.md)<br>[ECS Building Blocks: Task Definition, Task, Service, Cluster](../../AWS/08_Containers/2_ECS-Building-Blocks.md)<br>[Deploying a .NET API on ECS Fargate (end to end)](../../AWS/08_Containers/3_Deploy-DotNet-API-On-ECS-Fargate.md)<br>[ECS vs EKS vs Lambda vs EC2](../../AWS/08_Containers/4_ECS-vs-EKS-vs-Lambda-vs-EC2.md)<br>[EKS Awareness (Kubernetes on AWS)](../../AWS/08_Containers/5_EKS-Awareness.md)<br>[Day 8 Rapid-Fire Q&A (Containers)](../../AWS/08_Containers/6_Day8-Rapid-Fire-QnA.md) | ✅ |
| 12.10 | Security | [Where Do You Store Secrets? Secrets Manager and Parameter Store](../../AWS/09_Security/1_Secrets-Manager-And-Parameter-Store.md)<br>[KMS and Envelope Encryption](../../AWS/09_Security/2_KMS-And-Envelope-Encryption.md)<br>[Cognito: User Pool vs Identity Pool](../../AWS/09_Security/3_Cognito-User-Pool-vs-Identity-Pool.md)<br>[AWS WAF (Web Application Firewall)](../../AWS/09_Security/4_WAF.md) | ✅ |
| 12.11 | Observability and workflows | No notes yet | ⬜ |
| 12.12 | AWS architecture | No notes yet | ⬜ |
| 12.13 | AWS mock interview | No notes yet | ⬜ |
| 12.14 | Summaries | [AWS Interview Q&A for a Senior .NET Full Stack Developer](../../AWS/13_Summaries/AWS-Interview-QnA-DotNet.md)<br>[Deploying a .NET API: ECS + Fargate vs EKS + EC2 Nodes](../../AWS/13_Summaries/Deploy-DotNet-ECS-Fargate-vs-EKS-EC2.md) | ✅ |

<a id="step-13"></a>

## Step 13: Terraform and Helm

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 13.1 | Terraform basics | No notes yet | ⬜ |
| 13.2 | Helm basics | No notes yet | ⬜ |

<a id="step-14"></a>

## Step 14: Design problems (HLD)

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 14.1 | URL shortener | No notes yet | ⬜ |
| 14.2 | Notification system | No notes yet | ⬜ |
| 14.3 | WhatsApp / chat | No notes yet | ⬜ |
| 14.4 | Netflix / video | No notes yet | ⬜ |
| 14.5 | Rate limiter, news feed, payments | No notes yet | ⬜ |

<a id="step-15"></a>

## Step 15: LLD and decisions

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 15.1 | Parking lot | No notes yet | ⬜ |
| 15.2 | Elevator | No notes yet | ⬜ |
| 15.3 | Splitwise | No notes yet | ⬜ |
| 15.4 | Monolith vs microservices, ADR | No notes yet | ⬜ |

<a id="step-16"></a>

## Step 16: AI essentials

| # | Topic | Subtopics (click to open) | Status |
|---|---|---|---|
| 16.1 | LLM basics | No notes yet | ⬜ |
| 16.2 | Prompt engineering | No notes yet | ⬜ |
| 16.3 | RAG | No notes yet | ⬜ |
| 16.4 | Vector databases | No notes yet | ⬜ |
| 16.5 | Fine-tuning vs RAG vs prompting | No notes yet | ⬜ |
| 16.6 | Agents and tool use | No notes yet | ⬜ |
| 16.7 | AI in .NET | No notes yet | ⬜ |
| 16.8 | Evaluation and guardrails | No notes yet | ⬜ |
| 16.9 | Cost, latency, caching | No notes yet | ⬜ |
| 16.10 | AWS Bedrock | No notes yet | ⬜ |
| 16.11 | Mock design: RAG chatbot | No notes yet | ⬜ |

## Revision and reference

### Interview questions and answers

- [Interview Questions by Topic (Questions Only, No Answers)](../13_Interview-Questions-And-Answers/01_Interview-Questions-By-Topic.md)
- [Interview Answers: Index](../13_Interview-Questions-And-Answers/Answers/00_Index.md)
- [Single Server, Docker, Containers: Answers](../13_Interview-Questions-And-Answers/Answers/01_Docker-Containers.md)
- [Scaling, Load Balancer, Reverse Proxy: Answers](../13_Interview-Questions-And-Answers/Answers/02_Scaling-LoadBalancer.md)
- [Database Replication: Answers](../13_Interview-Questions-And-Answers/Answers/03_Database-Replication.md)
- [Caching (Redis): Answers](../13_Interview-Questions-And-Answers/Answers/04_Caching-Redis.md)
- [CQRS and Event Sourcing: Answers](../13_Interview-Questions-And-Answers/Answers/05_CQRS-EventSourcing.md)
- [CDN: Answers](../13_Interview-Questions-And-Answers/Answers/06_CDN.md)
- [Logging, Metrics, Tracing, Observability: Answers](../13_Interview-Questions-And-Answers/Answers/07_Observability.md)
- [SLO, SLI, Alerting: Answers](../13_Interview-Questions-And-Answers/Answers/08_SLO-SLI-Alerting.md)
- [API Gateway and Rate Limiting: Answers](../13_Interview-Questions-And-Answers/Answers/09_ApiGateway-RateLimiting.md)
- [Partitioning, Sharding, Consistent Hashing: Answers](../13_Interview-Questions-And-Answers/Answers/10_Sharding-ConsistentHashing.md)
- [Multi Data Center and CAP: Answers](../13_Interview-Questions-And-Answers/Answers/11_MultiDC-CAP.md)
- [Consensus and Leader Election: Answers](../13_Interview-Questions-And-Answers/Answers/12_Consensus-LeaderElection.md)
- [Authentication and Authorization (OAuth2, OIDC, JWT): Answers](../13_Interview-Questions-And-Answers/Answers/13_Auth-OAuth2-OIDC-JWT.md)
- [Messaging: RabbitMQ, Outbox, Inbox, Saga: Answers](../13_Interview-Questions-And-Answers/Answers/14_Messaging-Outbox-Saga.md)
- [Kafka Basics: Answers](../13_Interview-Questions-And-Answers/Answers/15_Kafka-Basics.md)
- [Estimation, SQL vs NoSQL, Unique IDs: Answers](../13_Interview-Questions-And-Answers/Answers/16_Estimation-SQLvsNoSQL-UniqueIDs.md)
- [Real-Time: Polling, SSE, WebSockets: Answers](../13_Interview-Questions-And-Answers/Answers/17_RealTime-SSE-WebSockets.md)
- [SQL Server Depth: Indexes and Execution Plans: Answers](../13_Interview-Questions-And-Answers/Answers/18_SQLServer-Indexes-ExecutionPlans.md)
- [SQL Server Depth: Transactions, Isolation, Concurrency: Answers](../13_Interview-Questions-And-Answers/Answers/19_SQLServer-Transactions-Isolation.md)
- [EF Core, Pagination, Multi-Tenancy: Answers](../13_Interview-Questions-And-Answers/Answers/20_EFCore-Pagination-MultiTenancy.md)
- [HTTP Resilience: Answers](../13_Interview-Questions-And-Answers/Answers/21_HTTP-Resilience.md)
- [Security Beyond Auth: Answers](../13_Interview-Questions-And-Answers/Answers/22_Security-Beyond-Auth.md)
- [REST vs gRPC vs GraphQL, API Design: Answers](../13_Interview-Questions-And-Answers/Answers/23_REST-gRPC-GraphQL-API-Design.md)
- [Object Storage and Search: Answers](../13_Interview-Questions-And-Answers/Answers/24_ObjectStorage-Search.md)
- [Concurrency and Multithreading in .NET: Answers](../13_Interview-Questions-And-Answers/Answers/25_Concurrency-DotNet.md)
- [Architecture: Onion, Clean, Hexagonal: Answers](../13_Interview-Questions-And-Answers/Answers/26_Architecture-Onion-Clean-Hexagonal.md)
- [Cross-Cutting Experience Questions: Answers](../13_Interview-Questions-And-Answers/Answers/27_Cross-Cutting-Experience.md)

### Trackers, project pages and archive

- [Auth POC: OAuth2 and OpenID Connect with Keycloak, Angular, a BFF and .NET APIs](../../Auth-POC-README.md)
- [E-Commerce Microservices POC](../../ECommerce-Microservices-POC-README.md)
- [Remaining Part](01_Remaining-Part.md)
- [Roadmap Learning](0_RoadMapLearning.md)
- [Production-Grade DDD + MassTransit Roadmap](../Archive/0_ProductionPatternsRoadmap.md)
- [Honest Position Assessment (Oct 2026)](../Archive/9_Honest-Position-Assessment.md)
- [System Design Notes: Index](../INDEX.md)
