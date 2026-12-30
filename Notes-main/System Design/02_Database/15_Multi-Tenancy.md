# Multi-Tenancy

Concept note (theory + interview prep). Follows [14_2PC-vs-Saga.md](../07_Messaging/14_2PC-vs-Saga.md).

---

## 1. Problem

One Case Management product used by many customer companies (**tenants**): Acme, Globex, Initech.
Acme's agents must see only Acme's cases. Running a separate copy of the whole app per company is expensive.
**Multi-tenancy** = one app serves many tenants, each tenant's data isolated.

## 2. The 3 models

### Model 1: shared database, shared table (`TenantId` column)

```
Cases: Id | TenantId | Status
       1  | Acme     | Open
       2  | Globex   | Open
```

```csharp
public abstract class TenantEntity { public string TenantId { get; set; } = default!; }
public class Case : TenantEntity { public int Id { get; set; } public string Status { get; set; } }

// EF Core global filter: every query automatically adds WHERE TenantId = current tenant
modelBuilder.Entity<Case>().HasQueryFilter(c => c.TenantId == _tenantProvider.TenantId);
```

- Cheapest, scales to thousands of tenants.
- Risk: one missed `WHERE TenantId = ...` leaks data between tenants → the global filter is the protection.
- Every tenant-owned table gets `TenantId`, **including child tables** (safety, filter works without joins, index leads with it).
- No `TenantId` needed on shared reference data (`Countries`, `Currencies`, the `Tenants` table, app-wide settings).
- Use a base class so it is never forgotten. Set `TenantId` automatically in `SaveChanges`.
- Index with `TenantId` **first**: `CREATE INDEX IX_Cases_Tenant_Status ON Cases (TenantId, Status);`

### Model 2: shared database, schema per tenant

`acme.Cases`, `globex.Cases`. 5 tables x 3 clients = 15 tables in one DB; 1,000 clients = 5,000 tables.
Migrations must run for every schema; no cost advantage of Model 1, no isolation advantage of Model 3. **Rarely used.**

### Model 3: database per tenant

```csharp
var connString = _tenantStore.GetConnectionString(tenantId);
optionsBuilder.UseSqlServer(connString);     // pick the DB per request
```

- Strongest isolation, per-tenant backup/restore, big customers can get dedicated hardware.
- No `TenantId` columns needed.
- Most expensive, hardest to operate at thousands of tenants (many DBs, many migrations).

### Comparison

| | Shared table | Schema per tenant | DB per tenant |
|---|---|---|---|
| Isolation | Weakest | Medium | **Strongest** |
| Cost per tenant | **Lowest** | Medium | Highest |
| Scale to many tenants | **Best** | Hard | Hard |
| Risk of data leak | Highest (one missing filter) | Lower | Lowest |
| Per-tenant backup | Hard | Medium | **Easy** |

## 3. What product companies commonly use

| Model | How common | Typical use |
|---|---|---|
| 1. Shared table + `TenantId` | **Most common** for SaaS | Thousands of small/medium customers, cheapest |
| 3. DB per tenant | Common for **enterprise / regulated** | Banks, healthcare, data residency, customers paying for isolation |
| Hybrid (1 + 3) | Very common as product grows | Small tenants share, big ones get their own DB |
| 2. Schema per tenant | **Rare** | Legacy or niche setups |

Decide by **how many tenants and how strict the isolation is**. For hybrid, keep a tenant catalog:

```csharp
var tenant = await tenantCatalog.GetAsync(tenantId);
var connection = tenant.Mode == TenantMode.Dedicated
    ? tenant.ConnectionString          // own database
    : sharedConnectionString;          // shared DB, filtered by TenantId
```

## 4. Noisy neighbour

One tenant's heavy usage slows down everyone else (e.g. Acme runs a huge export, DB CPU 100%, Globex gets slow).
Fixes:
- **Per-tenant rate limits:**
  ```csharp
  RateLimitPartition.GetFixedWindowLimiter(tenantId, _ =>
      new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) });
  ```
- **Quotas** (max rows, storage per tenant).
- **Move the heavy tenant** to a dedicated DB (hybrid).
- Run heavy jobs (exports, reports) in a **background queue**, not on the request path.

## 5. Tenant-aware caching

A cache key without the tenant leaks data:

```csharp
// BAD: Acme's and Globex's case 42 share one key
await cache.GetStringAsync($"case:{id}");

// GOOD: tenant is part of the key
await cache.GetStringAsync($"t:{tenantId}:case:{id}");
```

Rule: **every cache key includes the tenant ID** (shared cache).

## 6. Tenant claim in auth

The tenant comes from the **validated login token**, never from something the client chooses.

```json
{ "sub": "ravi", "tenant_id": "acme", "role": "agent" }
```

```csharp
public class TenantProvider : ITenantProvider
{
    public TenantProvider(IHttpContextAccessor accessor)
        => TenantId = accessor.HttpContext!.User.FindFirst("tenant_id")!.Value;

    public string TenantId { get; }
}
```

This `TenantId` feeds the EF global query filter and the cache keys.
Security: don't trust a `tenantId` in the URL or body (same issue as IDOR). Take it from the token and reject a request if the URL's tenant differs from the token's.

The tenant ID must flow through **everything**: queries, cache keys, background jobs, logs, file paths.

## 7. Interview Answer

"I'd start with a shared database and a `TenantId` on every tenant-owned table, enforced by a global query filter. For large or regulated tenants I'd move them to a dedicated database behind a tenant catalog. I'd put the tenant ID in cache keys and take it from the JWT, not from the request."

## 8. Interview One-Liners

- Three models: shared table (`TenantId`), schema per tenant, DB per tenant.
- Shared table = cheapest, but a missed filter leaks data → EF global query filter.
- Schema per tenant is rarely used. DB per tenant = strongest isolation, costly at scale.
- Hybrid is common: small tenants share, big ones get a dedicated DB.
- Noisy neighbour → per-tenant rate limits, quotas, move the tenant, background jobs.
- Tenant ID in every cache key. Tenant comes from the JWT claim, not the URL.
