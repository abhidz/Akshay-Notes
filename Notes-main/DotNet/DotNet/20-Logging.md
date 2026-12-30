# 📝 Logging in ASP.NET Core

> ASP.NET Core has **built-in logging**. By default logs go to **console**, **debug output**, and any configured providers.

```csharp
builder.Services.AddLogging(config =>
{
    config.AddConsole();
    config.AddDebug();
});
```

## 1️⃣ Log levels in `appsettings.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",   // all categories
      "Microsoft": "Warning",     // Microsoft.* namespace
      "System": "Error"           // System.* namespace
    }
  }
}
```
Levels (low → high): `Trace < Debug < Information < Warning < Error < Critical`.

## 2️⃣ Third-party: Serilog / NLog / Log4Net

```csharp
builder.Host.UseSerilog();                      // plug in Serilog
```
```
dotnet add package Serilog.Sinks.Kafka          # send logs to Kafka
```
**Serilog** = structured logging + many sinks (file, Seq, Elasticsearch, Kafka…).

## 3️⃣ Use it

```csharp
public class OrderService(ILogger<OrderService> logger)
{
    public void Do() => logger.LogInformation("Order {OrderId} created at {Time}", 42, DateTimeOffset.Now);
}
```
> Use **message templates** (`{OrderId}`), not string interpolation → keeps logs **structured/searchable**.
