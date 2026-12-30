# 4. CSRF and Cookies

## What is a cookie?

A small piece of text the server asks the browser to remember. The browser sends it back **automatically** with every request to that server.

1. Login: `Set-Cookie: session=abc123; HttpOnly; Secure`
2. Browser stores it for your domain.
3. Later requests: `Cookie: session=abc123` (added by the browser).

A cookie is only a container. It may hold a random session id, an encrypted claims blob (ASP.NET Core cookie auth), or occasionally a JWT. In a BFF the cookie holds only a session id and the bearer token stays on the server.

## Cookie vs bearer token

| | Cookie | Bearer token (header) |
| --- | --- | --- |
| Who attaches it | Browser, automatically | Your JavaScript |
| Stored in | Cookie jar | localStorage, sessionStorage, memory |
| JS can read it | No, if HttpOnly | Yes |
| CSRF risk | Yes | No |
| XSS risk | Lower with HttpOnly | Higher |

## Where cookies are used

MVC and Razor Pages, Blazor Server, old WebForms and MVC 5, admin portals, OIDC login for websites, and BFF-style SPAs. Pure API plus SPA or mobile setups usually use bearer tokens, so many .NET API developers rarely see cookies.

## CSRF

An attacker's site makes your logged-in user's browser send a request to your real site, and the browser attaches your cookie.

1. You are logged in to Case Management (cookie stored).
2. In another tab you open `evil.com`.
3. It sends `POST yourapp.com/cases/5/close`.
4. The browser attaches your cookie, the server thinks it is you, and the case is closed.

## Fix

```csharp
options.Cookie.SameSite = SameSiteMode.Lax;   // main setting
options.Cookie.HttpOnly = true;
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
```

Add anti-forgery tokens (`[ValidateAntiForgeryToken]`) for stronger protection.

## Do I need it?

- Bearer token in the `Authorization` header: CSRF is not a concern.
- Cookie login: yes, set `SameSite` and use anti-forgery tokens.

## HttpOnly in OAuth/OIDC setups

| Setup | HttpOnly relevant? |
| --- | --- |
| SPA + JWT bearer | Not on the API; the risk is token storage in the browser |
| MVC or Razor + OIDC | Yes; framework sets it (default true) |
| BFF (Browser -> cookie -> BFF -> bearer -> API) | Yes; token never reaches the browser |

**Interview line:** "APIs use bearer tokens, so CSRF is not a concern. Browser apps with server-side login use HttpOnly, SameSite cookies. SPAs can use a BFF to keep tokens out of the browser."
