# ⚙️ Launch Settings & App Settings

## 🚀 `launchSettings.json` — *how to launch* (dev only)

> Defines how the app starts **during development**: profiles, URLs/ports, env variables. **Not deployed** to production.

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "MyApi": {
      "commandName": "Project",                 // run via Kestrel, entry point of the project
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",                   // open Swagger on start
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",              // run via IIS Express
      "launchBrowser": true,
      "environmentVariables": { "ASPNETCORE_ENVIRONMENT": "Development" }
    }
  },
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true
  }
}
```

| | launchSettings.json | appsettings.json |
|---|---|---|
| Purpose | **How** to launch | **App behaviour** config |
| Contains | profiles, URL/port, env vars | connection strings, logging, API keys, feature toggles |
| Deployed? | ❌ No (dev only) | ✅ Yes |

---

## 🔧 `appsettings.json` — configuration

> A hierarchical, multi-source configuration system.

### Sources & precedence (last wins) 🥇
```
appsettings.json
   ↓ overridden by
appsettings.{Environment}.json   (e.g. appsettings.Development.json)
   ↓ overridden by
Environment variables            (export AppSettings__Title="Dev App")
   ↓ overridden by
Command-line args                (dotnet run --AppSettings:Title="Custom")
```
> **Command-line > Env vars > appsettings.{Env}.json > appsettings.json.** Same key in multiple sources → **last loaded wins**.

### Reading config — 4 ways

```json
{ "AppSettings": { "AppName": "MyApp", "Timeout": 30 } }
```

```csharp
// 1. Indexer — simple reads
var name = builder.Configuration["AppSettings:AppName"];

// 2. GetValue<T> — typed cast
int timeout = builder.Configuration.GetValue<int>("AppSettings:Timeout");

// 3. Bind() — to an object
var s = new AppSettings();
builder.Configuration.GetSection("AppSettings").Bind(s);

// 4. Options pattern — recommended ⭐
builder.Services.Configure<AppSettings>(builder.Configuration.GetSection("AppSettings"));
```

---

## 🎯 Options Pattern

Bind config sections to **strongly typed classes** (POCO) — organized, type-safe.

```csharp
public class AppSettings { public string AppName { get; set; } public int Timeout { get; set; } }

public class MyService
{
    private readonly AppSettings _settings;
    public MyService(IOptions<AppSettings> options) => _settings = options.Value;
}
```

| Interface | Lifetime | Updates when file changes? | Use when |
|-----------|----------|:--------------------------:|----------|
| **`IOptions<T>`** | Singleton | ❌ Read once at startup | Constant settings (best default) |
| **`IOptionsSnapshot<T>`** | **Scoped** | ✅ Per request | Need fresh values each request (scoped services only) |
| **`IOptionsMonitor<T>`** | Singleton | ✅ Real-time + change callbacks | Need live updates anywhere |

### ✅ Validate configuration
- **Data Annotations** (`[Required]`, `[Range]`) + `.ValidateDataAnnotations()`
- **Custom validation logic** for complex rules
- `.ValidateOnStart()` → fail fast at startup

```csharp
builder.Services.AddOptions<AppSettings>()
    .Bind(builder.Configuration.GetSection("AppSettings"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

### `IConfiguration` vs Options
- `IConfiguration` → quick, ad-hoc reads.
- `IOptions<T>` → **strongly typed, clean, safe, maintainable**.

---

## 🧠 Quick recall
- launchSettings = **dev launch**. appsettings = **app config**.
- Precedence: args > env vars > appsettings.{Env} > appsettings.
- `IOptions` static, `IOptionsSnapshot` per-request, `IOptionsMonitor` live.
