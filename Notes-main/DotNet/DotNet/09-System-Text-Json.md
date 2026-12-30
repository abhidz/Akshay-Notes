# 🧾 System.Text.Json

> **One line:** The built-in, **fast and low-memory** JSON serializer — default in ASP.NET Core since **.NET Core 3.0 (2019)**.

It does two jobs:
- **Serialize** C# object → JSON (response to client)
- **Deserialize** JSON → C# object (request from client)

---

## ⚔️ System.Text.Json vs Newtonsoft.Json (Json.NET)

| | System.Text.Json | Newtonsoft.Json |
|---|------------------|-----------------|
| Speed / memory | ✅ Optimized, faster | Slower on large payloads (reflection-heavy) |
| Features | Simpler, fewer out-of-box | ✅ More powerful, flexible (LINQ to JSON, etc.) |
| Config | Explicit | Lenient |
| Null handling | `DefaultIgnoreCondition` | `NullValueHandling` (fine-grained) |
| Default in ASP.NET Core | ✅ Yes | No (add package) |

---

## 1️⃣ Configure in ASP.NET Core

```csharp
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy      = JsonNamingPolicy.CamelCase;                 // camelCase
        options.JsonSerializerOptions.WriteIndented             = true;                                       // pretty print
        options.JsonSerializerOptions.DefaultIgnoreCondition    = JsonIgnoreCondition.WhenWritingNull;       // skip nulls
        options.JsonSerializerOptions.PropertyNameCaseInsensitive = true;                                     // case-insensitive match
        options.JsonSerializerOptions.Converters.Add(new DateTimeConverter());                                // custom converter
    });
```

## 2️⃣ Custom converter

```csharp
public class DateTimeConverter : JsonConverter<DateTime>
{
    public override DateTime Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
        => DateTime.Parse(reader.GetString()!);

    public override void Write(Utf8JsonWriter writer, DateTime value, JsonSerializerOptions options)
        => writer.WriteStringValue(value.ToString("yyyy-MM-dd"));
}
```

## 3️⃣ Direct usage

```csharp
string json = JsonSerializer.Serialize(product);
var obj = JsonSerializer.Deserialize<Product>(json, new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
```

---

## 🧠 Quick recall
- Default serializer ✅, fast ✅, fewer features.
- Need advanced features → Newtonsoft.
- Ignore nulls → `DefaultIgnoreCondition = WhenWritingNull`.
