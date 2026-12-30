# Event Sourcing

Concept only. **Rarely used in practice.** For CRUD systems like Case Management, a normal table plus an audit log is the right choice.

## One-line mental model

- **Normal CRUD:** save the state, optionally save history.
- **Event sourcing:** save the history, derive the state.

## Normal system (99% of systems)

```sql
UPDATE Cases SET Owner = 'Hariom' WHERE Id = 100;                 -- the master data
INSERT INTO AuditLog (CaseId, Text) VALUES (100, 'Assigned Hariom'); -- side car
```

- Case table = master. Audit log = extra information.
- To show the case, read the table. No replay.

## Event sourcing

No update. Closing or assigning means saving one event; the event is a fact that already happened, not a request waiting to be performed.

```
CaseCreated
CaseAssigned(Akshay)
CaseAssigned(Hariom)
CaseClosed
```

Current state is rebuilt by **replaying** (reading) the events from first to last on an empty object:

| After event | Owner | Status |
| --- | --- | --- |
| (start) | null | none |
| CaseCreated | null | Open |
| CaseAssigned(Akshay) | Akshay | Open |
| CaseAssigned(Hariom) | Hariom | Open |
| CaseClosed | Hariom | Closed |

- Replay does not perform anything. It only reads, to answer "what is the case like now?".
- Stopping the replay early gives the state at any past moment (time travel).

```csharp
public record CaseCreated(Guid CaseId);
public record CaseAssigned(Guid CaseId, string To);
public record CaseClosed(Guid CaseId, string Reason);

public class CaseAggregate
{
    public string Status { get; private set; }
    public string Owner { get; private set; }

    public void Apply(object e)
    {
        switch (e)
        {
            case CaseCreated:     Status = "Open"; break;
            case CaseAssigned a:  Owner = a.To; break;
            case CaseClosed:      Status = "Closed"; break;
        }
    }
}
```

## Comparison

| | Audit log | Event sourcing |
| --- | --- | --- |
| Master data | Case table | Events |
| Current state | Stored | Derived |
| Writes per action | 2 (update + log) | 1 (event) |
| Replay | No | Yes |
| Can table and log disagree? | Yes, on a bug | No, one truth |

## Real systems often do both

Replaying millions of events per query is too slow. So:

- **Write:** save the event.
- **Read:** read a current-state table, built from the events. This table is a **projection** (a derived copy, like a cache). Link to CQRS: events on the write side, projection on the read side.
- **Snapshots:** save the state every N events so replay starts from the snapshot.

## Not the same as other patterns

| Pattern | What it stores |
| --- | --- |
| Approval workflow / pending actions | Requests to do something later (future) |
| Append-only ledger table (bank) | Money movements; balance is a SUM. Not event sourcing |
| Outbox | Messages to publish reliably between services |
| Audit log | Side record of changes |
| Event sourcing | Every domain change as the only write model |

A bank does not need event sourcing to compute a balance: an append-only transactions table plus a SUM or a balance column is enough.

## When it is worth it

- Regulated domains where you must prove exactly what happened (for example a case investigation an auditor reviews six months later).
- You need the state at any past moment, or to fix a bug by fixing the code and replaying.
- You need many different views (search, reports, analytics) rebuilt from the same history.

## Costs

Snapshots, projections, event versioning (old events must stay readable after the model changes), harder ad-hoc queries, eventual consistency between events and projections, and a steeper learning curve.

## Flow in .NET with a projection

```csharp
// 1. Command: close a case
public async Task Handle(CloseCase cmd)
{
    var events = await _store.Load(cmd.CaseId);        // this one case's events (few)
    var c = new CaseAggregate();
    foreach (var e in events) c.Apply(e);              // replay, only to check the rule
    if (c.Status == "Closed") throw new InvalidOperationException("Already closed");

    var evt = new CaseClosed(cmd.CaseId, cmd.UserId);
    await _store.Append(evt);                          // THE CLOSE HAPPENS HERE
    await _projection.Handle(evt);                     // or publish and let a consumer do it
}

// 2. Projection: keeps an ordinary table up to date from events
public Task Handle(CaseClosed e) =>
    _db.CaseView.Where(x => x.Id == e.CaseId)
        .ExecuteUpdateAsync(s => s.SetProperty(x => x.Status, "Closed"));

// 3. Read: a normal query, same as today
var c = await _db.CaseView.FindAsync(id);
```

- Screens read `CaseView`, an ordinary table, exactly like a CRUD app.
- The only difference: `CaseView` is derived and can be dropped and rebuilt by replaying all events.
- Replay of one case's few events is cheap and is used to check business rules, not to render screens.
- Event sourcing is not required for event-driven integrations (email, dashboard). The outbox gives that without it.

## Interview answer

> "Event sourcing stores state changes as an immutable sequence of events and derives current state by replaying them, usually with a projection for reads. It gives a perfect audit trail and time travel, but costs snapshots, projections, event versioning and harder queries. For CRUD systems like Case Management I would use a normal table with an audit log, and use event sourcing only where history and replay are the core of the domain."
