# 7. TLS and Security Headers

## TLS (HTTPS)

TLS encrypts data between client and server. HTTPS is HTTP over TLS.

Without it, anyone on the network (café Wi-Fi, office network, router) can read and change the login, bearer token and case data. With it they see only scrambled bytes.

TLS gives:

- Privacy: nobody can read the traffic.
- Integrity: nobody can alter it unnoticed.
- Identity: the certificate proves you are talking to the real `api.mycompany.com`.

```csharp
app.UseHttpsRedirection();   // http:// requests redirect to https://
app.UseHsts();               // browsers always use HTTPS for this site
```

In production the certificate usually sits on the load balancer, Nginx or YARP (TLS termination). Traffic inside the private network may then be plain HTTP. "TLS everywhere" means encrypting inside too.

## Security headers

Response headers that tell the browser to turn on extra protections.

| Header | What it does |
| --- | --- |
| `Strict-Transport-Security` (HSTS) | Browser only uses HTTPS for your site |
| `Content-Security-Policy` | Limits which scripts can run (XSS defence) |
| `X-Content-Type-Options: nosniff` | Browser does not guess file types |
| `X-Frame-Options: DENY` | Page cannot be put in an iframe on another site (clickjacking) |
| `Referrer-Policy` | Controls how much URL info is sent to other sites |

Add them with a few lines of middleware, or a library such as NWebsec. Check any site in DevTools, Network, first request, Response Headers.

**Interview line:** "HTTPS everywhere with HSTS, TLS terminated at the gateway, and security headers like CSP and nosniff set globally in middleware."
