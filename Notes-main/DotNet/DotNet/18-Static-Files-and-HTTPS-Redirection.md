# 📁 Static Files & HTTPS Redirection

## 1️⃣ Static files

> Files served as-is with **no server-side processing**: images, CSS, JS.

- Put them in the **`wwwroot`** folder (project root — already exists by default).
- Enable the middleware: `app.UseStaticFiles();`
- Accessed via relative path from the root URL:

| File | URL |
|------|-----|
| `wwwroot/css/style.css` | `/css/style.css` |
| `wwwroot/js/script.js` | `/js/script.js` |

- Output of build tools (Webpack, Gulp, npm scripts — bundled/minified) typically goes into `wwwroot`.

### Hosted by app vs CDN

| | Served by app (`wwwroot`) | **CDN** |
|---|---------------------------|---------|
| Needs middleware | ✅ `UseStaticFiles` | ❌ No hosting; use CDN links |
| Servers | Your server | Globally distributed |
| Delivery | Standard | Optimized for global delivery |
| Availability | Depends on you | High availability via redundancy |
| Best for | Small projects, prototypes, microservices, serverless | Production at scale |

---

## 2️⃣ HTTPS Redirection 🔒

> Redirects `http://` → `https://` so data is **encrypted in transit** between client and server.

```csharp
app.UseHttpsRedirection();
```

- Incoming `http://` requests get redirected to `https://`.
- Default status code: **307 Temporary Redirect**.
- Typically added early in the pipeline ([Middleware](02-Middleware.md)).
- In production, also add **HSTS** (`app.UseHsts()`) so browsers always use HTTPS.

---

## 🧠 Quick recall
- Static files → `wwwroot` + `UseStaticFiles()`.
- Big/global → use a **CDN**.
- HTTPS redirect = **307** by default.
