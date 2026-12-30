# REST vs gRPC vs GraphQL

Concept note (theory + interview prep). Follows [12_Unique-ID-Generation.md](../02_Database/12_Unique-ID-Generation.md).

---

## 1. Problem

Different callers talk to your API (browser/mobile → backend, backend service → backend service). They have different needs (simplicity, speed, flexible data), hence three common styles.

## 2. REST

Resources are URLs, HTTP verbs say what to do, data is usually JSON.

```
GET    /cases/42    → read          POST   /cases     → create
PUT    /cases/42    → update        DELETE /cases/42  → delete
```

```csharp
[HttpGet("cases/{id}")]
public async Task<ActionResult<CaseDto>> Get(int id)
    => Ok(await mediator.Send(new GetCaseByIdQuery(id)));
```

Strengths: simple, every language/browser understands it, easy to test, works with HTTP caching/CDN and standard status codes, human-readable.

Weak points:
- **Over-fetching:** `GET /cases/42` returns 30 fields, the screen needs 3.
- **Under-fetching:** one page needs several calls (`/cases/42`, `/customers/5`, `/cases/42/notes`).
  Common workaround: an aggregate endpoint or a BFF.
- JSON is text: bigger and slower to parse than binary.

## 3. gRPC

Call a method on another service like a local function. Uses **Protobuf** (compact binary) over **HTTP/2** (many requests on one connection, streaming).

```proto
service CaseService {
  rpc GetCase (GetCaseRequest) returns (CaseReply);
}
message GetCaseRequest { int32 id = 1; }
message CaseReply     { int32 id = 1; string status = 2; }
```

```csharp
// Server (generated base class)
public class CaseGrpcService : CaseService.CaseServiceBase
{
    public override async Task<CaseReply> GetCase(GetCaseRequest req, ServerCallContext ctx)
        => new CaseReply { Id = req.Id, Status = "Open" };
}

// Client
var client = new CaseService.CaseServiceClient(channel);
var reply = await client.GetCaseAsync(new GetCaseRequest { Id = 42 });
```

Strengths: fast and small, **strongly typed contract** generated from one `.proto` (no mismatched fields), built-in streaming.
Weak points: browsers can't call it directly (need gRPC-Web / proxy), not human-readable, caching/CDN harder.

Mainly for **server-to-server** (API to API) calls. Native mobile apps can use it too; the restriction is mainly browsers.

### Why gRPC if messaging (RabbitMQ / MassTransit) exists?

REST / gRPC are **synchronous** ("ask and wait for the answer"). Messaging is **asynchronous** ("drop a message and move on"). Messaging cannot replace a request-response call.

| | Synchronous (REST / gRPC) | Asynchronous (messaging) |
|---|---|---|
| Caller needs an answer now? | Yes | No |
| If the other service is down | Call **fails** | Message waits in the queue |
| Example | "What is this customer's name?" | "Order placed, send an email" |

```csharp
var customer = await customerClient.GetCustomerAsync(new GetCustomerRequest { Id = 5 }); // sync
await bus.Publish(new CaseClosed(caseId));                                              // async
```

gRPC adds no new capability over REST. It is a **faster, stricter** way to do the same synchronous call (matters at thousands of calls/second). Many teams never need it.

## 4. GraphQL

The **client describes exactly what it wants**, in one request, to a single endpoint.

```
POST /graphql
{ case(id: 42) { status customer { name } notes { text } } }
```

```json
{ "case": { "status": "Open", "customer": { "name": "Ravi" }, "notes": [ { "text": "Called" } ] } }
```

One call, exactly the fields needed: solves over- and under-fetching.

```csharp
// .NET (HotChocolate)
public class Query
{
    public Task<Case?> GetCase(int id, [Service] AppDbContext db)
        => db.Cases.FirstOrDefaultAsync(c => c.Id == id);
}
builder.Services.AddGraphQLServer().AddQueryType<Query>();
```

Weak points:
- **N+1 in resolvers:** 50 cases each with a customer → 1 + 50 queries. Fix: **DataLoader** (batching).
- **Caching is hard:** everything is `POST /graphql`, HTTP/CDN caching doesn't work like `GET /cases/42`.
- **Expensive queries:** a client can request deeply nested data and overload the server → limit depth and cost.
- More complexity (schema, resolvers, tooling).

## 5. Decision table

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Format | JSON (text) | Protobuf (binary) | JSON, shaped by client |
| Speed | Good | **Fastest** | Good (depends on resolvers) |
| Contract | Optional (Swagger) | **Mandatory `.proto`** | Schema |
| Over/under-fetching | Yes | Fixed shape | **Solved** |
| Browser support | **Yes** | Needs gRPC-Web | **Yes** |
| HTTP caching / CDN | **Easy** | Hard | Hard |
| Streaming | Awkward | **Built in** | Subscriptions |
| Complexity | **Low** | Medium | High |

| Situation | Choose |
|---|---|
| Public/external API, simple CRUD, caching matters | **REST** |
| Internal service-to-service, high traffic, strict contracts | **gRPC** |
| Many clients (web, mobile) needing different data shapes, complex screens | **GraphQL** |
| "Something happened", no reply needed | **Messaging**, none of these three |

For the EC app: Angular → `EC.Api` through YARP → **REST**. Service-to-service sync calls → REST now, **gRPC** if traffic grows. GraphQL not needed (one client, simple screens).

## 6. Interview Answer

"I'd default to **REST** for external APIs because it's simple, cacheable and universally supported. For high-volume internal service-to-service calls I'd use **gRPC** for speed and strict contracts. I'd consider **GraphQL** only when many clients need different data shapes and over- or under-fetching becomes a real problem. For asynchronous events I'd use messaging instead of any of them."

## 7. Interview One-Liners

- REST = simple, cacheable, but over/under-fetching.
- gRPC = Protobuf + HTTP/2, fast, typed contract, server-to-server, no direct browser support.
- GraphQL = client picks fields in one call, but N+1 (DataLoader), caching and cost limits are harder.
- Sync (REST/gRPC) needs an answer now. Async (messaging) doesn't and survives downtime.
