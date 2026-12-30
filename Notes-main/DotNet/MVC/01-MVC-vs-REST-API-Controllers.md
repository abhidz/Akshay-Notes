# 🎛️ MVC vs REST API (ASP.NET Core)

## 1️⃣ What is MVC?
> A **design pattern** for building web apps by **separating concerns** into three components:

| Part | Role |
|------|------|
| **Model** | Business logic & data |
| **View** | Generates **HTML** pages (Razor Views) |
| **Controller** | Manages user input, processes requests, updates Model/View |

- **MVC** = a **full-stack web framework with UI rendering**.
- **REST API** = a **backend-only architecture** that serves **structured data** (JSON/XML) — **no Views**.

## 2️⃣ Controller base classes

```
ControllerBase → for REST APIs (JSON responses)
Controller     → adds View support (HTML pages) on top of ControllerBase
```
| | **MVC `Controller`** | **API `ControllerBase`** |
|---|---------------------|--------------------------|
| Parent | `Controller` | `ControllerBase` (lightweight) |
| Returns | **Views (HTML)** *and* error messages | **JSON/XML data** via `IActionResult` / `ActionResult<T>` |
| `ViewData`, `ViewBag`, `TempData`, `Redirect()` | ✅ | ❌ |
| Helpers | `View()`, `PartialView()`, `Redirect…` | `Ok()`, `BadRequest()`, `NotFound()`… |
| Routing | **Conventional + Attribute** (mainly web pages) | **Attribute routing only** (HTTP services) |
| Model validation | Manual `ModelState.IsValid` | **`[ApiController]` auto-validates → 400** |
| Error handling | Filters → **error pages (HTML)** | Middleware → **JSON** |
| DI | Same — constructor injection or `[FromServices]` | Same |

> ✅ **An MVC controller is also an API controller at its core**, because it inherits from `ControllerBase`.
> `[ApiController]` improves API **validation, error handling, input binding** (no manual `ModelState.IsValid` check; returns 400 automatically).

## 3️⃣ MVC vs API — which to choose?
| Use **MVC** if… | Use **REST API** if… |
|-----------------|----------------------|
| **Server-rendered** pages/UI interactions (blogs, admin panels) | Backend serving **Angular / React / Vue / mobile** |

---

## 4️⃣ Request life cycle (MVC) 🔁

```
1. Routing                 → determine controller & action
2. Controller initialization → instantiate controller & inject dependencies
3. Action execution        → model binding, validation, run the action
4. Action result processing → decide response type (View, JSON, …)
5. View rendering          → Razor → HTML (MVC only)   |  API: returns JSON (skips views)
6. Response sent to client
```
(Filters run around these stages → [Filters](../DotNet/01-Filters-MVC-and-API.md).)

---

## 🧠 Quick recall
- **`Controller` = ControllerBase + Views.**
- API: attribute routing + `[ApiController]` + JSON.
- MVC today is mostly used for backend APIs; the UI → React/Angular.
