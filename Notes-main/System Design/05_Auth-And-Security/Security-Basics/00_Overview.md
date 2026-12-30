# Security Basics Beyond Auth: Overview

Auth answers: who are you (authentication) and what may you do (authorization).
Security beyond auth is everything else that stops an attacker, even a logged-in one, from breaking in.

The map is the **OWASP Top 10**, a public list of the most common web vulnerabilities. Interviewers use it as a checklist.

| Item | One-line answer | Note |
| --- | --- | --- |
| Broken access control | Check ownership in the query, return 404 | [01](01_Broken-Access-Control.md) |
| SQL injection | Parameterised queries | [02](02_SQL-Injection.md) |
| XSS | Encode output, CSP, HttpOnly | [03](03_XSS.md) |
| CSRF and cookies | `SameSite` and anti-forgery tokens (cookies only) | [04](04_CSRF-And-Cookies.md) |
| CORS | Allow-list origins; browser rule, not API security | [05](05_CORS.md) |
| Secrets | User Secrets, env vars, Key Vault; never in Git | [06](06_Secrets.md) |
| TLS and headers | HTTPS everywhere, HSTS, CSP, nosniff | [07](07_TLS-And-Security-Headers.md) |
| Rate limiting, scanning, WAF | 429 limits, vulnerable-package scan, WAF as extra layer | [08](08_RateLimiting-DependencyScanning-WAF.md) |

**Interview phrase:** defence in depth means several layers, so one failure is not fatal.

## To do: review EC.Api against this list

- Any endpoint that returns data by id without an ownership check?
- Any raw SQL built with string concatenation?
- Where do the SQL password and JWT key live (appsettings, docker-compose)?
- Is CORS limited to specific origins?
- Are rate limiting and a package vulnerability scan in place?
