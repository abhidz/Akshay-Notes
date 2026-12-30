# Interview Questions by Topic (Questions Only, No Answers)

**Target:** Senior / Lead / Staff .NET engineer (11 yrs), product companies below FAANG/MAANG, above services and mid-size product firms. Think: Atlassian-tier India offices, Razorpay, Freshworks, Zoho, Postman, Swiggy, Zomato, Flipkart-tier teams, fintech scale-ups, SaaS unicorns.

**Covers:** every topic marked done in [0_RoadMapLearning.md](../00_Roadmap/0_RoadMapLearning.md). Design problems (Phase 3) are not done yet, so they are not included.

**How these are written:** the way real interviewers ask, as scenarios, "why did you", "what breaks if", and "how would you debug". Few textbook "what is X" questions, because at 11 years that is the warm-up, not the interview.

**How to use:** answer each one out loud in 2 minutes. If you cannot, open the linked note. Questions marked 🔥 come up in almost every loop. Questions marked 🧠 are follow-up traps.

---

## 1. Single Server, Docker, Containers
Notes: [1_Docker](../01_Foundations/1_Docker.md), [2_Docker-Deep-Dive](../01_Foundations/2_Docker-Deep-Dive.md)

1. 🔥 Your monolith runs on one VM and traffic is growing. Walk me through the order in which you would scale it and what you measure before each step.
2. A container works on your machine and crashes in the cluster with no useful log. How do you investigate?
3. Why would you not run SQL Server in a container in production, and when is it fine?
4. How do you keep image size and build time down for a .NET service? What does your Dockerfile look like?
5. Your container gets OOM-killed. How do .NET GC and container memory limits interact?
6. How do you handle config and secrets so the same image runs in dev, test and prod?
7. 🧠 Containers are stateless by design. Where does your service keep state, and what breaks when the container is replaced?
8. Explain a rolling deployment of an API with zero downtime. What happens to in-flight requests?

## 2. Scaling, Load Balancer, Reverse Proxy
Notes: [3_Nginx-LoadBalancer-Proxy](../01_Foundations/3_Nginx-LoadBalancer-Proxy.md)

1. 🔥 You scaled from 1 to 3 API instances and users now get randomly logged out. What went wrong?
2. Round robin vs least connections vs IP hash: which one for a long-running request workload and why?
3. How does a load balancer decide an instance is unhealthy, and what is wrong with a health check that only returns 200 from `/health`?
4. Layer 4 vs layer 7 load balancing: when do you pick each?
5. Where do you terminate TLS and why?
6. The load balancer itself is a single point of failure. How do you remove that?
7. 🧠 A slow instance is not down, only slow. What does your load balancer do and what should it do?
8. Vertical vs horizontal scaling for a stateful service (a SQL database or a cache). What changes?

## 3. Database Replication
Notes: [4_Database-Replication](../02_Database/4_Database-Replication.md)

1. 🔥 A user updates their profile and the next page load shows the old data. You use read replicas. Explain and fix.
2. How do you decide which queries are allowed to go to a replica?
3. Replica lag is 30 seconds during a batch job. What breaks in your system and how do you protect it?
4. Sync vs async replication: what are you trading, and which would you pick for payments?
5. Primary fails. Walk through failover. How is data loss decided?
6. 🧠 Can replication give you scalability for writes? Why or why not?
7. How do you test that your app is correct under replica lag?

## 4. Caching (Redis)
Notes: [8_Redis-Basics](../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md), [5_Redis-Caching](../03_Caching-And-CDN/5_Redis-Caching.md), [9_Redis-Cache-Stampede](../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [10_Redis-Eviction-HotKey-BigKey](../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md)

1. 🔥 Design the cache for a "get product by id" endpoint with 50k req/sec. What is the key, TTL, and invalidation story?
2. 🔥 A popular key expires and the database falls over. What happened and how do you prevent it?
3. Cache-aside vs write-through vs write-behind: where have you used each and what went wrong?
4. How do you keep cache and database consistent when two services update the same entity?
5. One Redis key gets 80% of traffic and one shard is melting. What do you do?
6. Redis memory is full. What does it do, and what should your eviction policy be?
7. Someone caches a 5 MB object per user. What problems do you foresee?
8. 🧠 What should never be cached?
9. Cache penetration (requests for keys that do not exist): how do you handle it?
10. Redis goes down entirely. Does your app go down? How should it behave?
11. How do you cache a list or search result (not a single entity) and invalidate it correctly?
12. Local in-memory cache vs distributed cache: how do you choose, and how do you combine them?

## 5. CQRS and Event Sourcing
Notes: [6_CQRS](../10_Architecture-And-Distributed-Theory/6_CQRS.md), [6_CQRS-MediatR-Examples](../10_Architecture-And-Distributed-Theory/6_CQRS-MediatR-Examples.md), [27_Event-Sourcing](../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md)

1. 🔥 You used CQRS in your project. Why? What would have been wrong with a plain service layer?
2. When is CQRS over-engineering? Give me a case where you would refuse it.
3. Same database, separate read model, vs separate read database: what does each buy you and cost you?
4. How do you keep a read model in sync and what does the user see during the gap?
5. MediatR pipeline behaviors: what cross-cutting concerns do you put there and what do you keep out?
6. 🧠 Where do transactions and validation sit in a command pipeline?
7. When would you use event sourcing and when would you absolutely not?
8. How do you fix a bug in event-sourced data when a past event was wrong?
9. How do you query "current state" fast in an event-sourced system?
10. How do you version events when the schema changes?

## 6. CDN
Notes: [28_CDN](../03_Caching-And-CDN/28_CDN.md)

1. You deployed a new JS bundle and half the users still see the old one. Why, and how do you stop it from happening?
2. What do you put on a CDN and what must never go on one?
3. How do cache headers (`Cache-Control`, `ETag`, `s-maxage`) decide what the CDN does?
4. Purge vs versioned URLs: which and why?
5. How do you serve private, user-specific files through a CDN safely?
6. 🧠 Can a CDN help with a dynamic API? How?

## 7. Logging, Metrics, Tracing, Observability
Notes: [7_Logging](../09_Observability/7_Logging.md), [8_CorrelationId](../09_Observability/8_CorrelationId.md), [9_Metrics](../09_Observability/9_Metrics.md), [10_DistributedTracing](../09_Observability/10_DistributedTracing.md), [11_Observability](../09_Observability/11_Observability.md)

1. 🔥 A customer says "my request failed at 2 pm yesterday". Starting from nothing, how do you find out why?
2. Structured logging vs plain text: why does it matter at scale, and what do you never log?
3. How does a correlation / trace id travel across HTTP calls and across a message broker?
4. Logging cost is exploding. What do you cut and what do you keep?
5. Counter vs gauge vs histogram: give me a real metric for each in your API.
6. Why are averages a bad latency metric? What do you track instead?
7. What is high-cardinality labeling and how did it take down (or could take down) Prometheus?
8. 🔥 Which metrics would you put on the first dashboard for a new API?
9. Sampling traces: head vs tail sampling. What do you lose with each?
10. Logs, metrics, traces: which one tells you something is wrong, and which one tells you why?
11. A request is slow but no single service looks slow. How do traces help find it?
12. 🧠 How do you instrument a background consumer, where there is no incoming HTTP request?

## 8. SLO, SLI, Alerting
Notes: [26_SLO-SLI-And-Alerting](../09_Observability/26_SLO-SLI-And-Alerting.md)

1. 🔥 What SLIs and SLOs would you define for the checkout API?
2. Explain an error budget and what a team should do when it is spent.
3. What do you alert on: CPU at 90% or error rate? Why?
4. The on-call gets 200 alerts a week and ignores them. How do you fix the alerting?
5. How do you set an SLO that is neither too loose nor impossible?
6. 🧠 A dependency has 99.9% availability. What is the best SLO you can promise for a service that calls three such dependencies?

## 9. API Gateway and Rate Limiting
Notes: [13_ApiGateway](../04_APIs-And-Realtime/13_ApiGateway.md), [14_RateLimiting](../04_APIs-And-Realtime/14_RateLimiting.md)

1. 🔥 Which concerns belong in the gateway and which must stay in each service?
2. The gateway is now a bottleneck and a single point of failure. What do you do?
3. Fixed window, sliding window, token bucket, leaky bucket: pick for a public API and justify.
4. Fixed-window rate limiting has a burst problem at the window edge. Show me.
5. Per-IP rate limiting breaks for users behind a corporate NAT. What do you use instead?
6. Your rate limiter keeps counters in memory per instance. With 5 instances, what is the real limit and how do you fix it?
7. What do you return when a request is limited, and what should well-behaved clients do?
8. 🧠 Gateway vs BFF vs service mesh: where does each fit?
9. How does the gateway authenticate, and does the downstream service still validate the token?

## 10. Partitioning, Sharding, Consistent Hashing
Notes: [15_Database-Partitioning](../02_Database/15_Database-Partitioning.md), [16_Database-Sharding](../02_Database/16_Database-Sharding.md), [CrossShardReads](../02_Database/16_Database-Sharding-CrossShardReads.md), [18_Consistent-Hashing](../02_Database/18_Consistent-Hashing.md)

1. 🔥 Your orders table has 2 billion rows and queries are slow. Before sharding, what do you try?
2. Partitioning vs sharding: what problem does each solve?
3. 🔥 How do you choose a shard key? What makes a bad one?
4. Hot shard: one tenant is 40% of traffic. What do you do?
5. A query needs data from many shards. How is it executed and what does it cost?
6. How do you do a transaction across shards?
7. Resharding with zero downtime: how?
8. Why does `hash(key) % N` fail when you add a server, and how does consistent hashing fix it?
9. What are virtual nodes and what problem do they solve?
10. 🧠 Where do you see consistent hashing in real systems (caches, load balancers, databases)?
11. Time-based partitioning for an audit log: how do you archive and drop old data with no downtime?

## 11. Multi Data Center and CAP
Notes: [17_Multi-Data-Center](../10_Architecture-And-Distributed-Theory/17_Multi-Data-Center.md), [19_CAP-Theorem](../10_Architecture-And-Distributed-Theory/19_CAP-Theorem.md)

1. 🔥 Explain CAP with a real decision you made or would make. Do not recite the triangle.
2. Active-passive vs active-active across regions: what makes active-active hard?
3. Define RPO and RTO. What numbers would you target for a payments system and what does it cost?
4. A region goes down. What happens to users and data, step by step?
5. How do you resolve conflicting writes from two regions?
6. Is a single-region SQL Server with an Always On group CP or AP? Explain.
7. 🧠 CAP says pick two. Why is that misleading in practice? (PACELC)
8. Data residency rules say EU data must stay in the EU. How does that change your architecture?

## 12. Consensus and Leader Election
Notes: [25_Consensus-And-Leader-Election](../10_Architecture-And-Distributed-Theory/25_Consensus-And-Leader-Election.md)

1. You run a scheduled job on 5 instances and it must run only once. How?
2. How does a cluster pick a leader and what stops two leaders existing at once (split brain)?
3. Why do clusters use odd numbers of nodes (3, 5)?
4. What happens to a Raft cluster during a network partition?
5. 🧠 A distributed lock with Redis: what can go wrong and what are fencing tokens?
6. Where do you rely on consensus in your stack without writing it yourself?

## 13. Authentication and Authorization (OAuth2, OIDC, JWT)
Notes: [Auth/](../05_Auth-And-Security/Auth/0_Auth-RoadMap.md)

1. 🔥 Explain OAuth2 vs OIDC vs JWT to a developer who mixes them up.
2. 🔥 Why Authorization Code with PKCE for a SPA, and why not the implicit flow?
3. What is the BFF pattern and why do many teams keep tokens out of the browser?
4. A JWT is stolen. How do you revoke it, given the API validates it without calling the IdP?
5. Access token lifetime and refresh token handling: what are your choices and trade-offs?
6. What exactly does your API validate in a JWT (issuer, audience, signature, expiry, clock skew)?
7. 401 vs 403: give me an example where choosing the wrong one leaks information.
8. Service-to-service calls: client credentials vs forwarding the user token. When is each correct?
9. Resource-based authorization: a user can edit only their own cases. Where is that rule enforced and how do you avoid IDOR?
10. 🧠 Where is the signing key, how do you rotate it, and what does your API do during rotation (JWKS)?
11. Scopes vs roles vs claims vs policies in ASP.NET Core: how do you model permissions for a multi-tenant SaaS?
12. Refresh token reuse detection: what is it and why does it matter?
13. Single sign-on across several of your apps: how does it work end to end?

## 14. Messaging: RabbitMQ, Outbox, Inbox, Saga
Notes: [Messaging/](../07_Messaging/1_MassTransit-RabbitMQ-Topology.md), [14_2PC-vs-Saga](../07_Messaging/14_2PC-vs-Saga.md)

1. 🔥 You save to the database and publish an event. The publish fails after the commit. What is the bug and how do you fix it?
2. 🔥 Explain the outbox pattern. What guarantee does it give, and what does it not?
3. Consumers receive the same message twice. How do you make processing idempotent?
4. Outbox vs inbox: why do you need both?
5. How do you order messages when you have competing consumers?
6. A poison message keeps failing. Walk through retries, the error queue and what the team does next.
7. Transient vs permanent errors: how do you tell them apart in code and why does it matter?
8. 🔥 Orchestration vs choreography saga: when do you choose each?
9. A saga step fails halfway through. How do compensating actions work and what if the compensation fails?
10. Saga timeouts: what happens when a step never replies?
11. 2PC vs saga: why do microservices avoid distributed transactions?
12. 🧠 "Exactly once delivery" – is it possible? What do you actually build?
13. At-most-once, at-least-once, exactly-once: which for emails, payments, and analytics?
14. Domain events vs integration events: where is the boundary?
15. How do you change the schema of an event without breaking old consumers?
16. Queue depth is growing. How do you diagnose and fix it?
17. How do you handle a consumer that must call a slow third-party API?
18. 🧠 Why did you pick RabbitMQ and not Kafka for this? When would you switch?

## 15. Kafka Basics
Notes: [23_Kafka-Basics](../07_Messaging/23_Kafka-Basics.md)

1. 🔥 How does Kafka guarantee ordering and what is the role of the partition key?
2. You have 3 partitions and 10 consumers in a group. What happens?
3. Consumer lag is growing. List the causes in the order you would check them.
4. Offset commit strategies: what duplicates or losses can each cause?
5. Kafka vs RabbitMQ vs a cloud queue: decision rule.
6. How do you get effectively-once processing with Kafka?
7. A key is skewed and one partition is overloaded. What do you do?
8. Retention and replay: when is replaying useful and dangerous?
9. 🧠 How do you choose the number of partitions and what happens when you want to change it later?

## 16. Estimation, SQL vs NoSQL, Unique IDs
Notes: [24_Back-of-Envelope](../01_Foundations/24_Back-of-Envelope-Estimation.md), [11_SQL-vs-NoSQL](../02_Database/11_SQL-vs-NoSQL.md), [12_Unique-ID-Generation](../02_Database/12_Unique-ID-Generation.md)

1. 🔥 10 million daily active users each make 20 requests. Estimate peak QPS, storage per year and bandwidth. State your assumptions.
2. How many app servers and database shards would that need, roughly?
3. Which latency numbers do you keep in your head (memory, SSD, same-DC network, cross-region) and how do they shape a design?
4. 🔥 When would you pick NoSQL over SQL Server? Give a case where you would choose SQL even at scale.
5. Document vs key-value vs wide-column vs graph: one use case each.
6. How does the partition key choice differ between DynamoDB / Cosmos DB and SQL sharding?
7. You migrated a table from `int identity` to `Guid`. What happens to index fragmentation and performance, and what would you use instead?
8. Auto-increment, UUID v4, ULID, Snowflake: compare on ordering, size, collisions and index behavior.
9. How does a Snowflake-style id generator behave when the clock moves backwards?
10. 🧠 How would you generate unique, non-guessable, short ids (like a URL shortener)?

## 17. Real-Time: Polling, SSE, WebSockets
Notes: [21_Real-Time](../04_APIs-And-Realtime/21_Real-Time-Polling-SSE-WebSocket.md), [22_WebSocket-Scaling](../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md)

1. 🔥 Polling, long polling, SSE, WebSocket: pick one for live order tracking and justify.
2. You have 4 servers and a user connected to server A. An event happens on server B. How does the user get it?
3. What is a backplane and what are its limits?
4. A million concurrent connections: what do you worry about (memory, file descriptors, load balancer)?
5. Mobile clients drop and reconnect constantly. How do you avoid losing messages?
6. How do heartbeats work and what do they detect?
7. How do you authenticate a WebSocket and handle token expiry on a long-lived connection?
8. 🧠 Deploying a new version drops all connections at once. What happens and how do you soften it?

## 18. SQL Server Depth: Indexes and Execution Plans
Notes: [1_Clustered-vs-NonClustered](../02_Database/1_Clustered-vs-NonClustered-Index.md), [2_Covering-Index](../02_Database/2_Covering-Index-And-Included-Columns.md), [3_Selectivity-And-Execution-Plans](../02_Database/3_Selectivity-And-Execution-Plans.md)

1. 🔥 A query that took 100 ms now takes 30 seconds in production. Walk me through your investigation.
2. Clustered vs non-clustered index: what does the choice of clustered key affect for every other index?
3. What is a key lookup and when is it a problem? How does a covering index remove it?
4. Index seek vs scan: is a scan always bad?
5. What makes a predicate non-SARGable? Give 3 examples you have seen in real code.
6. 🔥 Parameter sniffing: what is it, how do you spot it, how do you fix it?
7. Stale statistics: symptoms and fix.
8. You have 12 indexes on a write-heavy table. What is the cost and how do you decide which to drop?
9. Composite index `(A, B, C)`: which queries use it and which do not?
10. How do you find missing and unused indexes in a live system?
11. 🧠 Estimated vs actual rows in a plan are far apart. What does that tell you?
12. Filtered index, columnstore index: when would you reach for each?
13. A `LIKE '%abc'` search is slow. Options?

## 19. SQL Server Depth: Transactions, Isolation, Concurrency
Notes: [4_Isolation-Levels-And-Deadlocks](../02_Database/4_Isolation-Levels-And-Deadlocks.md), [5_Concurrency-Rowversion](../02_Database/5_Concurrency-Rowversion.md)

1. 🔥 Two users edit the same record at the same time. What do you do and what does each approach cost?
2. Optimistic vs pessimistic concurrency: when is each right? How does `rowversion` and `DbUpdateConcurrencyException` work in EF Core?
3. Read Committed vs Snapshot vs Read Committed Snapshot: what anomalies does each allow?
4. 🔥 You see deadlocks in production. How do you find the cause and fix it?
5. Readers block writers in your app. What are your options?
6. Explain a lost update with a real example from a banking or inventory flow.
7. How do you decrement stock safely when 1,000 people buy the last item?
8. 🧠 What does `NOLOCK` really do and why do seniors object to it?
9. How long should a transaction be and what do you never do inside one (HTTP calls, user input)?
10. Phantom read vs non-repeatable read: show me with two sessions.

## 20. EF Core, Pagination, Multi-Tenancy
Notes: [6_EF-Core-N-Plus-1](../02_Database/6_EF-Core-N-Plus-1.md), [7_Pagination](../02_Database/7_Pagination-Offset-vs-Keyset.md), [15_Multi-Tenancy](../02_Database/15_Multi-Tenancy.md)

1. 🔥 How do you detect and fix N+1 in an EF Core application?
2. `Include` vs split queries vs projection (`Select`): when each?
3. When is raw SQL or Dapper better than EF Core?
4. Tracking vs no-tracking queries: what is the real performance difference?
5. 🔥 Offset pagination is slow on page 50,000. Why, and what do you use instead?
6. Keyset pagination: what are its limits (random page jumps, sort changes)?
7. Multi-tenancy: shared database with a tenant id vs schema per tenant vs database per tenant. Trade-offs?
8. How do you guarantee one tenant can never read another tenant's rows? (query filters, row-level security)
9. A noisy tenant slows everyone down. What do you do?
10. How do you run migrations across 2,000 tenant databases?
11. 🧠 `DbContext` lifetime and thread safety: what bugs have you seen?
12. Bulk insert of 1 million rows: how do you do it and what are the options in EF Core?

## 21. HTTP Resilience
Notes: [HTTP-Resilience/](../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md)

1. 🔥 A downstream service gets slow (not down). Describe the cascade that can take your whole system down and every defense you would put in place.
2. Why must every outbound call have a timeout, and how do you choose the value?
3. 🔥 Retry with exponential backoff and jitter: why jitter?
4. When is retrying dangerous? (retry storms, non-idempotent calls)
5. Circuit breaker states and what it protects. What are good threshold settings?
6. Bulkhead: what does it isolate and how do you implement it in .NET?
7. 🔥 How do you make `POST /payments` safe to retry? (idempotency key design, storage, expiry, same key with different body)
8. Policy order in a Polly pipeline (timeout, retry, breaker): does order matter?
9. 429 and `Retry-After`: how should a client behave and what should your server do under overload (load shedding)?
10. Fallback: when is a fallback response correct and when is it lying to the user?
11. How do you test that your resilience works without waiting for a real outage?
12. 🧠 Your retries are layered (client, gateway, service). Why is that a disaster?
13. What do you monitor to know a circuit breaker is opening too often?
14. `HttpClient` misuse: socket exhaustion and DNS changes. How does `IHttpClientFactory` help?

## 22. Security Beyond Auth
Notes: [Security Basics/](../05_Auth-And-Security/Security-Basics/00_Overview.md)

1. 🔥 You are reviewing a pull request for a new endpoint. Which security issues do you check?
2. IDOR / broken access control: show a vulnerable endpoint and fix it.
3. SQL injection still happens with EF Core. How?
4. Stored vs reflected vs DOM XSS and the right defense for each.
5. CSRF: when does it apply to a cookie-based API and not to a bearer-token API?
6. CORS: what does it protect and what does it not? Does it replace authentication?
7. `SameSite`, `HttpOnly`, `Secure` cookie flags: what does each prevent?
8. Where do secrets live from a dev laptop to production? What happens when one leaks?
9. Which security headers do you set and what does each do?
10. 🧠 A dependency has a critical CVE. What is your process?
11. What is mass assignment (over-posting) and how do you prevent it in ASP.NET Core?
12. How do you store passwords and what is wrong with fast hashes?
13. What do you put in a threat model for a new feature?

## 23. REST vs gRPC vs GraphQL, API Design
Notes: [13_REST-vs-gRPC-vs-GraphQL](../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md)

1. 🔥 Where would you use gRPC, where REST, where GraphQL in one product?
2. GraphQL N+1 and query cost attacks: what are they and how do you defend?
3. How do you version a public REST API without breaking old clients?
4. How do you make a breaking change to a contract that 40 consumers use?
5. REST: `PUT` vs `PATCH` vs `POST`, and idempotency of each.
6. Design error responses for a public API. (`ProblemDetails`, error codes, correlation id)
7. gRPC through a browser and through a load balancer: what are the problems?
8. Long-running operations over HTTP (report generation taking 5 minutes): design it.
9. 🧠 How do you document and keep the contract and the implementation in sync?
10. Pagination, filtering, sorting conventions for a list endpoint.

## 24. Object Storage and Search
Notes: [16_Object-Storage](../02_Database/16_Object-Storage.md), [17_Search](../02_Database/17_Search.md)

1. 🔥 Users upload 500 MB files. Design the upload and download flow. Where do the bytes travel?
2. Why not store files in the database, and when is it acceptable?
3. What is a pre-signed URL, what are its risks, and how do you limit them?
4. How do you scan uploaded files for malware or validate type and size?
5. How does an inverted index make search fast?
6. 🔥 Add search to an existing SQL-backed product. Do you use `LIKE`, SQL full-text, or Elasticsearch? How do you keep the search index in sync?
7. Search results must respect each user's permissions. How?
8. Relevance, typo tolerance and autocomplete: what do you configure?
9. 🧠 The search index is out of sync with the database. How do you rebuild it with no downtime?

## 25. Concurrency and Multithreading in .NET
Notes: [18_Concurrency-DotNet-Basics](../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md), [19_Starvation-And-Synchronization](../06_DotNet-Concurrency/19_Concurrency-Starvation-And-Synchronization.md), [20_CancellationToken-And-Channel](../06_DotNet-Concurrency/20_Concurrency-CancellationToken-And-Channel.md)

1. 🔥 What actually happens at an `await`? Which thread resumes and what is `SynchronizationContext`?
2. 🔥 Your API stops responding under load but CPU is low. Diagnose thread pool starvation.
3. Why is `.Result` / `.Wait()` dangerous, and when can it deadlock?
4. `ConfigureAwait(false)`: when does it matter in ASP.NET Core?
5. `Task` vs `ValueTask`: when to use each?
6. `lock` vs `SemaphoreSlim` vs `Interlocked` vs `ReaderWriterLockSlim`: pick for a counter, a shared dictionary, and an async critical section.
7. Show a race condition in a "check then act" cache and fix it.
8. `ConcurrentDictionary.GetOrAdd` with a factory: what is the catch?
9. 🔥 How do you propagate cancellation from an HTTP request through to the database call? What happens if you ignore it?
10. Producer-consumer with `Channel<T>`: bounded vs unbounded, and how does back-pressure work?
11. `Parallel.ForEachAsync` vs `Task.WhenAll`: how do you limit concurrency to 10 calls at a time?
12. `async void`: why is it bad, and where is it unavoidable?
13. 🧠 A fire-and-forget `Task.Run` inside a controller: what are the problems and what do you use instead (hosted services, queue)?
14. How do you find a memory leak or a deadlock in a running .NET service? (dotnet-dump, dotnet-counters, WinDbg)
15. Garbage collection: generations, LOH, and what causes long pauses in an API.

## 26. Architecture: Onion, Clean, Hexagonal
Notes: [21_Onion-vs-Clean-Hexagonal](../10_Architecture-And-Distributed-Theory/21_Onion-vs-Clean-Hexagonal.md)

1. 🔥 Explain the dependency rule and show how your solution enforces it (not just folders).
2. Clean vs onion vs hexagonal: what is actually different?
3. Is a repository on top of EF Core useful or an anti-pattern? Argue both sides.
4. Where do business rules live: domain entities, domain services, or application handlers?
5. Anemic vs rich domain model: which have you used and why?
6. 🔥 Monolith vs microservices: your team has 12 engineers. What do you recommend and what triggers a split?
7. How do you split a monolith without a big-bang rewrite (strangler fig)?
8. Modular monolith: how do you stop modules from reaching into each other's tables?
9. 🧠 Clean architecture added 6 layers to a CRUD app and the team is slow. Is it wrong? What do you change?
10. How do you record and communicate an architecture decision (ADR)?

## 27. Cross-Cutting Experience Questions (for an 11-year profile)

These are the questions that decide level, not trivia. Prepare a story for each, using your own POC and your Actimize work.

1. 🔥 Tell me about the hardest production incident you handled. What was the root cause and what changed afterwards?
2. 🔥 Describe a system you designed that scaled. What broke first and what did you change?
3. A decision you made that you later regretted. What would you do differently?
4. How do you decide between building and buying (or using an open-source tool)?
5. How do you review a design written by a more junior engineer who is very confident and wrong?
6. How do you introduce a new technology (Kafka, Redis, CQRS) into a team that has never used it?
7. How do you balance technical debt with feature delivery? Give a real example.
8. How do you mentor engineers and raise the bar of a team?
9. A deadline is fixed but the design needs two more weeks. What do you do?
10. How do you migrate a live system with zero downtime and rollback safety (database change plus code change)?
11. How do you estimate a project with unknowns?
12. What is the most expensive performance problem you fixed and how did you find it?
13. Why are you leaving a stable company, and why this one?
14. Where do you want to be in 3 years: architect or people manager? Why?

---

## Practice Method

1. Pick one section a day. Answer each question out loud for 2 minutes, with a concrete example from your own POC or your Actimize work.
2. For every 🧠 question, write one sentence of the trap in your own words.
3. Anything you cannot answer: reopen the linked note, fix the gap, and retry the next day.
4. Once Phase 3 (design problems) is done, add a section for HLD and LLD questions to this file.
