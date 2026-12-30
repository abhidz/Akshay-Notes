# CDN (Content Delivery Network)

## 1. Problem

Users far from your servers get slow responses, and every request hits your origin.

- Distance costs time. Light in fibre travels about 200,000 km/s, so Mumbai to US East (about 13,000 km) is 65 ms one way, roughly 150 to 200 ms round trip in practice.
- A fresh HTTPS connection needs 2 to 3 round trips before the first byte (TCP, then TLS). From far away that is 400 to 600 ms of pure waiting.
- Static files (JS, CSS, images, attachments) are the same for everyone, yet each request loads your origin and costs bandwidth.

## 2. What it is

A network of servers spread across the world that keep **cached copies** of your content close to users.

| Term | Meaning |
| --- | --- |
| **Origin** | Your real server (YARP gateway, blob storage) |
| **Edge / PoP** (point of presence) | A CDN data centre near users that serves cached content |
| **Shield** | An extra mid-tier cache between edges and origin, so many edges do not all hit the origin |
| **Hit / miss** | Hit: edge has it, served locally. Miss: edge fetches from origin, stores it, then serves |

Flow: user -> nearest edge -> (hit: return) / (miss: shield -> origin -> cache -> return).

**Cache hit ratio** is the key number. At 95% hit ratio the origin sees only 5% of the traffic.

### CDN vs Redis cache

| | Redis (cache-aside) | CDN |
| --- | --- | --- |
| Where | Inside your data centre, in front of the DB | At the edge, near the user |
| What it caches | Query results and objects | HTTP responses |
| Protects | The database | The origin and the network distance |

## 3. How users reach the nearest edge

- **DNS-based routing:** the CDN's DNS answers with the IP of a nearby PoP. Simple, but depends on the resolver's location.
- **Anycast:** the same IP is announced from many PoPs, and network routing (BGP) sends each user to the closest. Used by Cloudflare. Failover is automatic.

## 4. Pull vs push

- **Pull (default):** the edge fetches from origin on the first miss. Easy, no upload step.
- **Push:** you upload content to the CDN ahead of time. Useful for big, predictable files (video, software releases).

## 5. Dynamic acceleration

Even uncacheable API calls get faster through a CDN:

- TLS terminates at the nearby edge, so the expensive handshake covers a short distance.
- The edge keeps warm, persistent connections to the origin.
- Traffic uses optimised routes instead of the public internet.

## 6. Cache headers (you control the CDN with these)

| Header | Meaning |
| --- | --- |
| `Cache-Control: public, max-age=3600` | Browsers and CDNs may cache for 1 hour |
| `s-maxage=86400` | TTL for shared caches (CDN) only, overrides `max-age` there |
| `private` | Only the user's browser may cache (personalised data), not the CDN |
| `no-store` | Never cache (sensitive data) |
| `immutable` | Content never changes at this URL, do not revalidate |
| `ETag` / `If-None-Match` | Revalidation: client asks "still this version?", server answers `304 Not Modified` with no body |
| `Vary: Accept-Encoding` | Keep separate cached copies per header value. `Vary: Cookie` or `User-Agent` destroys the hit ratio |

```csharp
// static or public GET endpoint
Response.Headers.CacheControl = "public, max-age=60, s-maxage=300";

// personalised response
Response.Headers.CacheControl = "private, no-store";
```

## 7. Cache key

The cache key decides what counts as "the same request": usually host + path + query string (+ chosen headers).

- Normalise: ignore tracking parameters like `utm_source`, sort query parameters, otherwise the same page is cached many times.
- Every input that changes the response must be part of the key, or users get wrong content.

## 8. Cache poisoning

An attacker gets a **bad response cached** and served to everyone.

Example: the app reflects an unkeyed header (`X-Forwarded-Host`) into the page. The attacker sends a request with a malicious value, the CDN caches the poisoned page under the normal URL, and all users get it.

Defences: key all inputs that affect the response, never reflect unkeyed headers, never cache personalised responses on shared caches, strip unknown headers at the edge.

## 9. Invalidation (the hard part)

| Approach | Notes |
| --- | --- |
| **Versioned filenames** (`app.3f2a1c.js`) | Best. New content gets a new URL, so cache the old one forever (`immutable`). No purge needed |
| **Purge** by URL or tag | Works, but takes seconds to minutes to reach all edges, and may cost money |
| **Short TTL** | Simple, but lowers the hit ratio and raises origin load |
| **`stale-while-revalidate`** | Serve the stale copy instantly and refresh in the background. Users never wait |
| **`stale-if-error`** | Serve stale content if the origin is down |

Rule of thumb: versioned filenames for assets, short TTL or stale-while-revalidate for HTML and API data.

## 10. Private content: signed URLs and cookies

For things like case attachments that only certain users may see:

- The origin generates a **signed URL** containing an expiry time and a signature.
- The CDN checks the signature at the edge. Expired or tampered links are rejected.
- Signed cookies do the same for many files at once (for example a video player).
- Lock the origin bucket so only the CDN can read it (CloudFront OAC), otherwise people bypass the CDN.

Link: see [16_Object-Storage.md](../02_Database/16_Object-Storage.md) for pre-signed URLs.

## 11. Edge compute

Small code that runs at the edge: redirects, header rewrites, A/B tests, simple auth checks, geo-based routing. Examples: Cloudflare Workers, CloudFront Functions, Lambda@Edge. Keep it light; heavy logic belongs in the origin.

## 12. Failure modes

| Problem | What happens | Fix |
| --- | --- | --- |
| Stale content | Users see an old version after a deploy | Versioned filenames, purge, short TTL |
| Thundering herd | A popular item expires or is purged, thousands of requests hit the origin at once | Request collapsing at the edge, shield, `stale-while-revalidate` |
| Mass miss | A new deploy or full purge empties the cache, the origin is flooded | Gradual purge, pre-warm, shield |
| Cached errors | A 5xx from origin gets cached | Do not cache 5xx, or cache for a few seconds only |
| Wrong cache key | Personalised data served to others | `private`, correct `Vary`, never cache authenticated JSON on shared caches |
| CDN outage | Site unreachable | Rare; multi-CDN only for very critical systems |

## 13. Real examples

- **Netflix Open Connect:** Netflix's own cache appliances placed inside ISPs. Popular titles are pushed overnight, so streaming traffic never crosses the internet backbone.
- **Cloudflare:** anycast network in 300+ cities, also provides DDoS protection and a WAF.
- **CloudFront:** AWS CDN, usually paired with S3 for static assets and attachments.

## 14. Tradeoffs

- Gains: lower latency, origin offload, bandwidth savings, DDoS absorption, global availability.
- Costs: egress and request fees, staleness risk, harder debugging (is it the edge or the origin?), vendor lock-in.
- Little benefit for fully personalised, uncacheable traffic (use only for acceleration and security).

## 15. For Case Management

- CDN in front of the YARP gateway.
- SPA static assets with versioned filenames, cached for a year (`immutable`).
- Attachments in blob storage, served through the CDN with signed URLs.
- Authenticated API responses: `private, no-store`, so the shared cache never stores them.
- Concept only; not built in the POC.

## Interview answer

> "A CDN caches content at edge locations near users, which cuts latency and offloads the origin. I use versioned filenames for static assets, so they can be cached forever, and short TTLs or stale-while-revalidate for dynamic content. Private files go through signed URLs, and personalised API responses are marked private so shared caches never store them. The main risks are stale content, cache poisoning and a thundering herd after a purge."
