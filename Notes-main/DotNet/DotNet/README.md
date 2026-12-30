# 📘 .NET Notes — Index

> Cleaned-up, easy-to-read version of my OneNote `_NET.one` notebook.
> One topic per file. Each ends with a **🧠 Quick recall** section.

## 🧱 Core ASP.NET Core pipeline
| # | Topic | In one line |
|---|-------|-------------|
| 01 | [Filters (MVC & API)](01-Filters-MVC-and-API.md) | 5 filter types, order, Service vs Type filter |
| 02 | [Middleware](02-Middleware.md) | `Use` / `Run` / `Map`, custom middleware, order |
| 03 | [Dependency Injection](03-Dependency-Injection.md) | Lifetimes, factories, scoped-in-singleton trap |
| 04 | [Program.cs (.NET 6+)](04-Program-cs-from-NET6.md) | Minimal hosting flow, no Startup.cs |
| 05 | [Hosting](05-Hosting.md) | Kestrel, IIS, Generic Host, WebApplication |
| 06 | [Routing](06-Routing.md) | UseRouting vs UseEndpoints, attribute routing |

## 🌐 Web API essentials
| # | Topic | In one line |
|---|-------|-------------|
| 07 | [CORS](07-CORS.md) | Browser-enforced cross-origin rules |
| 08 | [Return Types](08-Return-Types-from-Controller.md) | `IActionResult` vs `ActionResult<T>` |
| 09 | [System.Text.Json](09-System-Text-Json.md) | Default serializer, options, converters |
| 10 | [API Versioning](10-API-Versioning.md) | URL/query/header, DTO inheritance, `IActionConstraint` |
| 13 | [Exception Handling](13-Exception-Handling.md) | Global handler middleware |
| 14 | [CancellationToken](14-CancellationToken.md) | Graceful cancel, linked tokens |
| 16 | [Minimal APIs](16-Minimal-APIs.md) | Lightweight endpoints (.NET 6+) |

## 🏗️ Runtime & architecture
| # | Topic | In one line |
|---|-------|-------------|
| 11 | [Background Jobs](11-Background-Jobs.md) | `BackgroundService`, `IHostedService` |
| 12 | [.NET Architecture](12-DotNet-Architecture.md) | CLR, MSIL, Assembly, JIT, Framework vs Core |

## ⚙️ Config & infra
| # | Topic | In one line |
|---|-------|-------------|
| 15 | [Launch & App Settings](15-Launch-and-App-Settings.md) | launchSettings, config precedence, Options pattern |
| 17 | [Tenancy](17-Tenancy.md) | Multi-tenant design & isolation |
| 18 | [Static Files + HTTPS Redirect](18-Static-Files-and-HTTPS-Redirection.md) | `wwwroot`, CDN, 307 |

## ➕ Extra topics found in the notebook
| # | Topic | In one line |
|---|-------|-------------|
| 19 | [Caching & Rate Limiting](19-Caching.md) | Memory vs distributed, response caching |
| 20 | [Logging](20-Logging.md) | Levels, Serilog |
| 21 | [JWT Authentication](21-JWT-Authentication.md) | Access vs refresh token |
| 22 | [Async/Await in REST API](22-Async-Await-in-REST-API.md) | Thread release & scalability |
| 23 | [Repository Debate](23-Repository-Pattern-Debate.md) | DbContext is already a repo |

---

### 🗺️ Request pipeline at a glance
```
Request
  → Exception handler → HTTPS redirect → Static files → Routing → CORS
  → Authentication → Authorization → [your middleware]
  → Endpoint:  Authz filter → Resource filter → Model binding → Action filter
               → Action → Exception filter → Result filter → Response
```
