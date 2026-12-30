# 23. REST vs gRPC vs GraphQL, API Design: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 23)
Notes: [13_REST-vs-gRPC-vs-GraphQL](../../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md)
Related notes used below: [Idempotency and safe retries](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md), [Pagination: offset vs keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [EF Core N+1](../../02_Database/6_EF-Core-N-Plus-1.md), [API Gateway](../../04_APIs-And-Realtime/13_ApiGateway.md), [Correlation Id](../../09_Observability/8_CorrelationId.md), [Rate limiting](../../04_APIs-And-Realtime/14_RateLimiting.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and real code in this repo.

**Honest state of your repo:** `EC.Api` is a REST API with MediatR handlers behind controllers, with Swagger and `AddOpenApi` enabled, a correlation id header, and a YARP gateway in front. The ResiliencePoc returns `Problem(...)` (RFC 7807 style) for a failed payment. There is **no gRPC, no GraphQL, no API versioning and no idempotency-key implementation in code**. Those are concept-level for you. Say so: "I have built REST at scale, and gRPC/GraphQL I know the trade-offs and have studied, not shipped in this project". Do not claim production gRPC unless you have it at work.

---

## 1. 🔥 Where would you use gRPC, where REST, where GraphQL in one product?

**Say it:**
"I pick by who the caller is, not by fashion. For the public or partner API and for the browser, I use REST: it is simple, every client understands it, it works with HTTP caching and a CDN, and it is easy to debug with curl. For internal service-to-service calls with high volume, strict contracts or streaming, I use gRPC: Protobuf is compact, HTTP/2 multiplexes calls on one connection, and the `.proto` file generates typed clients, so contract drift becomes a compile error. For a product where web and mobile screens need different slices of data and I am tired of building aggregate endpoints, I consider GraphQL, usually as a backend-for-frontend layer in front of the services, not as the way services talk to each other. And if the caller does not need an answer now, like 'case created', I use messaging, not any of the three. In our case management app: Angular to the API through the gateway is REST, event flow is RabbitMQ, and I would move one hot internal path to gRPC only after I measured that JSON was the cost."

**Why it's true:**
- gRPC gives speed and a strict contract. The price: no direct browser support (needs gRPC-Web or a proxy), harder to debug, and no easy HTTP/CDN caching.
- GraphQL fixes over-fetching and under-fetching. The price: N+1 in resolvers, hard caching since everything is `POST /graphql`, and query cost control.
- REST's weakness is chattiness for complex screens. A BFF or an aggregate endpoint often solves that cheaper than adopting GraphQL.
- Mixing is normal. One product, three styles, one per boundary. The rule is "one style per boundary" so teams are not confused.
- Do not use gRPC for a public API unless the clients are your own SDKs. Partners expect REST and an OpenAPI file.

| Boundary | Choice | Reason |
| --- | --- | --- |
| Browser/partner to platform | REST + OpenAPI | Universal, cacheable |
| Service to service, hot path | gRPC | Fast, typed, streaming |
| Many UI clients, varied shapes | GraphQL (as BFF) | Client picks fields |
| "Something happened" | Messaging | No reply needed, survives downtime |

**Trap:** *"gRPC is faster, so why not use it everywhere?"* → "Because the bottleneck is usually the database or a downstream call, not JSON. gRPC adds tooling and browser limits. I move to it when profiling shows serialization or connection overhead matters."

**More:** [13_REST-vs-gRPC-vs-GraphQL.md](../../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md) (decision table, section 5). Code: [CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs) (REST over MediatR), [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (the single entry point for REST).

---

## 2. GraphQL N+1 and query cost attacks: what are they and how do you defend?

**Say it:**
"In GraphQL each field has a resolver. If I ask for 50 cases and each case has a `customer` field, the naive resolver runs one query for the cases and then one query per case for its customer. That is N+1: 51 queries. The fix is a DataLoader. It collects all the customer ids requested in one tick of the request and runs one batched query, `WHERE Id IN (...)`. The second problem is cost. The client controls the query shape, so one request can ask for deeply nested data, or aliases the same expensive field 100 times, and overload the server. I defend with a maximum depth, a cost or complexity limit per query, a limit on page size, a timeout, authentication on the endpoint, rate limiting by cost not only by request count, and in production, persisted queries so only known queries run. I also turn off introspection for public endpoints."

**Why it's true:**
- N+1 is the same problem as in EF Core with lazy loading or a loop of queries. The cure is batching, either `Include`/projection in REST or DataLoader in GraphQL.
- Rate limiting by request count fails for GraphQL, since one request can be 1 row or 1 million. Cost-based limits count the work.
- Authorization must be per field and per object, not only per endpoint. A resolver that returns `customer` must still check that the caller may see that customer, otherwise GraphQL becomes an IDOR machine.
- Batching attacks: sending an array of queries in one HTTP call bypasses per-request limits. Limit batch size.
- HotChocolate supports DataLoader, projection, depth and cost analysis, and persisted operations. Verify the exact option names for your version.

```csharp
// Without DataLoader: 1 query for cases + N queries for customers
public async Task<Customer> GetCustomer([Parent] Case c, AppDbContext db)
    => await db.Customers.FindAsync(c.CustomerId);

// With a DataLoader: one batched query per request
public sealed class CustomerByIdDataLoader : BatchDataLoader<int, Customer>
{
    private readonly IDbContextFactory<AppDbContext> _factory;
    public CustomerByIdDataLoader(IDbContextFactory<AppDbContext> factory,
        IBatchScheduler scheduler, DataLoaderOptions? options = null) : base(scheduler, options)
        => _factory = factory;

    protected override async Task<IReadOnlyDictionary<int, Customer>> LoadBatchAsync(
        IReadOnlyList<int> keys, CancellationToken ct)
    {
        await using var db = await _factory.CreateDbContextAsync(ct);
        return await db.Customers.Where(c => keys.Contains(c.Id)).ToDictionaryAsync(c => c.Id, ct);
    }
}
```

**Trap:** *"Why a `DbContext` factory in the loader?"* → "A `DbContext` is not thread-safe, and batch loaders can run in parallel with other resolvers. A short-lived context per batch avoids concurrent use errors."

**More:** [13_REST-vs-gRPC-vs-GraphQL.md, section 4](../../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md), [6_EF-Core-N-Plus-1.md](../../02_Database/6_EF-Core-N-Plus-1.md). Repo has no GraphQL code, so this is a concept answer. Say "I have studied it with HotChocolate, I have not run it in production".

---

## 3. How do you version a public REST API without breaking old clients?

**Say it:**
"First I try not to version at all. Most changes can be additive and non-breaking: new optional fields, new endpoints, new enum values with clients told to tolerate unknown values. I publish that rule to consumers: ignore fields you do not know. When a real breaking change is needed, I version explicitly. For a public API I prefer the version in the URL path, like `/v2/cases`, because it is visible, easy to route at the gateway, easy to cache, and easy for customers to understand. Header or media-type versioning is cleaner in theory but harder for people to use. I keep the old version running with a published deprecation date, send `Deprecation` and `Sunset` headers, track who still calls v1 using logs per client id, and contact those clients. I only remove a version when usage is zero or the contract date is reached."

**Why it's true:**
- Breaking changes: removing or renaming a field, changing a type, changing meaning, making an optional field required, changing status codes or error shapes, tightening validation.
- Non-breaking: adding optional request fields, adding response fields, adding endpoints.
- Version the contract, not every deploy. Too many live versions multiply the test and support cost. Keep at most two or three.
- In ASP.NET Core, `Asp.Versioning.Mvc` supports URL, header and query versioning, and reports supported versions in response headers. Verify the package and API names for your .NET version.
- Internal APIs inside one team can use expand and contract (see Q4) and skip versions altogether.
- The gateway can route `/v1` and `/v2` to different backends, or to the same backend with different mappers.

```csharp
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;                         // api-supported-versions header
    o.ApiVersionReader = new UrlSegmentApiVersionReader();
}).AddMvc();

[ApiVersion("1.0", Deprecated = true)]
[ApiVersion("2.0")]
[Route("v{version:apiVersion}/cases")]
public class CasesController : ControllerBase { }
```

**Trap:** *"Is adding a new enum value breaking?"* → "It can be, for strict clients that fail on unknown values. So I document it and tell consumers to handle unknown values. For strict clients I add the value behind a new version."

**More:** [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md) (routing at the gateway). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (YARP routes from config, where `/v1` and `/v2` routes would live). No versioning exists in the repo today.

---

## 4. How do you make a breaking change to a contract that 40 consumers use?

**Say it:**
"I never do it as one deploy. I use expand and contract, also called parallel change. Step one, expand: ship the new shape next to the old one, so the old contract still works. Step two, migrate: tell all 40 consumers, give them a date, and track adoption per consumer with logs or metrics. Step three, contract: remove the old shape only when usage is zero or the date passes. To make this safe I need three things: a consumer list, so I know who the 40 are, contract tests, so I can see who breaks before release, and a deprecation signal in the API itself. For HTTP APIs I add the new field or endpoint, keep the old, return `Deprecation` and `Sunset` headers on the old one, and watch the traffic. For events, I version the message type, publish both for a while, and move consumers one at a time."

**Why it's true:**
- Consumer-driven contract tests (Pact) let each consumer state what it uses. The provider build fails if it breaks one of them. This is much better than asking 40 teams by email.
- A dashboard "calls per consumer per endpoint version" turns a political problem into a number.
- For database changes behind the API, the same pattern holds: add nullable column, deploy code that reads both, backfill, switch, then drop.
- Offer a migration guide and, if possible, a compatibility shim at the gateway for stragglers, with a hard end date.
- The honest cost: this takes weeks and the old path stays in code. That is the price of not breaking 40 teams.

**Trap:** *"One consumer will not migrate. What do you do?"* → "Escalate with data: show the date and the usage, offer help or a shim, and get management to own the deadline. A contract with no end date never ends."

**More:** [Messaging: outbox and duplicate events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (events that must stay compatible), [Observability: correlation id](../../09_Observability/8_CorrelationId.md) (identify who calls what). Code: [CaseCreatedDomainEventHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreatedDomainEventHandler.cs) publishes `CaseCreatedEvent` from the shared `EC.Message` project, the place an event contract would be versioned.

---

## 5. REST: `PUT` vs `PATCH` vs `POST`, and idempotency of each

**Say it:**
"`POST` creates a resource or triggers an action, and the server picks the id. It is not idempotent: send it twice and you may get two resources. `PUT` replaces the whole resource at a known URL. It is idempotent: sending the same body ten times leaves the same final state. It is also how I create with a client-chosen id. `PATCH` changes part of a resource. Whether it is idempotent depends on the payload. 'Set status to Closed' is idempotent. 'Increase balance by 100' is not. `DELETE` is idempotent, because the second call leaves the same final state, though it may return 404. Idempotency matters because networks lose responses and clients retry. For a `POST` that must not duplicate, like a payment, I use an `Idempotency-Key` header: the server stores the key with the result, and a retry with the same key returns the stored result."

**Why it's true:**
- Safe vs idempotent: safe means no state change (GET). Idempotent means repeating has the same end effect.
- Idempotency-key implementation: unique constraint on the key, store the response, return it on repeat. Handle two parallel requests with the same key by letting the unique index reject one and having the second wait or return 409.
- Key must be scoped per client and expire after some time (for example 24 hours).
- `PUT` needs the full representation. If clients send partial bodies, they wipe fields. That is the common bug.
- For concurrent updates use `ETag` with `If-Match`. The server returns 412 if the version changed. In SQL Server the ETag is a `rowversion`.

```csharp
[HttpPost("payments")]
public async Task<IActionResult> Pay(PayRequest req, [FromHeader(Name = "Idempotency-Key")] string key, CancellationToken ct)
{
    var existing = await _db.IdempotencyRecords.FindAsync([key], ct);
    if (existing is not null) return StatusCode(existing.StatusCode, existing.Body);

    // process, then save result + key in the same transaction (unique index on Key)
    ...
}

// Optimistic concurrency with ETag / rowversion
modelBuilder.Entity<Case>().Property<byte[]>("RowVersion").IsRowVersion();
```

**Trap:** *"Is `PUT` for create idempotent?"* → "Yes. `PUT /cases/{id}` with the same id and body creates once and then replaces with the same data. That is why it is good when the client can generate a GUID."

**More:** [33_Idempotency-And-Safe-Retries.md](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md), [5_Concurrency-Rowversion.md](../../02_Database/5_Concurrency-Rowversion.md), [31_Retry.md](../../08_HTTP-Resilience/31_Retry.md). Code: [PaymentClient.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Payments/PaymentClient.cs) (the retrying caller that makes idempotency necessary). Idempotency-key storage is not implemented in the repo, only the concept.

---

## 6. Design error responses for a public API. (`ProblemDetails`, error codes, correlation id)

**Say it:**
"I use one error shape everywhere: RFC 7807 `ProblemDetails`, `application/problem+json`. It has `type`, `title`, `status`, `detail` and `instance`, and I add extensions: a stable machine-readable `code`, a `traceId` or correlation id, and for validation errors a list of field errors. The status code tells the class of problem: 400 for bad input, 401 not authenticated, 403 not allowed, 404 not found, 409 conflict, 422 for semantic validation if the team uses it, 429 with `Retry-After` when rate limited, 5xx for our fault. Clients branch on the `code`, not on the message text, because text changes. The correlation id is returned in the body and in a header, and it is in our logs, so support can find the exact request from one id. I never leak stack traces, SQL or internal hostnames. I map exceptions to problem details in one place, the exception handler, not in each controller."

**Why it's true:**
- Consistent errors make SDKs and client code simple. If every endpoint invents its own shape, every client writes special cases.
- Stable `code` values like `case.not_found` or `payment.card_declined` are part of the contract, so they are versioned like fields.
- `detail` is for humans, and must not include secrets or internals.
- Retry guidance: 429 and 503 with `Retry-After`; 4xx errors other than 408/429 should not be retried by clients.
- ASP.NET Core has `AddProblemDetails()` and `IExceptionHandler` (since .NET 8) for central mapping.

```csharp
builder.Services.AddProblemDetails(o => o.CustomizeProblemDetails = ctx =>
{
    ctx.ProblemDetails.Extensions["traceId"] = Activity.Current?.TraceId.ToString() ?? ctx.HttpContext.TraceIdentifier;
});
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();

public sealed class GlobalExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        var (status, code) = ex switch
        {
            NotFoundException => (404, "resource.not_found"),
            ConflictException => (409, "resource.conflict"),
            _ => (500, "server.error")
        };
        ctx.Response.StatusCode = status;
        await ctx.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = status, Title = "Request failed",
            Extensions = { ["code"] = code }
        }, ct);
        return true;
    }
}
```

**Trap:** *"Should a 'not found' search return 404?"* → "No. A search with zero results is 200 with an empty list. 404 is for a specific resource that does not exist."

**More:** [8_CorrelationId.md](../../09_Observability/8_CorrelationId.md), [37_RateLimiter-LoadShedding-429.md](../../08_HTTP-Resilience/37_RateLimiter-LoadShedding-429.md). Code: [OrdersController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/OrdersController.cs) (`Problem(title, detail, 502)`), [CorrelationIdMiddleware.cs](../../../../CoreApplication/EC.Api/EC.Api/Middleware/CorrelationIdMiddleware.cs) (reads or mints `X-Correlation-Id`, echoes it on the response), [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (429 with `Retry-After`; its body is plain text, which I would change to problem details).

---

## 7. gRPC through a browser and through a load balancer: what are the problems?

**Say it:**
"Two separate problems. Browsers: JavaScript cannot control HTTP/2 framing or read trailers the way gRPC needs, so a browser cannot speak native gRPC. The options are gRPC-Web, with a proxy such as Envoy or the ASP.NET Core gRPC-Web middleware that translates, or a REST/JSON transcoding layer. That is why I keep browser traffic on REST. Load balancers: gRPC uses long-lived HTTP/2 connections and multiplexes many calls on one connection. A layer-4 balancer balances connections, not calls, so one client opens one connection and all its traffic lands on one backend pod. New pods get nothing. The fixes are a layer-7 balancer that understands HTTP/2 and balances per request, such as Envoy, NGINX with gRPC support, or YARP, or client-side load balancing with DNS or a service mesh. I also need the proxy to support HTTP/2 end to end, and to set sensible deadlines."

**Why it's true:**
- In Kubernetes a plain `ClusterIP` service gives per-connection balancing. A headless service plus client-side balancing, or a mesh, fixes it.
- gRPC uses deadlines, not only timeouts. The deadline travels with the call, so downstream calls know how much time is left. In .NET pass `deadline:` and `cancellationToken` on the call options.
- Health checks: use the gRPC health checking protocol for probes.
- Debugging is harder: binary payloads. Tools such as `grpcurl` and server reflection help.
- gRPC status codes differ from HTTP codes, so map them at the edge (`NotFound`, `Unavailable`, `DeadlineExceeded`).
- Retries: gRPC supports a retry policy in the channel config, but only for idempotent calls, with a budget.

```csharp
// Client with a deadline and a retry policy (Grpc.Net.Client)
var channel = GrpcChannel.ForAddress("https://case-svc", new GrpcChannelOptions
{
    ServiceConfig = new ServiceConfig
    {
        MethodConfigs =
        {
            new MethodConfig
            {
                Names = { MethodName.Default },
                RetryPolicy = new RetryPolicy
                {
                    MaxAttempts = 3, InitialBackoff = TimeSpan.FromMilliseconds(200),
                    MaxBackoff = TimeSpan.FromSeconds(2), BackoffMultiplier = 2,
                    RetryableStatusCodes = { StatusCode.Unavailable }
                }
            }
        }
    }
});
var reply = await client.GetCaseAsync(req, deadline: DateTime.UtcNow.AddSeconds(2), cancellationToken: ct);
```

**Trap:** *"We deployed a new pod but it gets no traffic. Why?"* → "Existing gRPC connections are long-lived and pinned to old pods by a layer-4 balancer. I need per-call balancing or to rotate connections with a max connection age."

**More:** [13_REST-vs-gRPC-vs-GraphQL.md, section 3](../../04_APIs-And-Realtime/13_REST-vs-gRPC-vs-GraphQL.md), [3_Nginx-LoadBalancer-Proxy.md](../../01_Foundations/3_Nginx-LoadBalancer-Proxy.md), [30_Timeouts.md](../../08_HTTP-Resilience/30_Timeouts.md). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs) (YARP is the layer-7 proxy here). No gRPC code in the repo.

---

## 8. Long-running operations over HTTP (report generation taking 5 minutes): design it

**Say it:**
"I never hold an HTTP request open for five minutes. Gateways, load balancers and browsers time out, and a deploy would kill it. I use the asynchronous request-reply pattern. The client sends `POST /reports`. The server validates, saves a job row with status `Queued`, puts a message on a durable queue, and returns `202 Accepted` with a `Location` header pointing to `/reports/{id}` and optionally `Retry-After`. A worker picks up the job and updates the status: Running, then Succeeded or Failed. The client polls the status URL, or I push a notification with SSE, WebSocket or a webhook for finished jobs. When done, the status resource links to the result file in blob storage, and the client downloads it with a short-lived signed URL. I make the job idempotent and resumable, with a client idempotency key so a double click does not run it twice, retry with backoff, a dead-letter queue, and an expiry for old results."

**Why it's true:**
- 202 means accepted for processing, not done. The status resource carries progress and, on failure, a problem details body.
- Use the outbox pattern when saving the job and publishing the message, so neither is lost if the process crashes between the two.
- Cancellation: `DELETE /reports/{id}` sets a flag the worker checks between steps.
- Polling interval should be returned by the server and use backoff. 1,000 clients polling every second is a load problem of its own.
- Workers scale independently from the API. Concurrency limit per worker protects the database.
- Keep the report query off the primary: read replica or a pre-aggregated table.

```csharp
[HttpPost("reports")]
public async Task<IActionResult> Create(CreateReportRequest req, CancellationToken ct)
{
    var job = new ReportJob(req.Type, User.GetUserId());          // status = Queued
    _db.ReportJobs.Add(job);
    await _bus.Publish(new GenerateReport(job.Id), ct);            // via EF outbox: same transaction
    await _db.SaveChangesAsync(ct);
    return Accepted($"/reports/{job.Id}", new { job.Id, status = "Queued" });
}

[HttpGet("reports/{id:guid}")]
public async Task<IActionResult> Status(Guid id, CancellationToken ct)
{
    var job = await _db.ReportJobs.AsNoTracking()
        .FirstOrDefaultAsync(j => j.Id == id && j.OwnerId == User.GetUserId(), ct);   // ownership check
    return job is null ? NotFound() : Ok(job);
}
```

**Trap:** *"Why not just raise the timeout to 10 minutes?"* → "Because every hop has its own timeout, a deploy or scale-down kills the request, the user cannot see progress, and a retry restarts the work. Async decouples the work from the connection."

**More:** [2_Outbox-Pattern.md](../../07_Messaging/2_Outbox-Pattern.md), [5_Error-Queue-And-Retry.md](../../07_Messaging/5_Error-Queue-And-Retry.md), [Object Storage: pre-signed URLs](../../02_Database/16_Object-Storage.md), [WebSocket scaling](../../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md). Code: [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (`AddEntityFrameworkOutbox<EcDbContext>` with `UseBusOutbox`), [CaseCreateCommandHandler.cs](../../../../CoreApplication/EC.Application/Case/Create/CaseCreateCommandHandler.cs) (save and publish in one unit of work).

---

## 9. 🧠 How do you document and keep the contract and the implementation in sync?

**Say it:**
"I treat the contract as an artifact in the build, not a wiki page. There are two valid directions. Code-first: the API generates an OpenAPI file from controllers and attributes, and I publish it as a build artifact. Contract-first: the OpenAPI or `.proto` file is the source, and server stubs and client SDKs are generated from it. For public APIs I prefer contract-first, because the contract is designed deliberately and reviewed. In both cases the sync is enforced in CI: I diff the generated OpenAPI against the last released one with a tool like `oasdiff` or openapi-diff and fail the build on a breaking change. Consumers add contract tests, and I run integration tests against the real API with the schema validated. For gRPC the `.proto` is the contract and `buf breaking` does the same check. Examples in the docs are executed in tests, so they cannot rot."

**Why it's true:**
- Docs drift when a human has to remember. Anything that can fail a build stays true.
- Contract tests (Pact) protect internal consumers. Schema diff protects public consumers.
- Generate clients from the spec so the consumer's types cannot disagree with the server.
- ASP.NET Core in .NET 9+ ships `Microsoft.AspNetCore.OpenApi` for built-in document generation, and Swashbuckle is still common. The repo uses both packages today.
- Keep descriptions, examples and error responses in the spec (`ProducesResponseType`, XML comments).
- Version the spec file in git with the code, so a pull request shows both together.

```csharp
builder.Services.AddOpenApi();              // built-in generator (.NET 9+)
app.MapOpenApi();                           // /openapi/v1.json

[ProducesResponseType<CaseDto>(StatusCodes.Status200OK)]
[ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
[HttpGet("{id:guid}")]
public async Task<IActionResult> GetCaseById(Guid id) { ... }
```

```bash
# CI step: fail on breaking changes against the released spec
oasdiff breaking released/openapi.json build/openapi.json --fail-on ERR
```

**Trap:** *"Generated docs from code are always correct, so why diff?"* → "They are correct about what the code does, not about whether the change breaks someone. The diff step catches the breaking change before release."

**More:** [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md). Code: [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs) (`AddSwaggerGen` and `AddOpenApi` are both registered, which is redundant and worth cleaning up), [CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs), [CaseApi.http](../../../../CoreApplication/EC.Api/EC.Api/CaseApi.http) (executable examples).

---

## 10. Pagination, filtering, sorting conventions for a list endpoint

**Say it:**
"For large or changing lists I use keyset, also called cursor, pagination. The client sends `limit` and an opaque `cursor`, which encodes the last seen sort key and id. The server runs `WHERE (CreatedAt, Id) < (@lastCreatedAt, @lastId) ORDER BY CreatedAt DESC, Id DESC` with an index on those columns, so every page costs the same, however deep. Offset pagination with `Skip` and `Take` is fine for small admin lists where users need page numbers, but it gets slower with depth and shows duplicates or gaps when data changes between requests. I always cap `limit`, for example 100 max, and return `nextCursor`. Filtering uses explicit, allow-listed query parameters like `status=Open&createdFrom=...`, and sorting uses an allow-list of fields, because a sort by an unindexed column on a big table is a performance incident and a raw string is an injection risk. Unknown parameters return 400."

**Why it's true:**
- Offset reads and discards N rows, so page 50,000 is far slower than page 1.
- Keyset needs a deterministic, unique sort order. Add the id as a tie-breaker, otherwise rows with the same timestamp are skipped or repeated.
- Total count is expensive on big tables (`COUNT(*)` scans). Offer it only if needed, or return an approximate count.
- Index design: composite index matching filter then sort columns, with `INCLUDE` for returned columns, to keep the query on the index. Check the plan.
- Cursor is opaque (base64 of JSON) so the server can change the internals. Sign it if tampering matters.
- Apply ownership or tenant filter first, in the query, so one user never pages through another's data.
- Response shape: `{ "items": [...], "nextCursor": "..." }`, and optionally `Link` headers.

```csharp
public async Task<PagedResult<CaseDto>> ListAsync(DateTime? afterCreated, Guid? afterId, int limit, CancellationToken ct)
{
    limit = Math.Clamp(limit, 1, 100);

    var q = _db.Cases.AsNoTracking().Where(c => c.OwnerId == _user.Id);
    if (afterCreated is not null && afterId is not null)
        q = q.Where(c => c.CreatedAt < afterCreated || (c.CreatedAt == afterCreated && c.Id.CompareTo(afterId.Value) < 0));

    var rows = await q.OrderByDescending(c => c.CreatedAt).ThenByDescending(c => c.Id)
        .Take(limit + 1)                         // one extra row tells us if there is a next page
        .Select(c => new CaseDto(c.Id, c.Name, c.CreatedAt))
        .ToListAsync(ct);

    var hasMore = rows.Count > limit;
    return new PagedResult<CaseDto>(rows.Take(limit).ToList(), hasMore ? Cursor.From(rows[limit - 1]) : null);
}
```

```sql
CREATE INDEX IX_Cases_Owner_Created ON Cases (OwnerId, CreatedAt DESC, Id DESC) INCLUDE (Name);
```

**Trap:** *"The product wants 'jump to page 37'. Now what?"* → "Then offset for that screen, with a hard cap on depth and filters to narrow the set. Or search, because nobody really browses to page 37."

**More:** [7_Pagination-Offset-vs-Keyset.md](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [1_Clustered-vs-NonClustered-Index.md](../../02_Database/1_Clustered-vs-NonClustered-Index.md), [2_Covering-Index-And-Included-Columns.md](../../02_Database/2_Covering-Index-And-Included-Columns.md). Code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (projection with `AsNoTracking().Select`, the read side where pagination would be added; `GetAllAsync` currently returns the whole list with no paging, which I would fix before it meets real data).

---

### Quick recall
By caller: REST for public and browser, gRPC for hot internal, GraphQL as a BFF for varied clients, messaging for events. GraphQL: DataLoader for N+1, depth and cost limits, per-field authz. Versioning: stay additive, URL version for public APIs, deprecate with dates and usage numbers. Breaking change with 40 consumers: expand, migrate, contract, contract tests. POST not idempotent, PUT and DELETE are, PATCH depends, Idempotency-Key for POST. Errors: ProblemDetails plus stable code plus correlation id. gRPC: browser needs gRPC-Web, L4 balancer pins connections, need L7 or client-side balancing, deadlines. Long jobs: 202 plus status URL plus worker plus signed download. Contract in CI: OpenAPI diff, `buf breaking`, contract tests. Lists: keyset cursor, capped limit, allow-listed filter and sort, composite index.

Next: Topic 24, Object Storage and Search.
