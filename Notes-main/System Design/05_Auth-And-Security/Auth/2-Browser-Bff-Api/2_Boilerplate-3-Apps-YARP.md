# 2. Browser-Bff-Api: Boilerplate (3 apps + YARP)

Back to [../0_Auth-RoadMap.md](../0_Auth-RoadMap.md). Concept: [1_Concept-And-Flow.md](1_Concept-And-Flow.md).

Code: [AuthPoc/2-Browser-Bff-Api/](../../../../../AuthPoc/2-Browser-Bff-Api/). Three independent projects, each with its own solution / package file, so each can live in its own repo. No auth yet, only the wiring. Keycloak comes next.

---

## 1. The three apps

| App | Tech | Port | Role |
|---|---|---|---|
| `web-app` | Angular 19 | 4200 | UI. Only calls `/bff/*`, never the API |
| `Demo.Bff` | .NET 10 + YARP | 5140 | Single entry point for the browser. Forwards `/bff/api/*` to the API |
| `Demo.Api` | .NET 10 controllers | 5130 | The real API. Only the BFF knows its address |

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Angular dev server (4200)
    participant F as Demo.Bff (5140)
    participant A as Demo.Api (5130)
    B->>N: GET /bff/api/weatherforecast
    N->>F: proxy.conf.json: /bff -> localhost:5140
    F->>A: YARP: strip /bff/api, GET /weatherforecast
    A-->>F: 200 JSON
    F-->>B: 200 JSON
```

---

## 2. Where each hop is configured

| Hop | File | What it says |
|---|---|---|
| UI -> BFF | `web-app/src/app/app.component.ts` | `http.get('/bff/api/weatherforecast')`, relative URL, same origin |
| 4200 -> 5140 | `web-app/proxy.conf.json`, enabled by `proxyConfig` in `angular.json` | Dev only: forward `/bff` to the BFF |
| BFF -> API | `Demo.Bff/Demo.Bff/appsettings.json`, section `ReverseProxy` | YARP route + cluster |

`proxy.conf.json` is a convention, not a required name. It works only because `angular.json` (`serve` > `options` > `proxyConfig`) points at it. Production builds ignore it.

---

## 3. YARP in this project

YARP is Microsoft's reverse proxy library. Routing is configuration, not code.

`Program.cs` (the whole BFF wiring):

```csharp
builder.Services.AddControllers();
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

app.MapControllers();
app.MapReverseProxy();
```

`appsettings.json`:

```json
"ReverseProxy": {
  "Routes": {
    "api": {
      "ClusterId": "api",
      "Match": { "Path": "/bff/api/{**catch-all}" },
      "Transforms": [ { "PathRemovePrefix": "/bff/api" } ]
    }
  },
  "Clusters": {
    "api": { "Destinations": { "demo-api": { "Address": "http://localhost:5130/" } } }
  }
}
```

| Concept | Meaning |
|---|---|
| Route | Which incoming requests to match (`/bff/api/...`) |
| Cluster | Where to send them (the API address) |
| Transform | Rewrite on the way through (`/bff/api/weatherforecast` becomes `/weatherforecast`) |

`HealthController` (`/bff/health`) stays a normal controller. The BFF's own endpoints are controllers, the pass-through is YARP.

---

## 4. Why YARP and not a hand-written proxy

We first wrote the forwarding as a controller (`HttpClient` + copy body). It worked but silently dropped things a real proxy needs.

| Hand-written controller | YARP |
|---|---|
| Forwards only `Content-Type` | Forwards request and response headers correctly |
| No hop-by-hop header handling | Strips `Connection`, `Transfer-Encoding`, etc. |
| Unreachable API = unhandled 500 | Clean 502 / 504 |
| No streaming / WebSocket support | Supported |
| Token attach = more custom code | Transform hook (used in the next step) |

---

## 5. How to run

Three terminals, API first:

```powershell
cd Demo.Api;  dotnet run --project Demo.Api     # http://localhost:5130
cd Demo.Bff;  dotnet run --project Demo.Bff     # http://localhost:5140
cd web-app;   npm install; npm start            # http://localhost:4200
```

Checks, from the inside out:

| URL | Proves |
|---|---|
| `http://localhost:5130/weatherforecast` | API alone |
| `http://localhost:5140/bff/health` | BFF alone |
| `http://localhost:5140/bff/api/weatherforecast` | BFF -> API through YARP |
| Button on `http://localhost:4200` | Full chain: Browser -> Angular proxy -> BFF -> API |

Status: API, BFF health and BFF -> API verified.

---

## 6. Next: Keycloak (done, see [3_Login-Token-Forwarding-Csrf-Refresh.md](3_Login-Token-Forwarding-Csrf-Refresh.md))

| Step | Where it plugs in |
|---|---|
| `bff-client` in Keycloak (confidential, secret) | Keycloak |
| Cookie + OIDC login | `Demo.Bff` `Program.cs` |
| Attach `Bearer <token>` | YARP transform on the `api` route |
| Remove token logic from Angular | `web-app` |
| CSRF + cookie flags | `Demo.Bff` |
| `Demo.Api` | Add JWT validation (same as folder 1) |
