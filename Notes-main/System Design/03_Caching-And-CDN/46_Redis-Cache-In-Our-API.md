# Where Redis cache is used in the EC API

It is used in **GET case by ID**. There is no direct cache call in the controller, because MediatR runs the caching code automatically.

## The 4 pieces

| Piece | Where | Job |
|---|---|---|
| Connect to Redis | [Program.cs](../../../CoreApplication/EC.Api/EC.Api/Program.cs#L51) | `AddStackExchangeRedisCache` |
| Plug in the behavior | [ApplicationRegistration.cs](../../../CoreApplication/EC.Application/Registration/ApplicationRegistration.cs#L22) | `AddOpenBehavior(typeof(CachingBehavior<,>))` |
| Mark a query as cacheable | [GetCaseByIdQuery.cs](../../../CoreApplication/EC.Application/Case/Get/GetCaseByIdQuery.cs#L6) | `: ICachedQuery`, with a key and 5-minute expiry |
| Call it | [CaseController.cs](../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs#L38) | `_mediator.Send(new GetCaseByIdQuery { Id = id })` |

Also see: [CachingBehavior.cs](../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) and [ICachedQuery.cs](../../../CoreApplication/EC.Application/Caching/ICachedQuery.cs).

## What happens on a request

```text
Controller -> _mediator.Send(GetCaseByIdQuery)
                 |
           CachingBehavior -- in Redis? -- yes --> return it (no DB call)
                 | no
           GetCaseByIdQueryHandler -> database -> save in Redis (5 min) -> return
```

- A **pipeline behavior** is like **middleware for MediatR**.
- Because of `where TRequest : ICachedQuery`, it runs only for queries with that marker.
- The Redis key is `ec:case:<id>`: `ec:` comes from `InstanceName`, the rest from `CacheKey`.
- A not-found result (null) is not cached.

## Good in this code
If Redis is down, it logs a warning and reads from the database. Redis is only an optimisation.

## One gap
No code removes a cached entry (`RemoveAsync`). If a case changes, users can see **old data for up to 5 minutes**. The usual fix is to remove `case:{id}` after saving the update.

## Interview Q&A
**What is cache-aside?** Read the cache first; on a miss, read the database and store the result in the cache.

**What if Redis is down?** Treat it as a miss and read the database.

**How do you avoid stale data?** Remove the key after an update, and keep an expiry as a safety net.

Related: [Redis basics and cache-aside](8_Redis-Basics-And-Cache-Aside.md)
