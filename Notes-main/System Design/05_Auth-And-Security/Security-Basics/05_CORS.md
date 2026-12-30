# 5. CORS

A **browser rule** that decides whether a page from one origin may read responses from another origin. It is not an attack and not API security.

## Story

Frontend `https://cases.mycompany.com`, API `https://api.mycompany.com` (different origin). The browser asks the API whether the frontend may read its responses. If the API says yes, JavaScript sees the response. If not, the browser blocks it and you see the red CORS error.

## Config

```csharp
builder.Services.AddCors(o => o.AddPolicy("web", p => p
    .WithOrigins("https://cases.mycompany.com")
    .AllowAnyHeader()
    .AllowAnyMethod()));

app.UseCors("web");
```

Do not use `AllowAnyOrigin()` in production.

## Who does what

| Step | Who |
| --- | --- |
| Adds `Access-Control-Allow-Origin` | Your API (middleware) |
| Blocks the response | The browser |

Your API never blocks because of CORS. Postman and `curl` do not send `Origin` by default and ignore CORS, so CORS does not protect your API. Auth does.

## Preflight (OPTIONS)

Before a "non-simple" cross-origin request, the browser sends an `OPTIONS` request asking if it is allowed. Only if the API says yes does it send the real call.

Non-simple means any of: method PUT, DELETE or PATCH; a custom header such as `Authorization`; `Content-Type: application/json`. Almost every SPA call with a bearer token and JSON is preceded by a preflight.

```
1. Browser -> OPTIONS /cases          (can this origin send PUT with Authorization?)
2. API     -> 200 + Access-Control-Allow-Origin
3. Browser -> PUT /cases/5            (real request)
```

If step 2 says no, step 3 is never sent. `Access-Control-Max-Age` lets the browser cache the answer.

See it yourself: DevTools, Network, Fetch/XHR. Same-origin calls have no preflight.

## Simple requests

A plain GET, or a form-style POST (`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`, no custom headers), skips the preflight. This is historical: HTML forms could already do this before CORS existed. The request reaches your API and runs; the browser only hides the response.

So a simple cross-origin POST can change data. That is CSRF. Bearer token plus JSON forces a preflight, which is why bearer-token APIs are not exposed to it. A `[FromBody]` JSON endpoint will usually return 415 for a simple POST.

## One-line use of CORS

It stops a malicious site from reading your logged-in user's data from your API. It does not stop requests being sent.
