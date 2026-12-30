# 06. CDN: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 6)
Notes: [28_CDN](../../03_Caching-And-CDN/28_CDN.md), related: [16_Object-Storage](../../02_Database/16_Object-Storage.md), [13_ApiGateway](../../04_APIs-And-Realtime/13_ApiGateway.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.

Honest note: the CDN is concept only in my POC (the notes say so). I have not built one in the repo, so the answers below are the technically correct production answers, not "in my demo" claims.

---

## 1. You deployed a new JS bundle and half the users still see the old one. Why, and how do you stop it?

**Say it:**
"Two caches are involved, the CDN edge and the browser, and either can hold the old file. Usually the cause is that the bundle has the same URL every deploy, like `app.js`, with a long TTL. Edges and browsers keep serving the old copy until it expires. It is 'half the users' because each edge and each browser expires at a different moment. A second cause is index.html itself being cached: it points to the old bundle name, so even a correct new bundle is never requested. The fix is versioned filenames. The build puts a content hash in the name, like `app.3f2a1c.js`, so a new build means a new URL and there is nothing to invalidate. I cache the hashed files for a year with `immutable`, and I cache `index.html` for a very short time or revalidate it every time, because it is the only file whose URL does not change."

**Why it's true:**
- Hashed assets: `Cache-Control: public, max-age=31536000, immutable`. HTML entry: `no-cache` (means revalidate, not "do not store") or `max-age=60`.
- Deploy order matters. Upload the new hashed files first, then switch index.html. Keep the old hashed files for a while, or users with the old HTML open get 404s for lazy-loaded chunks.
- Purge is the fallback, not the plan. It reaches all edges in seconds to minutes, and it does nothing for copies already in browsers.
- Angular and most bundlers produce hashed filenames by default in production builds.

```csharp
// Serving the SPA from ASP.NET Core: long cache for hashed files, short for index.html
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = ctx =>
    {
        var isHashed = Regex.IsMatch(ctx.File.Name, @"\.[0-9a-f]{8,}\.(js|css)$");
        ctx.Context.Response.Headers.CacheControl = isHashed
            ? "public, max-age=31536000, immutable"
            : "no-cache";   // revalidate with ETag every time
    }
});
```

**More:** [28_CDN.md, sections 6, 9 and 15](../../03_Caching-And-CDN/28_CDN.md)

**Trap:** *"Why not just purge the CDN on every deploy?"* → "Purge is slow, can cost money, causes a mass-miss on the origin, and does not clear browser caches. Versioned URLs avoid all four."

---

## 2. What do you put on a CDN and what must never go on one?

**Say it:**
"I put anything that is the same for many users: hashed JS and CSS, images, fonts, public downloads, video, and public API responses that can be a few seconds stale, like a product catalogue. What must never be cached on a shared CDN is anything personalised or sensitive: authenticated API responses, anything with a session cookie or token, PII, and one-time URLs. Those go out with `Cache-Control: private, no-store`. Private files such as case attachments can still use the CDN, but only through signed URLs with an expiry. The test I use is simple: if two different users sending the same URL could legitimately get different bytes, the shared cache must not store it."

**Why it's true:**
- The risk is a wrong cache key. If user A's `/me` response is cached under the URL `/me`, user B receives it. That is a data leak, not a performance bug.
- `Vary: Cookie` or `Vary: Authorization` technically separates copies, but it destroys the hit ratio and is easy to get wrong. Prefer `private`.
- 5xx responses should not be cached, or only for a few seconds.
- In my case-management design (per the notes): SPA assets cached a year, attachments via signed URLs, authenticated API JSON `private, no-store`.

```csharp
// Authenticated API: never let a shared cache store it
[HttpGet("me")]
[ResponseCache(NoStore = true, Location = ResponseCacheLocation.None)]
public IActionResult Me() => Ok(User.Identity!.Name);
```

**More:** [28_CDN.md, sections 6, 8, 12 and 15](../../03_Caching-And-CDN/28_CDN.md)

**Trap:** *"The response has Set-Cookie. Is it cached?"* → "Many CDNs refuse to cache responses with Set-Cookie by default, but I do not rely on that. I set explicit headers on every endpoint."

---

## 3. How do cache headers (`Cache-Control`, `ETag`, `s-maxage`) decide what the CDN does?

**Say it:**
"`Cache-Control` is the main control. `public` or `private` says who may store it: `private` means only the browser, not the CDN. `max-age` is the lifetime for every cache. `s-maxage` is the lifetime for shared caches only, so the CDN can keep it for five minutes while browsers keep it for one. `no-store` means never store. `no-cache` means store but revalidate before each use. `ETag` makes revalidation cheap: the cache sends `If-None-Match`, and if nothing changed the origin answers `304 Not Modified` with no body. `Vary` tells the CDN which request headers are part of the cache key. `Vary: Accept-Encoding` is fine. `Vary: Cookie` or `User-Agent` kills the hit ratio."

**Why it's true:**
- After TTL expiry the CDN does not always refetch the whole body. If it has an ETag it revalidates, and a 304 saves bandwidth.
- `stale-while-revalidate` serves the stale copy instantly while refreshing in the background. `stale-if-error` serves stale when the origin is down. Both support availability.
- The CDN's own config can override origin headers. I check the CDN's behaviour settings, because a rule like "ignore origin cache headers" surprises people.
- Cache key is normally host + path + query string. Strip tracking params like `utm_source`, otherwise one page is cached many times.

```csharp
// Public catalogue endpoint: browser 1 min, CDN 5 min, serve stale for 30 s while refreshing
Response.Headers.CacheControl = "public, max-age=60, s-maxage=300, stale-while-revalidate=30";
Response.Headers.ETag = $"\"{product.RowVersionBase64}\"";   // EF Core rowversion as ETag
```

**More:** [28_CDN.md, sections 6 and 7](../../03_Caching-And-CDN/28_CDN.md)

**Trap:** *"Browser max-age is 60 and CDN s-maxage is 300. Which wins at the CDN?"* → "`s-maxage` wins for shared caches. The browser still uses `max-age`."

---

## 4. Purge vs versioned URLs: which and why?

**Say it:**
"Versioned URLs for anything I control at build time, which is all static assets. A new content gets a new URL, the old URL can be cached forever, and nothing needs invalidating. Purge is for content whose URL cannot change, like an HTML page, a product page or a public API response that was wrong. For those I use purge by tag or key, plus a short TTL and `stale-while-revalidate` so I am never depending on purge alone. Purge has costs: it takes seconds to minutes to reach all edges, some vendors rate-limit or charge, and a big purge empties the cache so the origin gets a flood of misses."

**Why it's true:**
- Purging everything is a self-inflicted outage. Purge by tag or path, and gradually if the origin is small.
- A shield tier and request collapsing (one origin fetch for many concurrent misses) protect the origin after a purge.
- Purge cannot reach copies in users' browsers. Only versioned URLs or short TTLs handle that.
- Legal takedown or a leaked file is the case where fast purge is mandatory, so I know the vendor's purge SLA.

**More:** [28_CDN.md, sections 9 and 12](../../03_Caching-And-CDN/28_CDN.md), stampede on a cold cache is the same idea as [9_Redis-Cache-Stampede.md](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md)

**Trap:** *"Versioned URLs need index.html to change. How do you invalidate that?"* → "I do not purge it. It has a very short TTL or `no-cache` with an ETag, so it revalidates and picks up the new hashed names."

---

## 5. How do you serve private, user-specific files through a CDN safely?

**Say it:**
"Signed URLs. The API first checks that this user is allowed to see the file. Then it generates a URL that contains an expiry time and a signature, and returns it to the client. The CDN checks the signature and expiry at the edge, so expired or tampered links are rejected without touching my origin. For many files at once, like a video, I use signed cookies. I also lock the origin bucket so only the CDN can read it, for example CloudFront origin access control, otherwise someone finds the raw bucket URL and bypasses the signature. Expiry is short, minutes not days, because a signed URL is a bearer credential: anyone who has it can use it until it expires."

**Why it's true:**
- Authorization happens in the API at link-creation time. The CDN only proves the link is valid, it does not know who the user is.
- Keep the cache key free of the signature and expiry query params if you want shared caching of the same file, otherwise every signed URL is a separate cache entry.
- Add `Content-Disposition` and correct content type to avoid the browser rendering an uploaded HTML file inline (stored XSS).
- Log the user, file and expiry at issuance, so access is auditable.
- Azure equivalent: Blob SAS token with Azure Front Door or CDN. AWS: CloudFront signed URLs.

```csharp
// Azure Blob SAS as the "signed URL" (read-only, 5 minutes)
var sas = new BlobSasBuilder(BlobSasPermissions.Read, DateTimeOffset.UtcNow.AddMinutes(5))
{
    BlobContainerName = "case-attachments",
    BlobName = blobName,
    Resource = "b"
};
var url = blobClient.GenerateSasUri(sas);   // return this only after the authorization check passes
```

**More:** [28_CDN.md, section 10](../../03_Caching-And-CDN/28_CDN.md), [16_Object-Storage.md (pre-signed URLs)](../../02_Database/16_Object-Storage.md), ownership check pattern: [6_Case-Write-And-Ownership.md](../../05_Auth-And-Security/Auth/1-Browser-To-Api/6_Case-Write-And-Ownership.md)

**Trap:** *"A user forwards the signed URL to a friend."* → "It works until expiry. That is why expiry is short. If I must bind it to a user, I put the identity in a signed token checked at the edge or use a proxy download through the API."

---

## 6. 🧠 Can a CDN help with a dynamic API? How?

**Say it:**
"Yes, in two ways. First, caching: many API responses are not truly per-user. A public catalogue or a rates list can be cached for 5 to 60 seconds with `s-maxage`, and with `stale-while-revalidate` users never wait. Even a 1 second TTL on a hot endpoint collapses thousands of requests into one origin hit. Second, acceleration for uncacheable calls. The user does the TCP and TLS handshake with a nearby edge, which is a few milliseconds instead of several round trips to a far origin. The edge keeps warm, persistent connections to my origin and uses better routes than the public internet. Beyond that the CDN gives DDoS absorption and WAF in front. What I never do is cache authenticated, per-user JSON on a shared cache."

**Why it's true:**
- Handshake cost: a fresh HTTPS connection is 2 to 3 round trips. From far away that is 400 to 600 ms before the first byte (numbers from my notes: Mumbai to US East is about 150 to 200 ms round trip).
- Request collapsing: when 1000 clients miss at the same moment, the edge or shield sends one request to origin and shares the answer.
- Edge compute (Workers, CloudFront Functions) can do redirects, header rewrites and simple token checks without the origin.
- Cost and trade-off: debugging gets harder (edge or origin?). Add a response header like `X-Cache: HIT/MISS` and log the request id.

```csharp
// Public, slightly stale-tolerant API
[HttpGet("rates")]
public IActionResult Rates()
{
    Response.Headers.CacheControl = "public, s-maxage=10, stale-while-revalidate=30, stale-if-error=300";
    return Ok(_rates.Current());
}
```

**More:** [28_CDN.md, sections 5, 11 and 14](../../03_Caching-And-CDN/28_CDN.md), the gateway the CDN would sit in front of: [13_ApiGateway.md](../../04_APIs-And-Realtime/13_ApiGateway.md) and [Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs)

**Trap:** *"How do you make sure user data is never served to the wrong user?"* → "Authenticated endpoints send `private, no-store`, and I test it: call twice with two tokens through the CDN and assert different bodies and no `HIT`."

---

### Quick recall
Same URL plus long TTL equals stale bundle: use hashed filenames, `immutable` for assets, `no-cache` for index.html. Cache what is the same for everyone, never personalised JSON. `s-maxage` is CDN-only, ETag gives cheap 304, `Vary` shapes the key. Versioned URLs beat purge. Private files: authorise in API, short-lived signed URL, lock the origin. Dynamic API: short TTL plus stale-while-revalidate for public data, edge TLS and warm connections for the rest.

Next: Topic 7, Logging, Metrics, Tracing.
