# 🔐⚡ CSRF, Bundling & Minification, Performance

## 1️⃣ CSRF — Cross-Site Request Forgery

> **CSRF** tricks a user into **unintentionally sending a request from an authenticated session** (transfer money, change password).
> The browser auto-attaches **cookies**, so the forged request looks legitimate.

### Prevention in ASP.NET MVC ✅
1. **Add the token in the form:** `@Html.AntiForgeryToken()`
2. **Validate on the action:** `[ValidateAntiForgeryToken]`
3. Use **SameSite cookies** and header validation.
4. Always **HTTPS** (prevents MITM).

```csharp
// View
@using (Html.BeginForm()) { @Html.AntiForgeryToken() ... }

// Controller
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Transfer(TransferModel m) { ... }
```
> **REST APIs:** use **JWT or API keys** (in headers) instead of cookies → **CSRF isn't a concern**. See [JWT](../DotNet/21-JWT-Authentication.md).
> Related: XSS ([Clean Code → security note](../CleanCode/04-Clean-Code-Rules-and-Code-Review.md)).

---

## 2️⃣ Bundling & Minification (MVC)

> Performance techniques to **reduce HTTP requests** and **improve page-load speed** for CSS/JS.

| Technique | What | Effect |
|-----------|------|--------|
| **Bundling** | **Combine** multiple CSS/JS files into **one** | Fewer HTTP requests |
| **Minification** | **Remove** spaces, comments, unused code | Smaller files, faster download |

```csharp
public static void RegisterBundles(BundleCollection bundles)
{
    bundles.Add(new ScriptBundle("~/bundles/js").Include(
        "~/Scripts/jquery-{version}.js",
        "~/Scripts/bootstrap.js"));

    bundles.Add(new StyleBundle("~/bundles/css").Include(
        "~/Content/bootstrap.css",
        "~/Content/site.css"));

    BundleTable.EnableOptimizations = true;     // force minify+bundle (else only in release/prod)
}
```
```css
/* Before */ body { background-color: white; /* Set background */ font-size: 16px; }
/* After  */ body{background-color:white;font-size:16px;}
```
Instead of loading **3 separate files, MVC loads only one**.

### 🤔 Do REST APIs have bundling & minification?
**No** — REST APIs **don't serve HTML/CSS/JS**, they only return **JSON**. Their performance tuning is **caching, compression (Gzip), response optimization**.

---

## 3️⃣ Optimizing an application for performance & scalability

| 🖥️ MVC (frontend-oriented) | 🔌 REST API (backend-oriented) |
|---------------------------|-------------------------------|
| **Caching** | **Caching** (reduce server load) |
| **Bundling & minification** | **Response compression** (Gzip) |
| **Optimize view rendering** | **Async processing** (`async/await`) |
| Minimize HTTP requests | **Pagination & filtering** |
| | **Rate limiting & throttling** |

### Both
- **Optimize database queries/calls** ([SQL](../SQL/04-Query-Execution-and-Performance.md) · [EF](../EFCore/08-Performance-Optimization.md))
- **Load balancing** & distributed architecture; **API gateways**
- Use **async/await** ([Async](../DotNet/22-Async-Await-in-REST-API.md)) · **Caching** ([Caching](../DotNet/19-Caching.md), [HTTP caching](../RestApi/06-HTTP-Caching.md))

## 🧠 Quick recall
- **CSRF** → AntiForgeryToken + `[ValidateAntiForgeryToken]`; APIs with JWT aren't affected.
- **Bundle = combine, Minify = shrink.** APIs → cache + compress instead.
