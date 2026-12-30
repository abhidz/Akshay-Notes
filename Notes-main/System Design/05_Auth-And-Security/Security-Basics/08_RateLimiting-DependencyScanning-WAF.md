# 8. Rate Limiting, Dependency Scanning and WAF

## Rate limiting

A cap on how many requests one client can make in a given time. Stops brute-force logins, scrapers and one buggy client flooding the API.

Built in from .NET 7:

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = 429;   // Too Many Requests
    o.AddFixedWindowLimiter("api", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
    });
});

app.UseRateLimiter();

app.MapGet("/cases", ...).RequireRateLimiting("api");
```

- Over the limit the client gets HTTP 429.
- Use stricter limits on login endpoints.
- With several API instances the limit must be shared (for example Redis), or each instance counts alone. Many teams do it at the gateway (YARP, Nginx, Azure API Management).

## Dependency scanning

Check NuGet and npm packages for known vulnerabilities. Most of your code is other people's libraries.

```
dotnet list package --vulnerable --include-transitive
```

Use Dependabot or Snyk to open pull requests when a fix exists. Run the scan in CI so a vulnerable package fails the build.

## WAF (web application firewall)

A filter in front of your app that blocks known attack patterns (SQL injection strings, XSS payloads, bad bots) before they reach your code. Examples: Azure Front Door WAF, AWS WAF, Cloudflare.

A WAF is an extra layer, not a replacement for safe code. You still use parameterised queries and output encoding.
