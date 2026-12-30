# 8. CorrelationId (Request Tracing Across Services)

Status: implemented in EC.Api (HTTP middleware + ambient context). Not yet propagated into EC.NotificationService's own logs.

---

## 1. Real Production Problem

A case crosses EC.Api → EC.NotificationService (and later Onboarding/Screening/Participants). Support asks "why did this request fail?" and you only have a `CaseId` once a case actually gets created — nothing ties together logs for requests that fail *before* that point, or requests that aren't about a single case at all.

Previously: `CorrelationId` was just `CaseId` reused, set deep inside `CaseCreatedDomainEventHandler`. That only works because every step here happens to be "about one case" — it breaks down the moment a flow has no single entity id (e.g. a search, a batch action, a UI click that fails validation before any API call).

---

## 2. Why Existing Design Fails

| What fails | What production needs |
|---|---|
| Id only exists after a `Case` is created | An id from the **first moment the request enters the system** |
| Id reused from a business field (`CaseId`) | A dedicated, purpose-built id that exists regardless of business outcome |
| No way for the UI to tie its own error screen to a backend log line | Id **echoed back** to the caller on the response |
| Domain/aggregate/entity classes had to know about it (when first tried) | Domain layer should stay business-only, correlation is a cross-cutting concern |

---

## 3. Architecture

```mermaid
flowchart LR
    UI -->|X-Correlation-Id header, optional| MW[CorrelationIdMiddleware]
    MW -->|reuse header or Guid.NewGuid| CTX[ICorrelationContext scoped]
    MW -->|LogContext.PushProperty| LOGS[Every log line this request]
    MW -->|response header| UI
    CTX -->|read later, no param threading| DEH[CaseCreatedDomainEventHandler]
    DEH -->|CaseCreatedEvent.CorrelationId| BUS[RabbitMQ]
    BUS --> NS[ec-notification]
```

**Standard/textbook pattern:** UI sends `X-Correlation-Id` if it has one (continuing an existing flow), or sends nothing. API middleware: header present + valid → reuse it; missing/invalid → generate a new `Guid`. Either way it's echoed back on the response so the UI can log/display it (error screens, support tickets).

**Who decides "same flow" vs "new flow"?** The frontend developer, not the backend. Reuse the id only while still inside one logical business operation across multiple HTTP calls (polling, multi-step wizard, retry). A new/unrelated user action should not carry the old id forward.

### Pattern spotlight: Ambient Accessor

A general pattern, not specific to `CorrelationId` — any value that's relevant to "the current operation" but isn't a business parameter of the method that needs it.

- **Definition:** make a value available anywhere in the call stack without passing it explicitly as a parameter through every layer in between. Set once near the entry point, read later via DI wherever needed.
- **Mechanism used here:** a scoped (per-request) service (`ICorrelationContext`), set by the middleware, injected by constructor into whatever handler needs it later.
- **Same idea elsewhere in .NET:** `IHttpContextAccessor` (access the current `HttpContext` deep inside a service without passing it down), `ClaimsPrincipal`/`Thread.CurrentPrincipal` (current user).
- **Not the same as Service Locator (anti-pattern):** Service Locator hides the *dependency itself* (you call `locator.Get<T>()` from anywhere, unclear what a class needs). Ambient accessor is still an explicit constructor-injected dependency (`ICorrelationContext`) — only the *value inside it* is ambient, not the dependency.
- **Honest trade-off:** a method depending on ambient state isn't obvious just from its own parameters — you have to know the convention. Fine for true cross-cutting concerns (correlation, current user); a smell if used for actual business data.

---

## 4. Practical Implementation

1. `CorrelationIdMiddleware` in EC.Api: reads `X-Correlation-Id`, parses as `Guid` (generates one if missing/invalid), pushes it to Serilog's `LogContext`, sets it on a scoped `ICorrelationContext`, echoes it on the response header.
2. `ICorrelationContext` (scoped, one instance per request) — an **ambient accessor**, same idea as `IHttpContextAccessor`: set once near the entry point, read anywhere later via DI without passing it as a parameter through every method in between.
3. Domain layer (`Case`, `CaseAggregate`, `CaseCreatedDomainEvent`, `CreateCaseCommand`) stays untouched — no `CorrelationId` parameter anywhere. It is not a business concept.
4. Only `CaseCreatedDomainEventHandler` (the component that actually publishes to RabbitMQ) injects `ICorrelationContext` and reads `CorrelationId` from it when building `CaseCreatedEvent`.

### Why not thread it through the command/aggregate/domain event instead?

Tried first, then reverted: passing `correlationId` through `CreateCaseCommand` → `CaseAggregate.Create` → `Case` constructor → `CaseCreatedDomainEvent` works, but it leaks an infrastructure/observability concern into domain signatures that should only describe business data. The ambient accessor keeps the domain pure and only exposes `CorrelationId` to the one place that needs it (the handler that talks to the message bus).

| Approach | Pros | Cons |
|---|---|---|
| Thread through parameters | Explicit, easy to trace in code | Pollutes every layer's signature with a non-business parameter |
| Ambient accessor (`ICorrelationContext`) | Domain stays pure, no signature pollution | Slightly hidden — depending on it isn't obvious from a method's own parameters |

---

## 5. .NET Code Mapping

| Piece | Where | What it does |
|---|---|---|
| `CorrelationIdMiddleware` | `EC.Api/Middleware/CorrelationIdMiddleware.cs` | Resolve/generate id, push to `LogContext`, set `ICorrelationContext`, echo response header |
| `ICorrelationContext` / `CorrelationContext` | `EC.Application/Common/` | Scoped ambient holder for the current `CorrelationId` |
| `services.AddScoped<ICorrelationContext, CorrelationContext>()` | `ApplicationRegistration.cs` | One instance per HTTP request |
| `CaseCreatedDomainEventHandler` | `EC.Application/Case/Create/` | Injects `ICorrelationContext`, sets `CaseCreatedEvent.CorrelationId` from it |

```csharp
public async Task InvokeAsync(HttpContext context, ICorrelationContext correlationContext)
{
    var correlationId = context.Request.Headers.TryGetValue(HeaderName, out var existing) && Guid.TryParse(existing, out var parsed)
        ? parsed
        : Guid.NewGuid();

    correlationContext.CorrelationId = correlationId;

    context.Response.OnStarting(() =>
    {
        context.Response.Headers[HeaderName] = correlationId.ToString();
        return Task.CompletedTask;
    });

    using (LogContext.PushProperty("CorrelationId", correlationId))
    {
        await _next(context);
    }
}
```

```csharp
var caseCreatedEvent = new CaseCreatedEvent { CaseId = notification.CaseId, CorrelationId = _correlationContext.CorrelationId };
```

Query in Grafana: `{service=~"ec-api|ec-notification"} | json | CorrelationId="<id>"`.

Not done (later): read `CorrelationId` off the incoming MassTransit message in `ec-notification` and push it into that service's own `LogContext`, so its logs also carry it automatically (currently only `ec-api`'s request does, via this middleware).

**TODO (roadmap #11, Distributed Tracing / OpenTelemetry): look into `AsyncLocal<T>` / `Activity.Current`** — the lower-level ambient mechanism (flows across `async`/`await` without needing DI scope), used by OpenTelemetry to propagate trace context automatically. Don't forget this when that topic comes up.

---

## 6. Trade-offs

- `CaseId`-as-`CorrelationId` (previous approach): zero extra code, fine for single-entity flows, but doesn't exist for pre-entity failures or multi-entity flows.
- Dedicated `CorrelationId` + ambient accessor (current): one extra moving part (`ICorrelationContext`), but works for every request regardless of business outcome, and keeps domain layer clean.

---

## 7. How AWS Provides This

- API Gateway / ALB auto-generates a request id (`X-Amzn-Trace-Id`) per request, similar role to our `X-Correlation-Id`.
- AWS X-Ray extends this into full distributed tracing (per-hop timing), which is the AWS equivalent of OpenTelemetry (roadmap #11, not yet covered here).
