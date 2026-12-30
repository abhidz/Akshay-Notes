# 20. EF Core, Pagination, Multi-Tenancy: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 20)
Notes: [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md), [7_Pagination-Offset-vs-Keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [15_Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** the note and code to open for detail.

Honest scope: my repo does not have a multi-tenant implementation, keyset pagination, or bulk insert code. Those answers are the technically correct approach from my notes, not claims about my code. What my repo does have: a projection read service with `AsNoTracking` ([CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs)), a scoped `DbContext` with a SaveChanges interceptor ([ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs)), and a per-IP rate limiter at the gateway ([Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)).

---

## 1. 🔥 How do you detect and fix N+1 in an EF Core application?

**Say it:**
"N+1 is one query for a list, then one extra query per row to load related data. It looks fine with 10 rows in dev and kills production with 100,000. To detect it, I log the SQL: if I see the same statement repeated with different ids, that is it. Better, I count queries per request using OpenTelemetry traces, MiniProfiler or Application Insights. A list endpoint should run 1 to 3 queries, not 100. Code smells are a `foreach` touching a navigation property that was not loaded, a query inside a loop, and lazy loading proxies turned on. To fix it: for read endpoints I use projection, `Select` into a DTO, so SQL does one JOIN and returns only the needed columns. When I need the entity, I use `Include`, with `AsSplitQuery` for big collections. And I keep lazy loading off, so a missing include fails loudly instead of silently running queries."

**Why it's true:**
- Cost model: 101 queries at about 2 ms each is about 200 ms. At 10,000 rows, 20 seconds. Round trips dominate.
- With lazy loading off, the navigation is `null` and you notice immediately in a test.
- Prevent regression: in integration tests, assert the query count with a `DbCommandInterceptor` or a logger counter. A test that says "this endpoint runs at most 3 queries" catches it in CI.
- Another hidden N+1: calling `.ToList()` early and then filtering in memory, or `Any()` per item inside a loop. Both look like normal LINQ.

```csharp
// BAD: N+1 (with lazy loading or navigation access after the fact)
var orders = await db.Orders.ToListAsync(ct);
foreach (var o in orders) names.Add(o.Customer.Name);

// GOOD: projection, one query
var rows = await db.Orders
    .AsNoTracking()
    .Select(o => new OrderRow(o.Id, o.Customer.Name, o.Total))
    .ToListAsync(ct);

// Detect: log SQL in dev
optionsBuilder.LogTo(Console.WriteLine, LogLevel.Information);
```

**Trap:** *"Does `AsNoTracking` fix N+1?"* → "No. It reduces per-row work in EF, not the number of queries. N+1 is fixed by changing how many queries run."

**More:** [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md) (sections 2 to 5). Code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) uses a projection with `AsNoTracking`, so there is no entity loading and no N+1.

---

## 2. `Include` vs split queries vs projection (`Select`): when each?

**Say it:**
"Projection is my default for read endpoints. I select only the columns the response needs, SQL does the joins, and EF does not even track the result. I use `Include` when I load an entity to modify it, because I need the real tracked entity graph. With `Include` of a reference, like Order to Customer, a single JOIN is fine. With `Include` of one or more collections, a single query repeats the parent columns for every child, and with two collections it multiplies rows, a cartesian explosion. There I add `AsSplitQuery`, which sends one query per collection. The trade-off is more round trips and the data can change between queries, so there is no snapshot consistency unless I use a transaction."

**Why it's true:**
- EF Core 5+ has split queries. Single query is the default, and EF logs a warning for multiple collection includes without a query splitting behaviour set.
- Split queries need a deterministic order of the parent query, otherwise results can mismatch. EF handles this by repeating ordering, so give it a stable `OrderBy`.
- With `Take`/`Skip` and collection includes, split query is usually better, since paging a row-multiplied join is awkward.
- Projection avoids loading large columns (blobs, long text) you do not need.
- I can set `UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery)` globally, and use `AsSingleQuery()` where I want the single query. I measure both on real data volumes.

```csharp
// Edit scenario: need tracked entity with children
var customer = await db.Customers
    .Include(c => c.Orders)
    .AsSplitQuery()
    .SingleAsync(c => c.Id == id, ct);

// Read scenario: DTO
var dto = await db.Customers
    .Where(c => c.Id == id)
    .Select(c => new CustomerDto(c.Id, c.Name, c.Orders.Count, c.Orders.Max(o => o.CreatedAt)))
    .SingleAsync(ct);
```

**Trap:** *"Is split query always faster?"* → "No. Two small collections on a small parent set may be faster in one query. I measure with the real data."

**More:** [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md) (sections 2 and 3). Code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs).

---

## 3. When is raw SQL or Dapper better than EF Core?

**Say it:**
"EF Core is my default for writes and for most reads, because it gives me change tracking, migrations and type safety. I reach for raw SQL or Dapper when the query is something LINQ does badly: reporting queries with window functions, CTEs, `PIVOT`, or hints like `UPDLOCK`; bulk operations; or an extremely hot read path where I measured that materialisation overhead matters. EF has an escape hatch, `FromSql`, `SqlQuery<T>`, and `ExecuteSql`, so I often stay inside EF and keep the same connection and transaction. Dapper is a thin mapper with very low overhead. I use it for read models in CQRS, where I want hand-tuned SQL and no tracking. I decide by measuring, not by taste."

**Why it's true:**
- Always parameterise. `FromSqlInterpolated` and `SqlQuery` turn interpolated values into parameters. `FromSqlRaw` with string concatenation is a SQL injection hole.
- Raw SQL gives up compile-time checks of column names. Cover it with an integration test against a real SQL Server (Testcontainers).
- Dapper and EF can share the transaction: `db.Database.GetDbConnection()` and `db.Database.CurrentTransaction.GetDbTransaction()`.
- Compiled queries (`EF.CompileAsyncQuery`) and no-tracking narrow the gap for hot paths before I give up EF.
- Raw SQL hides from query filters. A tenant filter will not apply to a non-composable raw query, so tenant id must be in the SQL.

```csharp
// Stay in EF, keep transaction
var rows = await db.Database
    .SqlQuery<SalesRow>($"""
        SELECT CustomerId, SUM(Total) AS Total,
               RANK() OVER (ORDER BY SUM(Total) DESC) AS Rnk
        FROM Orders WHERE CreatedAt >= {from}
        GROUP BY CustomerId
        """)
    .ToListAsync(ct);

// Dapper on the same connection
var conn = db.Database.GetDbConnection();
var items = await conn.QueryAsync<OrderRow>(
    "SELECT Id, Total FROM Orders WHERE CustomerId = @c", new { c = customerId });
```

**Trap:** *"Is Dapper always faster?"* → "For simple queries the gap is small once EF uses no-tracking. The bigger win is usually the SQL itself, not the mapper."

**More:** [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md). CQRS read side: [6_CQRS](../../10_Architecture-And-Distributed-Theory/6_CQRS.md), code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs).

---

## 4. Tracking vs no-tracking queries: what is the real performance difference?

**Say it:**
"With tracking, EF keeps a snapshot of every entity it loads, and on `SaveChanges` it compares them to detect changes. It also does identity resolution, so the same row always gives the same object. That costs CPU and memory per row. `AsNoTracking` skips that. For a small result, like 1 to 20 rows, the difference is tiny. For large result sets, thousands of rows, no-tracking is noticeably faster and uses much less memory, but the exact gain depends on the entity shape, so I measure with BenchmarkDotNet. The rule is simple: if I will modify and save it, track it. If it is a read-only endpoint, use no-tracking, or better, project to a DTO, which is not tracked anyway."

**Why it's true:**
- No-tracking does not do identity resolution, so the same row joined many times gives many separate objects. `AsNoTrackingWithIdentityResolution` fixes that at some cost.
- A `DbContext` that tracks tens of thousands of entities makes `SaveChanges` and `DetectChanges` slow. Keep contexts short-lived and clear with `ChangeTracker.Clear()` in batch jobs.
- Default can be set: `UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)` for read-only contexts, then opt-in with `AsTracking()`.
- Do not quote "X% faster" as a fact. It varies with row count, columns, and navigation fixup.

```csharp
// read endpoint
var list = await db.Cases.AsNoTracking().Where(c => c.Status == status).ToListAsync(ct);

// batch job: do not let the tracker grow
foreach (var chunk in ids.Chunk(1000))
{
    // ... load, change, SaveChanges
    db.ChangeTracker.Clear();
}
```

**Trap:** *"I loaded with `AsNoTracking`, changed a property and called `SaveChanges`. Nothing saved. Why?"* → "No-tracked entities are not watched. I must `Attach` or `Update` it, or just load it tracked for edits."

**More:** [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md) (section 3 table). Code: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) line using `AsNoTracking()`.

---

## 5. 🔥 Offset pagination is slow on page 50,000. Why, and what do you use instead?

**Say it:**
"`OFFSET 1000000 ROWS FETCH NEXT 20 ROWS ONLY` cannot jump to row one million. The engine must read and throw away the first million rows, then return 20. So page 1 is fast and page 50,000 is far slower, even though both return 20 rows. It also has a correctness problem: if a row is inserted while the user pages, the next page repeats or skips a row. Also, the total count for 'page x of y' needs a `COUNT(*)`, which is another scan. The fix is keyset pagination. The client sends back the last key it saw, and I query `WHERE Id > @lastId ORDER BY Id` with `TOP 20`. That is an index seek, so every page costs the same, and it is stable under inserts. It needs an index on the sort columns."

**Why it's true:**
- Offset cost grows linearly with the offset. A deep page can mean reading millions of index entries.
- Deep paging is also an abuse vector. Cap the maximum page and page size in the API.
- Keyset needs a unique ordering. For a non-unique sort like `CreatedAt`, add `Id` as a tiebreaker and index `(CreatedAt, Id)`.
- Return an opaque cursor (base64 of last sort values), so clients do not build the filter themselves.
- If the table is small or users need to jump to a page number, offset is fine.

```csharp
public record Page<T>(IReadOnlyList<T> Items, string? NextCursor);

public async Task<Page<OrderRow>> GetAsync(long? afterId, int size, CancellationToken ct)
{
    size = Math.Clamp(size, 1, 100);
    var q = db.Orders.AsNoTracking();
    if (afterId is not null) q = q.Where(o => o.Id > afterId);

    var items = await q.OrderBy(o => o.Id)
        .Take(size + 1)                       // fetch one extra to know if there is a next page
        .Select(o => new OrderRow(o.Id, o.Total))
        .ToListAsync(ct);

    var hasMore = items.Count > size;
    if (hasMore) items.RemoveAt(items.Count - 1);
    return new Page<OrderRow>(items, hasMore ? Encode(items[^1].Id) : null);
}
```

**Trap:** *"Can I make offset faster with an index?"* → "An index makes the sort free, but it still walks and discards N entries. Only a seek on the last key avoids that."

**More:** [7_Pagination-Offset-vs-Keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md) (sections 2 to 4).

---

## 6. Keyset pagination: what are its limits (random page jumps, sort changes)?

**Say it:**
"Keyset gives up random access. I can go next and previous, but I cannot jump to page 300, because there is no row count to skip. Changing the sort order is the second limit: the cursor holds values for one specific sort, and each sort needs its own supporting index. A user-selectable sort on 8 columns means 8 indexes, or I restrict allowed sorts. Third, the sort key must be unique and stable, so I add `Id` as a tiebreaker, and a column that can be updated, like `LastModified`, can make a row move while paging. Fourth, going backwards needs the reverse query. And nullable sort columns make the comparison logic messy. So for feeds, infinite scroll and APIs I use keyset, and for admin grids with page numbers on small data I keep offset."

**Why it's true:**
- Multi-column keyset in plain SQL: `WHERE (CreatedAt < @t) OR (CreatedAt = @t AND Id < @id)`. SQL Server has no row-value comparison `(a,b) < (x,y)`, so write it out. Check the plan still seeks.
- A total count is not free either. Show 'more' instead of 'page 1 of 5000', or cache an approximate count.
- Cursor must be tamper-safe if it contains filter state. Sign it or keep only the sort values and re-apply authorisation on the server.
- Hybrid: keyset for user flow, and a separate 'jump to date' control, which becomes a keyset start point.

```csharp
// Sort by CreatedAt desc, tiebreak Id desc. Index: (CreatedAt DESC, Id DESC)
var q = db.Orders.AsNoTracking();
if (cursor is not null)
    q = q.Where(o => o.CreatedAt < cursor.CreatedAt ||
                    (o.CreatedAt == cursor.CreatedAt && o.Id < cursor.Id));

var page = await q.OrderByDescending(o => o.CreatedAt).ThenByDescending(o => o.Id)
                  .Take(size + 1).ToListAsync(ct);
```

**Trap:** *"The product team wants page numbers and a sort on any column."* → "I offer page numbers only on small, filtered sets, and limit the sortable columns to those I index. Otherwise it is a search problem, and I use a search engine."

**More:** [7_Pagination-Offset-vs-Keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md) (sections 4 and 5), [17_Search](../../02_Database/17_Search.md).

---

## 7. Multi-tenancy: shared database with a tenant id vs schema per tenant vs database per tenant. Trade-offs?

**Say it:**
"Shared database with a `TenantId` column is the cheapest and scales to thousands of tenants. The risk is isolation, one missed filter leaks data, so I enforce it with an EF global query filter and, for defence in depth, SQL Server row-level security. Schema per tenant sits in the middle, but you get thousands of tables and migrations per schema, with no real cost or isolation benefit, so I rarely choose it. Database per tenant has the strongest isolation, per-tenant backup and restore, and I can give a big customer dedicated hardware or data residency. It costs more and migrations and monitoring multiply. In practice many products end up with a hybrid: small tenants share a database, large or regulated ones get their own, selected through a tenant catalog. I decide by tenant count and how strict the customers' isolation requirements are."

**Why it's true:**
- Shared table: put `TenantId` first in indexes, `(TenantId, Status)`, because every query filters by it. Include it on child tables too.
- Per-tenant restore in a shared DB is hard: you cannot restore one tenant without custom tooling.
- DB per tenant needs connection pool awareness: 2,000 databases means many pools. Azure elastic pools help share resources.
- Switching model later is expensive. Keep tenant id in code paths from day one so moving a tenant to a dedicated DB is possible.
- Do not claim what I used if I did not: my repo has no tenant code, this is the design I would apply.

```csharp
public abstract class TenantEntity { public string TenantId { get; set; } = default!; }

// shared-table model: filter
modelBuilder.Entity<Case>().HasQueryFilter(c => c.TenantId == _tenant.TenantId);

// hybrid model: pick the connection per request from a catalog
var t = await catalog.GetAsync(tenantId, ct);
options.UseSqlServer(t.Mode == TenantMode.Dedicated ? t.ConnectionString : sharedConnection);
```

**Trap:** *"Why not schema per tenant, it is a nice middle?"* → "Migrations run per schema, the plan cache and metadata grow with schema count, and I still do not get per-tenant hardware. It rarely wins."

**More:** [15_Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md) (sections 2 and 3). Related: [15_Database-Partitioning](../../02_Database/15_Database-Partitioning.md), [16_Database-Sharding](../../02_Database/16_Database-Sharding.md).

---

## 8. How do you guarantee one tenant can never read another tenant's rows? (query filters, row-level security)

**Say it:**
"I never rely on one layer. Layer one: the tenant id comes only from the validated token claim, never from the URL or body. Layer two: an EF Core global query filter on every tenant-owned entity, so every LINQ query gets `WHERE TenantId = @current` automatically, and `SaveChanges` stamps and verifies the tenant id on writes. Layer three: SQL Server row-level security. I set the tenant in `SESSION_CONTEXT` when the connection opens, and a security policy with a predicate function filters and blocks rows at the database, so even raw SQL, a forgotten `IgnoreQueryFilters`, or a bug in a report cannot cross tenants. Then tests: an integration test creates data for two tenants and asserts that tenant A can never see B, across every endpoint. And every cache key includes the tenant id."

**Why it's true:**
- Query filter holes: `IgnoreQueryFilters()`, raw SQL that is not composed, `ExecuteSql`, Dapper, stored procedures, and joins to unfiltered tables. Filters do not protect those. Grep for `IgnoreQueryFilters` in code review, and allow it only in an audited admin path.
- Filter on a DbContext member: the filter expression reads the tenant from the context instance, so each context uses its own tenant. With `AddDbContextPool`, never keep per-request tenant state in a pooled context field without resetting it. *verify* pooling behaviour for your EF version.
- Row-level security needs the connection to carry the tenant: with connection pooling, set `SESSION_CONTEXT` on every connection open (an interceptor on `ConnectionOpened`), and the app login must not be `db_owner`, or it can bypass the policy.
- Composite keys or foreign keys including `TenantId` stop a child row pointing at another tenant's parent.
- Background jobs and message consumers need the tenant id in the message too, since there is no HTTP user.

```csharp
modelBuilder.Entity<Case>().HasQueryFilter(c => c.TenantId == _tenant.TenantId);

// SaveChanges: stamp and verify
foreach (var e in ChangeTracker.Entries<TenantEntity>())
{
    if (e.State == EntityState.Added) e.Entity.TenantId = _tenant.TenantId;
    else if (e.State is EntityState.Modified or EntityState.Deleted
             && e.Entity.TenantId != _tenant.TenantId)
        throw new InvalidOperationException("Cross-tenant write blocked.");
}
```

```sql
CREATE FUNCTION Security.fn_TenantPredicate(@TenantId NVARCHAR(50))
RETURNS TABLE WITH SCHEMABINDING AS
RETURN SELECT 1 AS ok WHERE @TenantId = CAST(SESSION_CONTEXT(N'TenantId') AS NVARCHAR(50));

CREATE SECURITY POLICY Security.TenantPolicy
ADD FILTER PREDICATE Security.fn_TenantPredicate(TenantId) ON dbo.Cases,
ADD BLOCK  PREDICATE Security.fn_TenantPredicate(TenantId) ON dbo.Cases AFTER INSERT
WITH (STATE = ON);
```

**Trap:** *"The query filter already adds `WHERE TenantId`. Why also RLS?"* → "Because a filter is application code and one `IgnoreQueryFilters` or raw query breaks it. RLS enforces it in the database, as a second wall."

**More:** [15_Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md) (sections 1, 5 and 6: query filter, cache keys, tenant claim). Cache key side: [5_Redis-Caching](../../03_Caching-And-CDN/5_Redis-Caching.md).

---

## 9. A noisy tenant slows everyone down. What do you do?

**Say it:**
"First I prove it is one tenant: I need metrics tagged by tenant, so I can see request rate, query time and DB CPU per tenant. Then I limit the blast radius at several layers. Per-tenant rate limits and quotas at the gateway or API, partitioned by the tenant claim, so one tenant cannot use more than its share. Cap page sizes and export sizes. Move heavy work like exports and reports to a background queue with per-tenant concurrency limits, so they do not run on the request path. Add query timeouts. If the tenant keeps growing, I move it to its own database or its own compute tier, which the hybrid model allows. On Azure SQL I can use elastic pools, and on-prem the Resource Governor, to cap CPU and memory per workload."

**Why it's true:**
- Rate limiting by IP is not tenant fairness. My gateway limiter is fixed-window per client IP ([Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)). For tenants, I would change the partition key to the tenant claim.
- Return `429` with `Retry-After`, so well-behaved clients back off. See the 429 answer in section 21.
- Noisy neighbour can also be at the database: lock contention, tempdb, buffer pool. Per-tenant metrics show which.
- Fairness in queues: one queue per tenant tier, or weighted consumption, so a giant import does not starve small tenants.
- Communicate quotas in the contract and pricing, so a limit is a product decision, not a surprise.

```csharp
options.AddPolicy("per-tenant", ctx =>
    RateLimitPartition.GetTokenBucketLimiter(
        ctx.User.FindFirst("tenant_id")?.Value ?? "anon",
        _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 200, TokensPerPeriod = 100,
            ReplenishmentPeriod = TimeSpan.FromSeconds(10), QueueLimit = 0
        }));
```

**Trap:** *"The limit is per app instance. Is it still correct with 3 replicas?"* → "No, each replica counts separately, so the real limit is 3x. For an exact limit I use a shared counter in Redis, or do it at the gateway."

**More:** [15_Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md) (section 4, noisy neighbour), [14_RateLimiting](../../04_APIs-And-Realtime/14_RateLimiting.md). Code: [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs).

---

## 10. How do you run migrations across 2,000 tenant databases?

**Say it:**
"Not from app startup. With 2,000 databases I treat migration as a controlled rollout pipeline. I keep a tenant catalog with each tenant's connection string and its current schema version. I generate an idempotent SQL script or an EF migration bundle in CI, then a runner applies it to tenants in batches, with a concurrency cap so I do not overload the servers, retries for transient failures, and a record of success or failure per tenant. I start with a canary group of a few internal or low-risk tenants, check, then widen in rings. Because old and new app versions run side by side during the rollout, every migration has to be backward compatible: expand, deploy, then contract. If one tenant fails, the others carry on, and the failed one is flagged and retried, rather than stopping the whole run."

**Why it's true:**
- `dotnet ef migrations bundle` creates an executable that applies migrations to a connection string, easy to run from a pipeline. `dotnet ef migrations script --idempotent` makes a script that is safe to run twice.
- Never call `Database.Migrate()` in every app instance at startup: 2,000 tenants times N replicas racing, and long locks on live tables.
- The tenant's version table (`__EFMigrationsHistory`) is the truth. The catalog's version is a cache for reporting.
- Cap parallelism, for example 10 to 20 at a time (tune by server load, *verify* by test), and run off-peak for big data changes. Large data migrations in batches.
- Azure Elastic Jobs can run T-SQL across many databases. For shared-DB tenants, one migration covers everyone.
- Schema drift is the risk. Have a verification step that compares each tenant's schema to the expected one.

```csharp
await Parallel.ForEachAsync(tenants, new ParallelOptions { MaxDegreeOfParallelism = 10 }, async (t, ct) =>
{
    try
    {
        await using var ctx = factory.CreateForTenant(t.ConnectionString);
        await ctx.Database.MigrateAsync(ct);                // or run the bundle
        await catalog.MarkMigratedAsync(t.Id, version, ct);
    }
    catch (Exception ex)
    {
        await catalog.MarkFailedAsync(t.Id, ex.Message, ct);   // continue with the others
    }
});
```

**Trap:** *"A migration fails on tenant 1,203 halfway."* → "Each tenant migration runs in its own transaction where possible and is idempotent, so I fix the cause and re-run for that tenant only."

**More:** [15_Multi-Tenancy](../../02_Database/15_Multi-Tenancy.md) (section 2, model 3: the cost of many databases). Zero-downtime schema pattern: see Q8 in [01_Docker-Containers.md](01_Docker-Containers.md) (expand, deploy, contract).

---

## 11. 🧠 `DbContext` lifetime and thread safety: what bugs have you seen?

**Say it:**
"`DbContext` is not thread-safe and is meant to be short-lived: one per request or one unit of work, which is why `AddDbContext` registers it as scoped. The bugs come from breaking that. One, running two queries on the same context in parallel with `Task.WhenAll`, which throws 'a second operation was started on this context'. Two, a singleton or background service that injects a scoped `DbContext`, either failing at startup with scope validation, or in older code capturing one context forever, so the change tracker grows, data goes stale, and memory leaks. Three, sharing a context across threads in a `Parallel.ForEach`. Four, with `AddDbContextPool`, keeping per-request state in a field, like the tenant id, which leaks to the next request. The fixes: scoped context per request, `IDbContextFactory` for parallel work and background services, creating a scope in hosted services, and `ChangeTracker.Clear()` or a new context per batch."

**Why it's true:**
- `Task.WhenAll` with the same context: fix by awaiting sequentially, or one context per task from the factory.
- A long-lived context tracks every entity it ever loaded. Memory grows and `DetectChanges` gets slow.
- Forgetting `await` also causes the same concurrency error, because the next operation starts while the first is running.
- Pooling: EF resets the tracked state and options, but not your own fields. Use a pooled context only if it has no per-request state, or pass the tenant through a scoped service.
- In my repo each service uses `AddDbContext`, which is scoped: see [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs). The interceptor is registered scoped too, so it follows the same lifetime.

```csharp
// BAD
await Task.WhenAll(db.Orders.CountAsync(ct), db.Customers.CountAsync(ct));   // same db: throws

// GOOD
await using var a = await factory.CreateDbContextAsync(ct);
await using var b = await factory.CreateDbContextAsync(ct);
await Task.WhenAll(a.Orders.CountAsync(ct), b.Customers.CountAsync(ct));

// Background service
using var scope = sp.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

**Trap:** *"Is `DbContext` expensive to create, so should I make it a singleton?"* → "No. Creating one is cheap, the connection comes from the ADO.NET pool. Singleton is the bug, not the optimisation."

**More:** Code: [EC.Persistance ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs), [UnitOfWork.cs](../../../../CoreApplication/EC.Persistance/UnitOfWork.cs), [DomainEventInterceptor.cs](../../../../CoreApplication/EC.Persistance/Interceptors/DomainEventInterceptor.cs). Concurrency background: [18_Concurrency-DotNet-Basics](../../06_DotNet-Concurrency/18_Concurrency-DotNet-Basics.md).

---

## 12. Bulk insert of 1 million rows: how do you do it and what are the options in EF Core?

**Say it:**
"Plain EF `AddRange` and one `SaveChanges` for a million rows is slow and memory hungry, because EF tracks every entity. EF does batch the inserts into fewer round trips, but the tracking cost remains. So I choose by size. For tens of thousands, EF is fine if I chunk it, for example 1,000 to 5,000 rows per `SaveChanges`, turn off auto detect changes, and clear the change tracker after each chunk. For a million rows I use `SqlBulkCopy`, SQL Server's bulk API, which streams rows in a minimally logged path, often orders of magnitude faster. A third-party library like EFCore.BulkExtensions wraps it with EF mapping. For upsert I bulk copy into a staging table and run a `MERGE` or `INSERT ... SELECT`. For updates of many rows I use `ExecuteUpdateAsync`, which is a single set-based statement. I also think about the table: drop or disable non-critical indexes for the load, and load in batches so the log and locks stay small."

**Why it's true:**
- Batching: the SQL Server provider groups statements into batches. The default maximum batch size is small (I recall 42, *verify*), configurable with `MaxBatchSize`.
- Minimal logging for `SqlBulkCopy` needs conditions: `TABLOCK`, recovery model not full (simple or bulk-logged), and a suitable target. Not guaranteed in production on a full-recovery database, so test.
- Speeds depend on hardware, row width and indexes. Do not quote a rows per second number without measuring on your system.
- `SqlBulkCopy` bypasses EF: no value converters, no `SaveChanges` interceptors, no domain events. Map data yourself, and validate before loading.
- Big loads and the outbox: do not create a million outbox messages. Send one summary event.
- Atomicity: a single bulk copy can be one transaction, but a huge one holds log space. Choose batches and make the job resumable and idempotent.

```csharp
// EF with chunking
db.ChangeTracker.AutoDetectChangesEnabled = false;
foreach (var chunk in rows.Chunk(2000))
{
    db.Orders.AddRange(chunk);
    await db.SaveChangesAsync(ct);
    db.ChangeTracker.Clear();
}

// SqlBulkCopy for the big one
var conn = (SqlConnection)db.Database.GetDbConnection();
await conn.OpenAsync(ct);
using var bulk = new SqlBulkCopy(conn, SqlBulkCopyOptions.TableLock, null)
{
    DestinationTableName = "dbo.Orders", BatchSize = 10_000, BulkCopyTimeout = 0
};
await bulk.WriteToServerAsync(dataReader, ct);   // IDataReader streams, no 1M objects in memory

// Set-based update, no loading
await db.Orders.Where(o => o.Status == "Pending" && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, "Expired"), ct);
```

**Trap:** *"Why not just one transaction for all 1M rows, so it is all or nothing?"* → "A huge transaction means huge log, long locks and a long rollback if it fails at row 900,000. I use batches and make the job idempotent and restartable."

**More:** [5_Concurrency-Rowversion](../../02_Database/5_Concurrency-Rowversion.md) (section 5.1, `ExecuteUpdateAsync`), [6_EF-Core-N-Plus-1](../../02_Database/6_EF-Core-N-Plus-1.md) (tracking vs no-tracking).

---

### Quick recall
N+1: log SQL, count queries per request, fix with projection or `Include`, keep lazy loading off. Projection for reads, `Include` for edits, split query for collections. Raw SQL or Dapper for reports, windows, hot paths, always parameterised. Tracking only when saving, `AsNoTracking` or DTO for reads. Offset reads and discards, keyset seeks on the last key. Keyset limits: no page jump, sort needs its own index, needs a tiebreaker. Multi-tenancy: shared table (cheap), DB per tenant (isolated), hybrid via catalog. Isolation: token claim, query filter, SaveChanges stamp, row-level security, cross-tenant tests, tenant in cache keys. Noisy tenant: per-tenant limits, queue heavy jobs, move to dedicated DB. 2,000 DBs: bundle plus runner, rings, capped parallelism, backward-compatible migrations. `DbContext` is scoped and not thread-safe, use the factory for parallel work. Bulk: chunk with tracker cleared, `SqlBulkCopy` for millions, `ExecuteUpdate` for set updates.

Next: Topic 21, HTTP Resilience.
