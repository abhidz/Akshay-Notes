# 2. How Lambda Runs: Cold Start and Concurrency

## Execution environment
Lambda runs your code in an isolated **execution environment** (micro-VM with runtime + code). One environment handles **one request at a time**.
```
Req 1 -> Env A
Req 2 (A busy) -> Env B  (new one starts)
Req 3 (A, B busy) -> Env C
```
Scaling = more environments.

## Cold vs warm
**Cold start** (new environment):
```
1 create environment  2 download code  3 start .NET runtime  4 run init code (static ctor, DI)  5 call Handler
```
**Warm** (reused environment): only the Handler runs.
```
Cold: ~0.5-3 s extra for .NET     Warm: a few ms
```
Idle environments are kept for a while (minutes, not guaranteed) then discarded: the cost of "scale to zero" is a cold first call.

| Workload | Cold start hurts? |
|---|---|
| Background jobs (SQS, S3, nightly) | No |
| User-facing API with strict latency | Yes |
| Steady high traffic | Rare |
| Spiky 0 -> 500 | Many cold starts at once |

## Reducing cold starts (.NET)
| Technique | Effect |
|---|---|
| **Provisioned Concurrency** | N environments always initialized; no cold start for them; you pay continuously |
| **SnapStart** (supported for .NET 8) | Snapshot after init, restore; big start-time reduction |
| More memory | More CPU -> faster startup/execution |
| ReadyToRun / Native AOT | Less JIT at startup |
| Smaller package / fewer deps | Less to load |
| Init once outside handler | Reuse across warm calls |
```csharp
public class Function {
    private static readonly AmazonS3Client S3 = new();   // once per environment
    private static readonly HttpClient Http = new();
    public async Task Handler(S3Event evt, ILambdaContext ctx) { /* reuse S3, Http */ }
}
```
Don't create clients inside the handler.

## Concurrency
Number of environments running at the same moment.
```
concurrency ~ requests/sec x avg duration (s)     100 rps x 0.5 s = 50
```
| Concept | Meaning |
|---|---|
| Account limit | Default ~1,000 per region, shared by all functions, raisable |
| Reserved concurrency | Guarantees **and caps** a function (protects it from others; protects downstream from it) |
| Provisioned concurrency | Pre-warmed environments |
| Throttling | Over the limit -> 429 (sync) or retries (async) |

## Production trap: Lambda overwhelms the DB
```
500 concurrent Lambdas -> 500 SQL Server connections -> DB overload
```
Fixes: **reserved concurrency** cap, **RDS Proxy** (pool connections), **SQS in front** with limited concurrent consumers.

## Failure behavior
| Invocation | Retry |
|---|---|
| Synchronous (API Gateway) | Caller gets the error and decides |
| Asynchronous (S3, SNS, EventBridge) | Retried 2 times, then DLQ / destination if set |
| SQS source | Message returns after visibility timeout, retried, then queue DLQ |
Handlers must be **idempotent** (same idea as the Inbox pattern).

---
# Interview Q&A

**Q1. What is a cold start and how do you reduce it?**
Extra latency when Lambda creates a new environment (download code, start runtime, run init). Reduce with SnapStart, provisioned concurrency, more memory, ReadyToRun/AOT, smaller packages, and initializing clients once outside the handler.

**Q2. Do cold starts matter for background jobs?**
No; nobody is waiting, so don't pay for provisioned concurrency.

**Q3. Reserved vs provisioned concurrency?**
Reserved guarantees and caps capacity for a function; provisioned keeps environments pre-initialized to avoid cold starts.

**Q4. Lambda scaled to 800 and SQL Server crashed. Fixes?**
Cap with reserved concurrency, use RDS Proxy, buffer with SQS and limit consumer concurrency.

**Q5. How is concurrency calculated?**
Requests per second x average duration in seconds.

**Q6. What happens on failure of an async invocation?**
Two automatic retries then DLQ/destination; handlers must be idempotent.

**Q7. Why create clients as static fields?**
They're created once per environment and reused on warm calls, saving time and connections.
