# 🌐 REST / Web API Notes — Index

> Cleaned-up version of my OneNote `REST API.one` ("Web API Deep Dive"). One topic per file, each ends with **🧠 Quick recall**.

| # | Topic | In one line |
|---|-------|-------------|
| 01 | [REST Fundamentals](01-REST-Fundamentals.md) | Fielding, 6 constraints, HATEOAS, Richardson levels |
| 02 | [Naming, Verbs & Status Codes](02-Resource-Naming-HTTP-Verbs-and-Status-Codes.md) | URI rules, safe/idempotent table, 2xx–5xx |
| 03 | [Model Binding & Content Negotiation](03-Model-Binding-and-Content-Negotiation.md) | `[FromX]` attributes, Accept/Content-Type, XML/JSON |
| 04 | [PATCH & JsonPatch](04-PATCH-and-JsonPatch.md) | Partial updates, operations, validation |
| 05 | [Validation](05-Validation.md) | `[ApiController]`, annotations, `IValidatableObject`, FluentValidation |
| 06 | [HTTP Caching](06-HTTP-Caching.md) | Expiration vs validation, `[ResponseCache]`, memory vs distributed |
| 07 | [Response Types & Errors](07-Response-Types-and-Error-Handling.md) | `ActionResult<T>`, error handling |
| 08 | [Best Practices](08-API-Best-Practices-DTOs-and-Thin-Controllers.md) | DTOs, Postel's law, thin controllers, MediatR |

Related: [.NET notes](../DotNet/README.md) (CORS, Versioning, Filters, Middleware, Return Types) · [MassTransit notes](../MassTransit/README.md)
