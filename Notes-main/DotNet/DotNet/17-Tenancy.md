# 🏢 Multi-Tenancy

> **One line:** One application serves **multiple customers (tenants)** while **isolating** their data, config, and functionality.

A **tenant** = a group or organization using the app.

## 1️⃣ Single vs Multi

| | Single-Tenant | Multi-Tenant |
|---|---------------|--------------|
| Instances | **One instance per tenant** (separate deployment per customer) | **One app** serves all tenants |
| Cost | High | ✅ Shared resources, cost-efficient |
| Isolation | Strongest | Needs careful design |
| Scaling | Per customer | ✅ Handle tenant growth without new deployments |

## 2️⃣ Key components

| Component | How |
|-----------|-----|
| **Tenant identification** | Subdomain (`tenant1.example.com`), custom header (`X-Tenant-ID`), JWT claim, route |
| **Data isolation** | ① Separate **database per tenant** ② **Schema** per tenant ③ **Shared DB + `TenantId` column** (EF Core global query filter) |
| **Config per tenant** | Customizations, features, branding |

## 3️⃣ Typical EF Core approach

```csharp
// Resolve tenant (e.g. from header) in middleware/service
public interface ITenantProvider { string TenantId { get; } }

// Global query filter → every query auto-filtered
modelBuilder.Entity<Order>().HasQueryFilter(o => o.TenantId == _tenantProvider.TenantId);
```

## 4️⃣ Benefits
- Multi-customer support from a single app
- Cost efficiency (shared resources + tenant-specific customization)
- Scalability

📖 Reference: *Multi-tenant applications with EF Core* — milanjovanovic.tech

> 🧠 Choose isolation level by **security needs vs cost**: DB-per-tenant (most isolated) → shared DB with TenantId (cheapest).
