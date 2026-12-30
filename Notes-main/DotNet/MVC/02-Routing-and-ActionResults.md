# 🧭 MVC Routing & ActionResult Types

## 1️⃣ Routing — URL → controller action

| Style | Description | Where |
|-------|-------------|-------|
| **Conventional** (default for MVC) | **Pattern-based** global template | `RouteConfig.cs` (.NET Framework) or `Startup/Program.cs` (.NET Core) |
| **Attribute** | Routes defined **directly on controllers/actions** | Introduced in **MVC 5**, available in .NET Core |

```csharp
// Conventional (.NET Framework)
routes.MapRoute(
    name: "Default",
    url: "{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional });

// Attribute
[Route("product/details/{id}")]          // custom URL pattern
public IActionResult Details(int id) => View();
```
| URL | Calls |
|-----|-------|
| `/Home/Index` | `HomeController.Index()` |
| `/Product/Details/5` | `ProductController.Details(5)` |
| `/product/details/5` (attribute) | `Details(5)` |

- **MVC** uses **both** conventional & attribute routing (mainly for web pages).
- **REST APIs** use **attribute routing** only.
→ Deeper: [Routing](../DotNet/06-Routing.md).

---

## 2️⃣ `ActionResult` — base class of all controller results

| Result | Code | Returns |
|--------|------|---------|
| `ViewResult` | `return View();` | A View (HTML) |
| `PartialViewResult` | `return PartialView();` | A partial view |
| `JsonResult` | `return Json(data);` | JSON |
| `ContentResult` | `return Content("Hello, World!");` | Raw text |
| `FileResult` | `return File("path", "mimeType");` | File download |
| `RedirectResult` | `return Redirect("url");` | Redirect to URL |
| `RedirectToActionResult` | `return RedirectToAction("Action");` | Redirect to action |
| `Ok()` | `return Ok(data);` | **200** |
| `Created()` | `return Created(uri, data);` | **201** |
| `NoContent()` | `return NoContent();` | **204** |
| `BadRequest()` | `return BadRequest("msg");` | **400** |
| `Unauthorized()` | `return Unauthorized();` | **401** |
| `NotFound()` | `return NotFound();` | **404** |
| `HttpStatusCodeResult` | `new HttpStatusCodeResult(404)` | Any status (classic MVC) |

> **MVC returns `ActionResult` (can return Views); REST APIs return data via `IActionResult` / `ActionResult<T>`.**
→ [Return types](../DotNet/08-Return-Types-from-Controller.md).
