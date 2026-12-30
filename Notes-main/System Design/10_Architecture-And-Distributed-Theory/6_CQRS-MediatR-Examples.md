# CQRS + MediatR: Request / Handler Shapes

Skeletons only. No business logic. Each shape shows the request, the handler and the call site.

---

## 1. How Request and Handler Are Bound

The binding is by generic type. There is no name or attribute convention.

```
IRequest<TResponse>                          <- the message (what you want)
IRequestHandler<TRequest, TResponse>         <- the one handler that serves it
```

- `AddMediatR(cfg => cfg.RegisterServicesFromAssembly(...))` scans the assembly and registers every `IRequestHandler<,>` in DI.
- `mediator.Send(request)` looks up `IRequestHandler<ThatRequestType, ThatResponseType>` in DI and calls `Handle`.
- One request type maps to exactly one handler. Two handlers for the same request is a startup error or ambiguous.

```mermaid
flowchart LR
    C[Controller] -->|Send CreateCustomerCommand| M[IMediator]
    M -->|resolve IRequestHandler of CreateCustomerCommand| DI[(DI container)]
    DI --> H[CreateCustomerHandler.Handle]
    H -->|response| C
```

---

## 2. The Four Shapes

| # | Side | Returns | Request interface | Handler interface | `Handle` returns |
|---|------|---------|-------------------|-------------------|------------------|
| 1 | Command (write) | nothing | `IRequest` | `IRequestHandler<TRequest>` | `Task` |
| 2 | Command (write) | an object / id | `IRequest<TResponse>` | `IRequestHandler<TRequest, TResponse>` | `Task<TResponse>` |
| 3 | Query (read) | one object | `IRequest<TResponse>` | `IRequestHandler<TRequest, TResponse>` | `Task<TResponse>` |
| 4 | Query (read) | list | `IRequest<List<TResponse>>` | `IRequestHandler<TRequest, List<TResponse>>` | `Task<List<TResponse>>` |

`IRequest` (no generic) is the same as `IRequest<Unit>`. `Unit` is MediatR's `void`.

---

## 3. Shape 1: Command, Returns Nothing

```csharp
// Request
public record CreateCustomerCommand(string Name, string Email) : IRequest;

// Handler
internal class CreateCustomerHandler : IRequestHandler<CreateCustomerCommand>
{
    public Task Handle(CreateCustomerCommand request, CancellationToken cancellationToken)
    {
        // write logic here
        return Task.CompletedTask;
    }
}

// Call site
await _mediator.Send(new CreateCustomerCommand("Akshay", "a@b.com"));
```

Binding: `CreateCustomerCommand : IRequest` is matched to `IRequestHandler<CreateCustomerCommand>`.

---

## 4. Shape 2: Command, Returns an Object or Id

```csharp
// Request: the type inside IRequest<> is what Send returns
public record CreateCaseCommand(string Title, Guid CustomerId) : IRequest<CreateCaseResponse>;

public record CreateCaseResponse(Guid Id);

// Handler
internal class CreateCaseHandler : IRequestHandler<CreateCaseCommand, CreateCaseResponse>
{
    public Task<CreateCaseResponse> Handle(CreateCaseCommand request, CancellationToken cancellationToken)
    {
        // write logic here
        return Task.FromResult(new CreateCaseResponse(Guid.NewGuid()));
    }
}

// Call site
CreateCaseResponse result = await _mediator.Send(new CreateCaseCommand("Fraud", customerId));
```

A command may return only an id or a small result. It should not return the full read model; that is the query side's job.

---

## 5. Shape 3: Query, Single Object

```csharp
// Request
public record GetCaseByIdQuery(Guid Id) : IRequest<GetCaseQueryResponse>;

// Handler
internal class GetCaseByIdHandler : IRequestHandler<GetCaseByIdQuery, GetCaseQueryResponse>
{
    public Task<GetCaseQueryResponse> Handle(GetCaseByIdQuery request, CancellationToken cancellationToken)
    {
        // read logic here
        throw new NotImplementedException();
    }
}

// Call site
GetCaseQueryResponse dto = await _mediator.Send(new GetCaseByIdQuery(id));
```

---

## 6. Shape 4: Query, List

```csharp
// Request
public record GetCasesQuery() : IRequest<List<GetCaseQueryResponse>>;

// Handler
internal class GetCasesHandler : IRequestHandler<GetCasesQuery, List<GetCaseQueryResponse>>
{
    public Task<List<GetCaseQueryResponse>> Handle(GetCasesQuery request, CancellationToken cancellationToken)
    {
        // read logic here
        throw new NotImplementedException();
    }
}

// Call site
List<GetCaseQueryResponse> list = await _mediator.Send(new GetCasesQuery());
```

For a list with filters or paging, put them on the request: `GetCasesQuery(int Page, int PageSize, string? Status)`.

---

## 7. Command vs Query Rules

| | Command | Query |
|---|---------|-------|
| Changes state | Yes | Never |
| Name | Verb: `Create`, `Update`, `Cancel` | `Get...` |
| Goes through | Domain model, `IRepository`, `IUnitOfWork` | `ICaseReadService`, `AsNoTracking`, DTO projection |
| Returns | Nothing or an id | The data requested |
| Cacheable | No | Yes (`ICachedQuery` in this repo) |

---

## 8. Mapping to This Repo

| Shape | File |
|-------|------|
| Command, returns object | `EC.Application/Case/Create/CaseCreateCommandHandler.cs` |
| Query, single object | `EC.Application/Case/Get/GetCaseByIdQueryHandler.cs` |
| Query, list | `EC.Application/Case/Get/GetCustomerHandler.cs` |

---

## 9. Summary

- `IRequest<T>` declares what comes back. `IRequestHandler<TRequest, T>` is the single place that serves it.
- Binding is by generic type through DI. `Send` finds the handler for you.
- Four shapes cover almost everything: command with no result, command with result, query for one, query for a list.
