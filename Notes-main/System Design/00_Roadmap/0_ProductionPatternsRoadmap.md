# Production-Grade DDD + MassTransit Roadmap

> **Planning snapshot, not part of the reading order.** This roadmap was written before most of the messaging work was built, so the section 0 audit of the code is outdated. The phases are still a good checklist for hardening. The finished study notes are in `Messaging/`.

Domain: **Financial-crime Case Investigation, KYC/AML onboarding and Entity (Customer/Watchlist) Search.**

Audience: senior engineer implementing each phase one by one. Each phase answers **Why / What / Where / How / Failure modes / Done-when**.

> Assumption: "claruty search" = entity / watchlist / sanctions *screening search* (fuzzy name matching, adverse media). Rename the contexts if you meant something else.

---

## 0. Where you are today (audit of current code)

| Observation (from repo) | Production problem | Fixed in phase |
|---|---|---|
| `CaseCreateCommandHandler`: `AddAsync` -> `Publish` -> `SaveChangesAsync` | **Dual write.** If broker is up and DB commit fails you publish a phantom event; if the process dies after commit, event is lost. | 1 |
| `CorrelationId = Guid.NewGuid()` created in handler | Correlation is not propagated from the HTTP request / trace; cannot trace a case across services. | 0, 13 |
| `CaseCreatedEvent { int CaseId }` public setters, no version, no timestamp, no MessageId | Weak contract: DB identity leaks, mutable, not evolvable, no ordering/time info. | 0 |
| Consumer in `EC.CaseInvestigation.Console` has no idempotency | RabbitMQ is **at-least-once**. Redelivery = duplicate investigation. | 2 |
| `BaseEntity` has no domain events yet | Handler orchestrates publishing; domain should *raise*, infrastructure *dispatches*. | 10 |
| Single `Case` aggregate, no workflow across services | No long-running process (screening -> review -> decision). | 3, 5, 6 |
| No retry/DLQ policy, no observability | Poison messages block queues, no visibility. | 4, 13 |

---

## 1. Target architecture

```text
+-------------------- CoreApplication (Case Management BC) --------------------+
|  EC.Api --> EC.Application (CQRS) --> EC.Domain (Aggregates)                 |
|                      |                                                       |
|                      v                                                       |
|            SQL DB: Cases + Outbox + Inbox                                   |
+----------------------|-------------------------------------------------------+
                       | Outbox delivery
                       v
                  [ RabbitMQ ]
                       |
    +---------+--------+---------+------------------+
    |         |                  |                  |
    v         v                  v                  v
 CaseInvest.  KYC Orchestrator   Screening      Notification
 Worker       (Saga)             Service         Service
                  |                                 
                  v                                 
        External vendors                            
        (ID verification, Sanctions)                

  [ RabbitMQ ] --> Search Projection Worker --> OpenSearch/Elasticsearch
  EC.Api (search queries) ------------------------> OpenSearch/Elasticsearch
```

Bounded contexts (map to your existing folders):

| Context | Project | Owns |
|---|---|---|
| Case Management (core) | `CoreApplication` | Case aggregate, lifecycle, decisions, audit |
| Case Investigation | `CaseInvestigation` | Evidence gathering, analyst tasks |
| KYC / Onboarding | new `EC.Kyc` | Customer verification process (saga lives here) |
| Screening | new `EC.Screening` | Sanctions/PEP/adverse media matching |
| Search | new `EC.Search` | Read models, fuzzy search |
| Notification | `NotificationService` | Email/SMS/Case assignment alerts |

Rule: **contexts share contracts (`EC.Message`) only, never DB or domain classes.**

---

## Phase 0 - Messaging foundations (do first, 1-2 sessions)

**Why:** every later pattern depends on a good message contract and identity.

**What / Where (`EC.Message`):**
- Split **Commands** (one consumer, imperative: `StartScreening`) from **Events** (past tense, many consumers: `CaseOpened`). Never publish commands, never send events.
- Contracts as immutable `record` / interface with get-only props. Add:
  - `Guid CaseId` (business ID, not `int` identity), `DateTimeOffset OccurredAt`, `Guid CorrelationId` (= saga/case/trace correlation, **propagated, not regenerated**), `int SchemaVersion` only if you break compatibility.
- Version rule: **additive changes only**. Breaking change = new type `CaseOpenedV2`, run both for a deprecation window.
- Thin events vs fat events: decide per event. *Notification* event (`CaseOpened` with IDs) vs *event-carried state transfer* (includes needed data so consumers don't call back). For compliance data prefer thin + claim check (Phase 12).
- Naming/topology: `ConfigureEndpoints` with kebab-case formatter; one queue per consumer; **never share a queue between different services**.
- Aggregate identity: use `Guid` (or ULID) generated in domain, not DB identity. Required for outbox (ID known before save) and for idempotency.

**Failure modes:** consumer receives message it can't deserialize -> skipped queue; enum added breaks old consumers; time zones (always UTC).

**Done when:** contracts reviewed, `CaseId` is Guid, correlation flows API -> event -> consumer logs.

---

## Phase 1 - Transactional Outbox

**Why:** atomically "change state + announce it". Fixes the dual-write in `CaseCreateCommandHandler`.
Real case: *Analyst closes a case as "SAR filed"*. Regulatory obligations are triggered by the event; losing it is a compliance breach, emitting it without the state is a false filing.

**What:** events are written to an `OutboxMessage` table in the **same DB transaction** as the aggregate. A background delivery service reads and publishes to the broker, then marks them delivered.

**Where:**
- `EC.Persistance` `EcDbContext`: add MassTransit outbox entities (`modelBuilder.AddInboxStateEntity(); AddOutboxMessageEntity(); AddOutboxStateEntity();`), new migration (you already have `Scripts/ef-migrate.ps1`).
- `EC.Persistance/Registrations`: `AddMassTransit(x => x.AddEntityFrameworkOutbox<EcDbContext>(o => { o.UseSqlServer(); o.UseBusOutbox(); o.QueryDelay = ...; }))`.
- `EC.Application` handler: keep `IPublishEndpoint.Publish` **but** order stays irrelevant now; with bus outbox the publish is buffered and persisted on `SaveChangesAsync`. Your `UnitOfWork` must call the *same* `DbContext` instance (scoped).
- Check MassTransit version/licence: v8 is Apache-2.0, v9+ is commercial. Decide consciously.

**Two approaches to compare (write ADR):**
| | Bus Outbox (MassTransit) | Own outbox + dispatcher |
|---|---|---|
| Effort | Low | High |
| Control | Medium | Full |
| Ordering | Per-delivery batch | You decide |
| Use when | Default | Need non-MassTransit consumers, CDC/Debezium |

**Operational details you must handle:**
- Delivery lag metric (oldest undelivered row age) + alert.
- Cleanup of delivered rows (retention job).
- Multiple instances of delivery service: lock via `OutboxState` (provided) - verify with 2 API instances.
- Ordering: outbox gives at-least-once and *roughly* ordered; **never design consumers that assume strict order** (see Phase 7).
- Publishing from consumers: use `UseInMemoryOutbox` so consumer's own published messages are only sent on success.

**Failure drills (test each):** kill API after commit before delivery; broker down for 10 min; DB commit fails; poison row.

**Done when:** you can `docker stop rabbitmq`, create 100 cases, restart rabbit, and receive exactly 100 `CaseOpened` (duplicates allowed, losses not).

---

## Phase 2 - Inbox / Idempotent consumer

**Why:** broker + outbox are at-least-once. Consumer must tolerate duplicates.
Real case: *Case Investigation worker creates "Evidence collection task" on `CaseOpened`; redelivery creates two tasks and sends two assignment emails.*

**What:** record processed `MessageId` per consumer in the same transaction as the side effect; skip duplicates.

**Where:**
- `EC.CaseInvestigation.Console`: its own DbContext + `AddEntityFrameworkOutbox<CiDbContext>(o => o.UseBusOutbox())` and `AddConsumer<CaseCreateHandler>` with `endpoints.UseEntityFrameworkOutbox<CiDbContext>(context)` (this is MassTransit's **inbox**; table `InboxState`).
- Natural idempotency as a second layer: unique constraint on `(CaseId, TaskType)`; upsert semantics. **Inbox protects the message; unique constraints protect the business invariant.** Know the difference.

**Failure modes:** side effect to external system (email, vendor API) is not covered by DB transaction -> needs idempotency key to vendor or "send via outbox" (command to notification service published through outbox).

**Done when:** replay same message 5 times (RabbitMQ UI re-publish) -> one task, one email.

---

## Phase 3 - Saga (process manager): KYC onboarding

**Why:** a business process spanning services, minutes-to-days long, with timeouts, human steps and compensation. A distributed transaction is impossible; saga coordinates.

**Use case - Customer KYC onboarding (orchestrated saga):**

```text
(start) --KycRequested--> Submitted
Submitted --StartDocVerification--> DocumentVerification

DocumentVerification --DocsVerified--> Screening
DocumentVerification --DocsRejected--> Rejected (final)
DocumentVerification --Timeout 24h--> Failed (final)

Screening --ScreeningClear--> RiskScoring
Screening --ScreeningHit--> ManualReview

ManualReview --AnalystCleared--> RiskScoring
ManualReview --AnalystRejected--> Rejected (final)
ManualReview --SLA breach 72h--> Escalated

RiskScoring --Low/Medium--> Approved (final)
RiskScoring --High--> EnhancedDueDiligence

EnhancedDueDiligence --Cleared--> Approved (final)
EnhancedDueDiligence --Rejected--> Rejected (final)
```

**Where:** new `EC.Kyc` worker. `KycState : SagaStateMachineInstance` (CorrelationId = `CustomerId`/`KycApplicationId`, `CurrentState`, `RowVersion`, timestamps, `ScreeningHits`, `RiskScore`, `TimeoutTokenId`). `KycStateMachine : MassTransitStateMachine<KycState>`. Persist with EF (`AddSagaStateMachine<,>().EntityFrameworkRepository(r => { r.ConcurrencyMode = Optimistic/Pessimistic; r.ExistingDbContext<KycDbContext>(); })`).

**Must-cover design points:**
1. **Correlation**: every event carries `KycApplicationId`; `CorrelateById`.
2. **Event ordering/out-of-order**: handle `ScreeningClear` arriving before state is `Screening` -> `DuringAny(Ignore(...))` or `Defer`. Decide per event.
3. **Concurrency**: two events for same instance simultaneously -> optimistic concurrency + retry (`UseMessageRetry` + `UseInMemoryOutbox`).
4. **Timeouts**: `Schedule<KycState, DocTimeoutExpired>` (needs a scheduler: Quartz or RabbitMQ delayed-message plugin) - see Phase 6.
5. **Compensation**: when `Rejected` after account provisioned -> publish `RevokeProvisionalAccess`. Document which steps are compensatable vs. pivot/irreversible.
6. **Saga outbox**: saga + outbox on same DB, so state transition and sent commands are atomic.
7. **Finalization**: `SetCompletedWhenFinalized()` + archive/audit of final state, don't just delete (regulators ask).
8. **Orchestration vs choreography** - write an ADR. Rule of thumb: >3 participants, timeouts, human steps, need for visibility -> orchestration. Simple fan-out reactions (notify, index) -> choreography.
9. **Versioning running instances**: deploying a new state machine while 10k instances are in-flight. Never rename/remove states; add new ones; migrate data.
10. **Query**: expose saga state via read endpoint (`GET /kyc/{id}/status`) - which store do you read? (the saga table is not your API model).

**Failure drills:** vendor never answers; duplicate `DocsVerified`; deploy mid-flow; analyst decision after timeout fired.

**Done when:** an integration test with `ITestHarness` drives every path including timeout, and state is observable in a status endpoint.

---

## Phase 4 - Reliability policies: retry, redelivery, DLQ, circuit breaker

**Why:** 95% of production incidents are poison messages and flapping dependencies, not happy paths.

**What / Where (consumer definitions / `ConfigureEndpoints`):**
- Classify exceptions: **transient** (timeout, deadlock, 503) -> retry; **permanent** (validation, domain rule violation, deserialization) -> no retry, straight to `_error`.
  `UseMessageRetry(r => { r.Exponential(5, 1s, 30s, 2s); r.Ignore<ValidationException>(); })`
- **Immediate retry** (in-memory, same node) vs **delayed redelivery** (`UseDelayedRedelivery`, minutes-hours, needs scheduler/delayed exchange) for slow-recovering dependencies.
- **Circuit breaker** (`UseCircuitBreaker`) around vendor-dependent consumers, **rate limiter** (`UseRateLimit`) for vendors with quotas (e.g. 50 req/s).
- **Concurrency limits** `ConcurrentMessageLimit`, `PrefetchCount` tuned per consumer.
- `_error` / `_skipped` queue handling: build a **replay tool** (admin endpoint/CLI that moves messages back after fix), runbook, alert on error-queue depth > 0.
- `Fault<T>` consumer: raise a case "ProcessingFailed" for analysts; do not silently lose compliance events.
- Poison detection: message that crashes the process (OOM) -> consider max redeliveries.

**Done when:** vendor stub returning 503 x3 then 200 -> consumer succeeds; stub returning 400 -> goes to `_error` once with no retry storm.

---

## Phase 5 - Routing Slip (Courier): Evidence/Regulatory package generation

**Why:** a linear multi-step process with built-in compensation, no central state table, dynamic itinerary.

**Use case:** *Analyst clicks "Prepare SAR filing package"* -> steps: collect transactions -> collect KYC docs -> redact PII -> generate PDF -> sign -> upload to regulator gateway. Failure at "upload" must delete the staged package.

**Where:** `EC.CaseInvestigation` activities `IExecuteActivity<TArgs>` / `IActivity<TArgs,TLog>` with `Compensate`. Build slip with `RoutingSlipBuilder`, add itinerary based on case type (dynamic).

**Compare with saga (ADR):** Routing slip = *sequence known at start, mostly automated*. Saga = *event-driven, waits for external events, human steps, branching*. Many real systems use saga to **launch** slips.

**Done when:** failing step N compensates steps 1..N-1 and emits `PackageFailed` event.

---

## Phase 6 - Scheduling, timeouts, SLAs

**Why:** compliance is time-bound: "Alert must be dispositioned in 72h", "KYC refresh every 12 months for high-risk".

**What / Where:**
- Scheduler: Quartz.NET persistent store (clustered) **or** RabbitMQ delayed-message plugin. Know trade-offs: Quartz = durable + cancellable; delayed exchange = simple but not durable across broker failure and **not cancellable**.
- Use cases:
  1. SLA breach: `CaseAssigned` -> schedule `CaseSlaBreached` at +72h; **cancel/ignore** if case closed (design: scheduled message carries `CaseVersion`; handler no-ops if stale).
  2. Periodic review: recurring `PerformPeriodicKycReview` by risk tier (high 1y, medium 3y, low 5y).
  3. Saga timeouts (Phase 3).
- Rule: **a scheduled message is a hint, not truth. Handler must re-validate state.**

**Done when:** closing a case before SLA does not escalate; killing the scheduler node doesn't lose timers.

---

## Phase 7 - Ordering, partitioning, concurrency

**Why:** `CaseAssigned`, `CaseReassigned`, `CaseClosed` for the same case processed out of order corrupt projections.

**What:**
- Competing consumers destroy ordering. Options: `PartitionKey` / `UsePartitioner` by `CaseId` in-process; RabbitMQ consistent-hash exchange or single-active-consumer; Kafka rider with key = `CaseId` for high-volume streams (e.g. transaction monitoring feed).
- **Defensive alternative** (preferred): make consumers order-insensitive using **aggregate version** in events: `if (evt.Version <= projection.Version) ignore; if gap -> wait/retry`.
- Optimistic concurrency on aggregates (`RowVersion`, `Case.Version`), return `409` to API; analysts editing same case simultaneously.

**Done when:** shuffle 1000 events of 50 cases in a test, projection still ends up correct.

---

## Phase 8 - CQRS read model + Search (Entity/Watchlist search)

**Why:** write model (normalized aggregates) is wrong shape for "search customers by fuzzy name, DOB, country, risk, open cases". Search is its own bounded context.

**Use cases:**
1. **Case/Customer search** for analysts (filters, facets, fuzzy name).
2. **Sanctions/PEP screening search**: given a customer name -> candidate matches with score (transliteration, aliases, phonetic: Soundex/Metaphone, n-gram, Jaro-Winkler); threshold decides auto-clear vs manual review.

**Where:**
- `EC.Search` worker consumes `CaseOpened/Updated/Closed`, `CustomerVerified` and projects to OpenSearch/Elasticsearch (`cases`, `customers` indices).
- API `GET /cases/search` reads **only** from index (no joins to core DB).
- **Watchlist ingestion pipeline**: scheduled download of OFAC/EU/UN lists -> validate -> diff against previous -> bulk index into **new index version** -> alias swap (zero-downtime) -> publish `WatchlistUpdated` -> triggers **re-screening** of impacted customers (Phase 3 sub-flow, fan-out in batches).

**Key problems:**
- Eventual consistency: UI "I just created case but can't find it" -> return created resource from write side; search refresh handling.
- **Idempotent projections** (Phase 2) + versioned upserts (Phase 7).
- **Rebuild/replay** projection from source (re-publish from DB snapshot or event store) without downtime; this is the test of whether your architecture is real.
- Index mapping evolution: reindex via alias.
- Match explainability for auditors: store *why* a match scored X.

**Done when:** drop and rebuild index from scratch; search results equal; alias-swap watchlist update with zero failed queries.

---

## Phase 9 - Audit trail & (optional) Event Sourcing

**Why:** regulators require "who did what, when, why, with what data" immutably, for 5-7 years.

**What:**
- Minimum (do this): **append-only audit log** table/store written in same transaction (domain event -> audit record): actor, action, before/after, reason, timestamp, correlation id. No updates/deletes, separate DB permissions, hash-chain for tamper evidence (bonus).
- Advanced (learn, decide with ADR): **Event-sourced `CaseAggregate`** (decision history is naturally events; snapshots; projections feed search). Costs: versioning of events (upcasting), GDPR erasure (crypto-shredding), query complexity. Many compliance systems event-source only the Case/Decision aggregate and keep rest CRUD.

**Done when:** you can answer "show every state of Case X on 2026-03-01 and who changed it" from audit alone.

---

## Phase 10 - Domain events -> Integration events (complete your BaseEntity plan)

**Why:** your plan for `BaseDomainEvent : INotification` is right. Separate **domain events** (inside BC, rich, may be sync) from **integration events** (cross-BC, contract, async).

**Design:**
- `BaseEntity` holds `IReadOnlyCollection<BaseDomainEvent> DomainEvents`, `Raise()`, `Clear()`.
- `EcDbContext.SaveChangesAsync` override (or `SaveChanges` interceptor) collects events from tracked aggregates, and dispatches **before commit** (`MediatR.Publish`) to handlers that must be in the same transaction (audit, outbox write) - this is where **domain event handlers map to integration events and publish via outbox**.
- Handlers that must not fail the transaction or call external systems -> go through integration events (async).
- Key decision to document: **dispatch before vs after commit.** Before commit + outbox = consistent. After commit = may lose handlers' work.
- Handler no longer calls `IPublishEndpoint` (removes MassTransit dependency from application use-case code; handler becomes `aggregate.Open(...)`, `Save`).
- Anti-corruption: integration event mapping lives in Application/Infrastructure, never expose domain entity in contract.

**Done when:** `CaseCreateCommandHandler` has no `IPublishEndpoint`, and a test asserts `Case.Open()` raised `CaseOpenedDomainEvent`.

---

## Phase 11 - API-level idempotency & concurrency

**Why:** clients/gateways retry. `POST /cases` twice must not create two cases.

- `Idempotency-Key` header -> store key + request hash + response in table (unique index), return stored response on replay, 409/422 on same key different body.
- ETag/`If-Match` using aggregate `RowVersion` for updates.
- Command deduplication in MediatR pipeline behavior (`IdempotentCommandBehavior`), plus `ValidationBehavior`, `LoggingBehavior`, `TransactionBehavior` (company-style cross-cutting pipeline).

---

## Phase 12 - Claim Check, PII and data governance

**Why:** KYC docs (passport scans) and PII must never travel in message bodies or logs.

- **Claim check:** upload doc to blob storage (encrypted), message carries `DocumentId` + hash only. MassTransit `MessageData` supports this natively.
- Field-level encryption for PII at rest (name, DOB, ID number); separate key per tenant/customer enables **crypto-shredding** for GDPR "right to erasure" while audit remains.
- Log scrubbing/masking (Serilog destructuring policies); never log full message bodies.
- Retention policy jobs; legal hold flag on cases.
- Multi-tenancy (if applicable): tenant id in message headers, filters (`UseSendFilter`/`UseConsumeFilter`) to flow tenant/user context.

---

## Phase 13 - Observability

- **OpenTelemetry**: MassTransit emits `ActivitySource` (`MassTransit`); propagate `traceparent` through API -> outbox -> consumer. Export to Jaeger/Tempo/App Insights.
- Structured logs with `CorrelationId`, `CaseId`, `MessageId` scopes.
- Metrics: outbox lag, queue depth, consume duration p95, retry count, error-queue depth, saga instances by state, projection lag (event time vs indexed time).
- Health checks: DB, broker, scheduler; readiness vs liveness.
- Alerts mapped to runbooks.

---

## Phase 14 - External dependency resilience (vendors)

- **Anti-corruption layer** around ID-verification / sanctions vendors: adapter port in Domain/Application, implementation in `EC.Infrastructure`, vendor DTOs never leave it.
- Polly: timeout, retry with jitter, circuit breaker, bulkhead; per-vendor `HttpClient`.
- **Fallback vendor** strategy (primary/secondary), vendor cost/rate quotas.
- Webhook inbound from vendor (async result) -> verify signature -> dedupe -> publish event (inbox for HTTP!).
- Request-response (`IRequestClient<T>`) only for **fast, query-like** calls; never for long process steps (use saga).

---

## Phase 15 - Testing strategy

| Level | Tooling | What |
|---|---|---|
| Domain unit | xUnit | aggregate invariants, domain events raised |
| Consumer | MassTransit `ITestHarness` | consume asserts, published events |
| Saga | `ITestHarness` + `ISagaStateMachineTestHarness` | every transition incl. timeout via `AdvanceTime` |
| Integration | Testcontainers (SQL + RabbitMQ + OpenSearch) | outbox delivery, inbox dedupe, redelivery |
| Contract | schema snapshot test / Pact | prevent breaking `EC.Message` changes |
| Chaos | kill broker/DB/consumer mid-flow | verify no loss, no duplicates side effects |

---

## Phase 16 - Deployment & evolution

- Deploy order for contract changes: **consumers first, producers later** (tolerant reader). 
- Run multiple instances of every worker; verify outbox delivery, saga concurrency, scheduler clustering.
- DB migrations: expand/contract (no breaking in one release); outbox/saga tables are part of your schema.
- Graceful shutdown (finish in-flight messages), `StopTimeout`.
- Poison/DLQ runbooks, replay tooling, feature flags for new consumers, dark launch via separate queue.

---

## Pattern -> Use case matrix

| Pattern | Use case in this system | Phase |
|---|---|---|
| Transactional Outbox | CaseOpened/Closed/SAR events | 1 |
| Inbox / Idempotent consumer | Task creation, notification, projection | 2 |
| Saga (orchestrated) | KYC onboarding | 3 |
| Choreography | Notify + index + audit reacting to CaseOpened | 3/8 |
| Retry / Redelivery / DLQ / Circuit breaker | Vendor calls, poison messages | 4 |
| Routing Slip | SAR/evidence package | 5 |
| Scheduling / Timeout | SLA, periodic review | 6 |
| Partition / Versioned events | Ordered case projection | 7 |
| CQRS + Read model | Search | 8 |
| Audit log / Event Sourcing | Regulatory trail, decision history | 9 |
| Domain vs Integration events | BaseEntity design | 10 |
| API idempotency / Optimistic concurrency | POST /cases, analyst edits | 11 |
| Claim Check / Crypto-shredding | KYC documents, GDPR | 12 |
| Observability | End-to-end tracing | 13 |
| Anti-corruption layer, Bulkhead | Vendors | 14 |
| Competing consumers / Batch | Watchlist re-screening | 7/8 |
| Strangler / Expand-contract | Evolving contracts and schema | 16 |

---

## Suggested implementation order (each = branch + ADR + tests)

1. **Phase 0 + 10** (contracts, Guid ids, domain events) - cleans the base.
2. **Phase 1** Outbox in Core -> **Phase 2** Inbox in CaseInvestigation.
3. **Phase 4** reliability policies + replay tool.
4. **Phase 13** OpenTelemetry (so you can *see* everything after).
5. **Phase 3** KYC saga (with Phase 6 timeouts).
6. **Phase 8** Search projection + watchlist ingestion (with Phase 7 ordering).
7. **Phase 5** Routing slip.
8. **Phase 9, 11, 12, 14** governance/hardening.
9. **Phase 15, 16** continuous; build test harness from phase 1 onward, not at the end.

## Cross-cutting checklist before calling any phase "done"

- [ ] What happens if the process dies at *each line* of the flow?
- [ ] What happens if the message is delivered twice? Out of order? Late (days)?
- [ ] What if the broker/DB/vendor is down for 1 hour?
- [ ] Is it observable (trace, metric, alert, runbook)?
- [ ] Is PII safe in message, log, DLQ?
- [ ] Is the contract change backward compatible?
- [ ] Is there an ADR with rejected alternatives?
- [ ] Is there a test that reproduces the failure drill?

## ADRs to write (forces trade-off thinking)

1. Bus outbox vs custom outbox/CDC (Debezium).
2. Orchestration vs choreography per flow.
3. Saga vs routing slip for SAR package.
4. Quartz vs RabbitMQ delayed exchange.
5. Event sourcing for Case or not.
6. Thin vs fat events.
7. MassTransit version/licence strategy.
8. Search engine choice and matching algorithm approach.

## Discussion questions (senior-level self check)

- Why is exactly-once delivery a myth, and what do outbox + inbox actually give you ("effectively once")?
- Where can the outbox *not* help (side effects outside the DB)?
- How do you migrate a live saga with in-flight instances?
- How do you replay 6 months of events into a new projection without notifying customers again?
- How do you prove to an auditor a screening decision was made with watchlist version N?
