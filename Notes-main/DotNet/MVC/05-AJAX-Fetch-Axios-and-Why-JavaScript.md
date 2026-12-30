# 🌐 Calling APIs from the Front End — AJAX, Fetch, Axios

## 1️⃣ Options

| Option | Era | Verdict |
|--------|-----|---------|
| **`XMLHttpRequest`** | Very old | ❌ Avoid — verbose, outdated; complex |
| **AJAX (jQuery `$.ajax`)** | Old | Only if the **project already uses jQuery** |
| **Fetch API** ⭐ | Modern, **native** | **Best for simple requests**; works in all modern browsers; supports async/await; slightly more verbose than Axios (manual JSON parse) |
| **Axios** ⭐ | Modern library | **Best for large apps/APIs**; **built-in JSON handling & error management**; needs `npm install axios` |

> SPAs (React, Angular, Vue) use **Axios or Fetch** instead of AJAX.

### XMLHttpRequest (don't)
```js
var xhr = new XMLHttpRequest();
xhr.open("GET", "/Home/GetData", true);
xhr.onload = function () { if (xhr.status === 200) console.log(JSON.parse(xhr.responseText)); };
xhr.send();
```
### jQuery AJAX
```js
$.ajax({ url: "/Home/GetData", type: "GET", dataType: "json",
         success: r => console.log(r), error: (x, s, e) => console.error("Error: " + e) });
```
### Fetch ⭐
```js
async function fetchData() {
  try {
    const response = await fetch("/Home/GetData");
    const data = await response.json();          // manual parse
    console.log(data);
  } catch (error) { console.error("Error:", error); }
}
```
### Axios ⭐
```js
async function fetchData() {
  try {
    const response = await axios.get("/Home/GetData");
    console.log(response.data);                  // JSON auto-parsed
  } catch (error) { console.error("Error:", error); }
}
```
(Cancel with `AbortController` → server `CancellationToken` — see [CancellationToken](../DotNet/14-CancellationToken.md).)

---

## 2️⃣ Form submit vs AJAX/API calls

| | **Traditional form submission** | **AJAX / API call** |
|---|--------------------------------|---------------------|
| Page | **Full page reload** (flicker) | **Partial update**, no reload |
| Data sent | **All form data**, even if one field changed | Only the **required** data |
| Server load | Higher | Lower |
| UX | Slower, jarring | **Smooth, faster, responsive** |
| Use when | **Simple apps**, reload is OK; **security is a major concern** (login forms) | Modern interactive apps, external APIs, instant feedback |

**Examples for AJAX:** shopping cart count updates without reload · comment appears instantly · profile page updates **only the email field**.

---

## 3️⃣ ❓ Why does MVC depend on JavaScript for partial updates?

1. **MVC is server-side** — once the response is sent, the server **loses control** of the browser.
2. **HTTP is stateless** — the server **can't push** UI updates dynamically (needs WebSockets/SignalR).
3. **Separation of concerns** — a built-in partial-update mechanism in MVC would **mix backend & frontend logic**.
4. **JavaScript was designed for dynamic UI**; frameworks (jQuery, React, Vue) are optimized for it.
5. **Partial Views exist** (`@Html.Partial`, `RenderPartial`) but still need **JS (AJAX/Fetch) to load them dynamically** — otherwise a full reload.

### 📉 Why MVC is "losing popularity" for UI
- Full page reloads inefficient; SPAs feel like desktop apps.
- JS frameworks handle real-time UI better.
- **MVC still has a place in the backend** — APIs are built with MVC or **Minimal APIs**, while UI is handled by **React/Angular**.
- Use **MVC** for simple server-rendered pages; **React/Angular/Vue** for interactive/large-scale apps.

## 🧠 Quick recall
- **Fetch** (native) / **Axios** (feature-rich) > jQuery AJAX >> XHR.
- MVC needs JS for partial updates because HTTP is stateless and the server can't control the UI after sending HTML.
