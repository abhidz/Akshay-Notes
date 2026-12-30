# 3. XSS (Cross-Site Scripting)

An attacker gets their JavaScript to run in another user's browser, on your site. That script can read tokens and act as the user.

## Story

1. Attacker writes a case comment: `<script>alert('hacked')</script>`
2. App saves it as is.
3. A support agent opens the case. The page puts the comment into the HTML.
4. The browser sees a `<script>` tag and runs it. A real attack would send the agent's token to the attacker.

Root cause: the app treated user text as HTML code.

## Fix 1 (main): encode output

| Typed | Becomes |
| --- | --- |
| `<` | `&lt;` |
| `>` | `&gt;` |

The browser then shows the text instead of running it. You can see `&lt;` in DevTools Inspect.

```csharp
// SAFE: Razor encodes by default
<div>@comment.Text</div>

// DANGEROUS
<div>@Html.Raw(comment.Text)</div>
```

XSS happens when encoding is turned off (`Html.Raw`, `innerHTML`, `dangerouslySetInnerHTML`).

## Fix 2: HttpOnly cookie

JavaScript cannot read an `HttpOnly` cookie, so a running script cannot steal it.

## Fix 3: CSP header

```csharp
ctx.Response.Headers["Content-Security-Policy"] =
    "default-src 'self'; script-src 'self'";
```

The browser blocks scripts that are not from your own domain, including injected inline ones.

## Defence in depth

| Layer | Role |
| --- | --- |
| Encoding | Script is never treated as code |
| CSP | Blocks the script if it gets in |
| HttpOnly | Script cannot steal the cookie |

With bearer tokens in localStorage, XSS can steal the token. This is why XSS protection matters for SPAs.
