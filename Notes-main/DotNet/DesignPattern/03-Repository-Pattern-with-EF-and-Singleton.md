# 🗄️ Repository Pattern with EF & 🔒 Singleton vs Static

## 1️⃣ Repository pattern — even though EF already uses it internally?

### EF vs Repository

| | **EF Core (DbContext/DbSet)** | **Repository Pattern** |
|---|------------------------------|------------------------|
| Nature | Built-in repository + unit-of-work-like functionality (`Find()`, `Add()`…) | Abstraction **you** write |
| Scope | **Relational DBs only** (SQL Server, Oracle…) | **Technology-agnostic** — files, APIs, NoSQL, DBs |
| Testing | Harder to mock | **Easily mocked** for unit tests |
| Custom logic | — | Can add **caching, logging, validation** in repo layer |

### ✅ Why use a Repository with EF
- **Abstracts EF-specific code** → easier to switch data-access technology (Dapper, raw ADO.NET).
- **Separates business logic from data-access logic.**
- Essential for apps with **complex business logic**.
- Mockable → better unit tests.
- Cleaner, maintainable, future-proof architecture.

> 💡 **The real answer:** We *never* change the DB (SQL Server → MySQL almost never happens), **but we do change the *way* we interact with the DB** — ADO.NET → EF → Dapper — so the repository layer protects the controllers/services from that change.
> If the app directly used EF, switching to MySQL/Dapper would impact the application layer; with a repo layer, **no impact on the controller**.

### ❌ When to skip it
- App uses a **single relational DB** and needs **no custom logic or flexibility**.
- You're OK **tightly coupling to EF** and don't foresee changing data-access technology.
- *Not a replacement for the repository pattern in complex scenarios.*

See also: [Repository Debate (.NET)](../DotNet/23-Repository-Pattern-Debate.md).

---

## 2️⃣ Singleton — why not just make it `static`?

| | **Singleton (class with one instance)** | **Static class** |
|---|----------------------------------------|------------------|
| Instance | One real object | No instance |
| OOP features | ✅ Interfaces, inheritance, polymorphism, DI | ❌ **Loses OOP features** |
| Lifetime | Can be created **lazily**, controlled, disposed | **Stays in memory** — can't remove or dispose |
| Testing | Mockable via interface | Hard to mock |
| Thread safety | Must implement | Must handle too |

> Static = *thread-safe? lazy? performant?* — a static class gives performance but **loses lazy loading, DI, and testability**. Prefer **DI singleton** (`AddSingleton<T>()`).

```csharp
public sealed class Config
{
    private static readonly Lazy<Config> _instance = new(() => new Config());   // thread-safe + lazy
    public static Config Instance => _instance.Value;
    private Config() { }
}
```

---

## 🧠 Quick recall
- Repository → protects you from *how* you access data (not *which* DB).
- Skip it for simple CRUD with EF.
- Singleton ≠ static: singleton keeps OOP/DI/lazy.
