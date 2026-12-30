# 27. Cross-Cutting Experience Questions: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 27)
Notes and evidence used below: [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md), [Roadmap](../../00_Roadmap/0_RoadMapLearning.md), [Back-of-envelope estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md), [Observability](../../09_Observability/11_Observability.md), [SLO, SLI and alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md), [HTTP resilience: testing](../../08_HTTP-Resilience/41_Testing-Resilience.md), [EF Core N+1](../../02_Database/6_EF-Core-N-Plus-1.md), [Docker answers (rolling deploy)](01_Docker-Containers.md)

---

## READ THIS FIRST: these answers are frameworks, not stories

This section is about **your own career**. I do not know your real incidents, designs, regrets or numbers at NICE Actimize or your earlier employers, and I will not invent them. An invented story fails the first follow-up ("what was the p99 before and after?", "who disagreed with you?"), and that costs more than having no story.

So every answer below has four parts:
1. **Structure:** what the interviewer is really testing and the order of a strong answer.
2. **Say it (fill-in-the-blank template):** a spoken template with `[brackets]` for your real facts. Do not say a bracket aloud. Replace it with something true.
3. **Evidence you can draw on:** real material in your notes and repo. Use it for the *technical depth* and for honest "I built this to learn" examples. Your repo is a learning portfolio. Never present it as production experience. Your own assessment note says the same: "say it honestly: I built it to learn, and here is how it maps to what I did at work."
4. **Weak answers:** what makes interviewers mark you down.

**How to prepare in one evening:** write a one-page "story bank" with 6 to 8 real stories from your 11 years (an incident, a scaling problem, a migration, a mistake, a conflict, a mentoring win, a trade-off under deadline, a performance win). Most questions below can be answered from the same 6 to 8 stories, told with a different emphasis. For each story write: situation, your role, the decision, the trade-off, a number, the result, and what you would change. Practise each out loud in under 2 minutes.

**The universal shape (use for any story):** Situation (1 sentence), Task and your role (1 sentence), Action and the decision with its trade-off (the longest part), Result with a number, Lesson or what you would do differently. For a senior candidate, spend most time on the decision and the trade-off, not on the heroics.

**Honest notes for the numbers:** use real metrics you can defend: error rate, p95 latency, queue lag, cost per month, deploy frequency, time to detect, time to recover. If you do not remember the exact number, say "roughly" and give the order of magnitude, and never round up to impress.

---

## 1. 🔥 Tell me about the hardest production incident you handled. What was the root cause and what changed afterwards?

**Structure:**
- They test: calm under pressure, a method (not guessing), ownership, and learning that changed the system.
- Order: impact and detection, mitigation first (stop the bleeding), then diagnosis, then root cause, then the permanent fix, then the prevention (alerts, tests, runbook, process).
- Distinguish **trigger** (the deploy, the spike) from **root cause** (the missing timeout, the unbounded retry, the shared pool). Seniors go to the second.
- Show blameless thinking: "the system allowed this", not "X broke it".

**Say it (template):**
"The hardest incident I handled was [one-line description] on [system]. The impact was [users or money or SLA affected, for how long]. We found out because [alert, customer, or monitoring gap], which took [N minutes]. First I focused on stopping the damage: [rollback, feature flag, scale out, failover, rate limit], which brought it back in [N minutes]. Then I found the cause by [metrics, traces, logs, dump, reproduction]. The trigger was [event], but the root cause was [design or config gap, like no timeout, retry storm, lock contention, pool exhaustion]. The permanent fix was [change], and we added [alert on X, load test, runbook, circuit breaker, test]. Afterwards [measurable improvement, like time to detect from N to M]. What I would do differently is [honest improvement]."

**Evidence you can draw on:**
- Technical depth for the diagnosis: [Observability overview](../../09_Observability/11_Observability.md), [Logging](../../09_Observability/7_Logging.md), [Metrics](../../09_Observability/9_Metrics.md), [Distributed tracing](../../09_Observability/10_DistributedTracing.md), [Correlation id](../../09_Observability/8_CorrelationId.md).
- Failure patterns you can name precisely: [Retry storms and layered retries](../../08_HTTP-Resilience/31_Retry.md), [Circuit breaker](../../08_HTTP-Resilience/34_Circuit-Breaker.md), [Bulkhead](../../08_HTTP-Resilience/35_Bulkhead-Isolation.md), [Observability of resilience](../../08_HTTP-Resilience/40_Observability-Of-Resilience.md).
- Starvation and low-CPU hangs: [Concurrency answers Q2](25_Concurrency-DotNet.md).
- A real, honest POC example: the ResiliencePoc has a payment API with chaos injection and a tested order API, see [ChaosActionFilter.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.PaymentApi/Chaos/ChaosActionFilter.cs) and [OrdersController.cs](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi/Controllers/OrdersController.cs). You can say: "I reproduced this class of failure deliberately in a POC to see how the system behaves" as support, not as the main story.
- Tooling for the story: a correlation id in logs ([CorrelationIdMiddleware.cs](../../../../CoreApplication/EC.Api/EC.Api/Middleware/CorrelationIdMiddleware.cs)), Serilog structured logs, Prometheus and Tempo in [CoreApplication](../../../../CoreApplication/README.md).

**Weak answers:** a story where you were the hero who fixed it alone at 3 AM with no lesson; blaming a person or a vendor; no root cause (only "we restarted it"); no change afterwards; an incident that was small and easy; inventing numbers.

**Trap:** *"What would have detected it sooner?"* → "[A specific alert or SLO, for example an alert on queue age or error budget burn rate, not just CPU.]" See [SLO, SLI and alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md).

---

## 2. 🔥 Describe a system you designed that scaled. What broke first and what did you change?

**Structure:**
- They test: whether you reason from numbers and bottlenecks, and know the usual order things break.
- Order: the requirement and the expected load (requests per second, data size, growth), the first design and why it was reasonable, the measurement that showed the first bottleneck, the change, the next bottleneck, and the cost of each change.
- Name the *order* things broke in. The typical order is database queries and indexes, then connection and thread limits, then single database write throughput, then single points of failure. If your story follows it, it sounds true.
- Show restraint: what you chose **not** to build yet.

**Say it (template):**
"The system was [what it did] for [who]. We expected [N requests per second or N records], growing [X per year]. My first design was [simple version] because [reason], which was fine for [load]. What broke first was [the specific bottleneck, like slow queries, one DB, thread starvation, cache stampede, a slow downstream], and we saw it by [metric or trace]. I changed [specific change, like indexes, caching, read replica, async processing with a queue, splitting reads and writes], and it improved [metric from X to Y]. The next limit was [next bottleneck], which I addressed with [change] or decided to leave until [trigger]. The trade-off I accepted was [complexity, eventual consistency, cost]. If I did it again I would [honest improvement]."

**Evidence you can draw on:**
- The standard scaling ladder with reasoning: [Docker answers Q1](01_Docker-Containers.md) (measure, tune queries, scale up, split the DB, load balance with stateless apps, replicas, queues, shard last).
- Back-of-envelope numbers: [24_Back-of-Envelope-Estimation.md](../../01_Foundations/24_Back-of-Envelope-Estimation.md).
- Read scaling and cache: [Redis caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [Cache stampede](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md), [Database replication](../../02_Database/4_Database-Replication.md), [CQRS](../../10_Architecture-And-Distributed-Theory/6_CQRS.md).
- Write scaling: [Partitioning](../../02_Database/15_Database-Partitioning.md), [Sharding](../../02_Database/16_Database-Sharding.md).
- Real code that implements a step of that ladder: [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) (cache-aside that falls back to the DB if Redis is down), [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (read projection), [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (outbox for async work), [nginx.conf](../../../../CoreApplication/nginx.conf) and [docker-compose.yml](../../../../CoreApplication/docker-compose.yml) (multiple API replicas behind a proxy).
- Be honest: the POC has not seen real load. Say "the design I would apply is..." for the parts you have not run.

**Weak answers:** "we used microservices and Kafka" with no reason; scale numbers that do not add up; no bottleneck measurement; jumping to sharding first; claiming something scaled when nobody measured; ignoring cost.

**Trap:** *"How do you know that was the bottleneck?"* → "[The metric or trace that showed it, and the before and after number.]"

---

## 3. A decision you made that you later regretted. What would you do differently?

**Structure:**
- They test: self-awareness, honesty, and whether you learn. A senior who has never regretted a decision is not credible.
- Pick a **real but not catastrophic** decision. Make it a judgment call that was reasonable then, not an obvious blunder.
- Order: the context and constraints at the time, why the decision made sense, when and how you discovered it was wrong, the cost, what you did to recover, and the concrete rule you apply now.
- Own it with "I", and do not blame the team or the deadline.

**Say it (template):**
"I [made decision X] on [project] because [reasonable context: deadline, team skills, information we had]. It worked for [period], but then [what went wrong, how we found out]. The cost was [time, money, incidents, rework]. I [recovered by...]. What I learned, and what I do now, is [specific practice: write an ADR with a revisit trigger, prototype the risky part first, ask for a second review, measure before adopting, keep the option reversible]. For example on [later project] I applied it by [real example]."

**Evidence you can draw on:**
- Honest "design choices I would revisit" from your own repo, usable as a *small* supporting example (not as production experience): the thin generic repository over EF Core ([Repository.cs](../../../../CoreApplication/EC.Persistance/Repository.cs), see [Architecture answers Q3](26_Architecture-Onion-Clean-Hexagonal.md)); MediatR referenced from the domain layer ([BaseDomainEvent.cs](../../../../CoreApplication/EC.Domain/Events/BaseDomainEvent.cs)); repository methods without cancellation tokens ([IRepository.cs](../../../../CoreApplication/EC.Domain/Repositories/IRepository.cs)).
- The decision-record habit that prevents repeated regret: [Architecture answers Q10 (ADR)](26_Architecture-Onion-Clean-Hexagonal.md).
- Your own gap analysis shows self-awareness you can quote in spirit: [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md).
- Real regrets usually come from your work history. Look for these common categories and pick the one that is true for you: adopting a tool too early, over-engineering, skipping tests on a risky change, no rollback plan, accepting an unclear requirement, building instead of buying.

**Weak answers:** "my regret is I work too hard"; a regret that is really a brag; a disaster where you were not responsible; blaming others; no change in behaviour afterwards.

**Trap:** *"Would you make the same decision again with the same information?"* → "[Honest answer: often yes, the decision was reasonable. What I would change is how I validated it and how reversible I made it.]"

---

## 4. How do you decide between building and buying (or using an open-source tool)?

**Structure:**
- They test: judgment about total cost, risk and focus, not tool love.
- Order: is it core to our business (differentiator) or commodity? Then total cost of ownership over 3 years, not only license versus first build. Then risk: security, compliance, vendor lock-in, support, exit path. Then fit: does it do 80 percent without bending our design? Then a time-boxed proof of concept. Then the decision recorded.
- Rule of thumb to state: build what differentiates, buy or adopt what is commodity.

**Say it (template):**
"I start with whether it is core to what we sell. For [example: auth, search, messaging, payments, observability] it is commodity, so I lean to buy or adopt. Then I compare 3-year total cost: license or hosting, integration, upgrades, on-call, and the people who must understand it, against the build cost and the ongoing maintenance, which people underestimate. I check risk: security patches, compliance, data location, vendor lock-in, and the exit plan. I run a time-boxed proof of concept against our top [3] requirements, and I look at community health or vendor support. On [real example] we chose [build or buy] because [reason], and [outcome]. I write it as an ADR with a revisit trigger, like 'if volume passes X' or 'if the license price changes'."

**Evidence you can draw on (these are real choices in your repo, with reasoning you can explain):**
- Identity: Keycloak instead of writing your own auth. See [Keycloak setup](../../05_Auth-And-Security/Auth/9_Keycloak-Setup.md), [Why AuthN and AuthZ](../../05_Auth-And-Security/Auth/1_Why-AuthN-AuthZ.md), and [Security answers Q12](22_Security-Beyond-Auth.md) (do not store passwords yourself).
- Messaging: MassTransit over raw RabbitMQ client, with its EF outbox. See [MassTransit and RabbitMQ topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md), [Outbox](../../07_Messaging/2_Outbox-Pattern.md), code in [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs).
- Gateway: YARP instead of nginx (and a custom gateway). See [ApiGateway](../../04_APIs-And-Realtime/13_ApiGateway.md), [ApiGateway Program.cs](../../../../ApiGateway/EC.ApiGateway/EC.ApiGateway/Program.cs).
- Resilience: Polly instead of hand-written retry. See [Resilience POC implementation](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md).
- Search: SQL full-text first, Elasticsearch when search is core. See [Object storage and search answers Q6](24_ObjectStorage-Search.md).
- Also think of licence risk: a few popular .NET libraries moved to commercial licences in recent years (MediatR and AutoMapper are in this repo). Check the current licence terms before relying on that claim, and use it as an example of why you review licences and have an exit plan.

**Weak answers:** "I always build, I can do better"; "we always buy, it is faster"; comparing only the first cost; ignoring exit cost and maintenance; no proof of concept; choosing the tool you like.

**Trap:** *"The vendor raises the price 3x in two years. What now?"* → "That is why I put the dependency behind a port, which is exactly what ports and adapters are for, and I keep the data exportable. Switching cost is a design decision made on day one."

---

## 5. How do you review a design written by a more junior engineer who is very confident and wrong?

**Structure:**
- They test: technical judgment plus people skill. Two failure modes: being a bully, or letting a bad design through.
- Order: read it fully and find what is **right** first. Separate preference from real risk. Ask questions that let them find the flaw (failure scenarios, numbers, "what happens when X is down?"). Use evidence, not authority: a small test, a load number, a diagram of the failure. Agree the decision criteria before arguing about options. If it is still wrong and high risk, escalate the *risk*, not the person. Close with what they did well, and follow up.
- Tone: curious and specific, in a document or a review meeting, never public embarrassment.

**Say it (template):**
"First I read the whole design and note what is good, because there is almost always something. Then I separate three things: errors that cause real harm like data loss, security or an outage, trade-offs that are a matter of taste, and gaps in information. For the first kind I do not argue, I ask questions that show it: 'what happens if [the queue is down / this runs twice / traffic is 10x]?' or I show a quick number or a small test. On [real example] the design was [what], the flaw was [what], and I [asked / demonstrated], and they [found it / we agreed to change]. If they still disagree on a high-risk point, I write down the risk and the decision criteria and ask a third person to review, so it is not me against them. For the taste items I let them decide, because ownership grows people. Afterwards I check in and credit the improvement publicly."

**Evidence you can draw on:**
- A review checklist you can state, with substance: [Security answers Q1](22_Security-Beyond-Auth.md) (PR security review order), [Security Basics overview](../../05_Auth-And-Security/Security-Basics/00_Overview.md).
- Failure-scenario questions to ask, from your notes: duplicates and retries ([Idempotency](../../08_HTTP-Resilience/33_Idempotency-And-Safe-Retries.md)), "what if the message is delivered twice" ([Duplicate events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md)), "what if the cache is down" ([CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs)), "what if a downstream is slow" ([Timeouts](../../08_HTTP-Resilience/30_Timeouts.md)).
- Concurrency traps that confident people often miss: [Concurrency answers Q3, Q7, Q13](25_Concurrency-DotNet.md).
- Decision criteria and record: [Architecture answers Q10 (ADR)](26_Architecture-Onion-Clean-Hexagonal.md).

**Weak answers:** "I told them they were wrong and showed them the right way"; avoiding the conflict and approving anyway; rewriting their design yourself; only style comments; making it about seniority.

**Trap:** *"They go ahead anyway and it fails. What then?"* → "For a reversible, low-cost decision, I let it happen with a clear checkpoint, because learning from a small failure is cheaper than a blocked team. For an irreversible or high-risk one I escalate with the written risk, before it ships."

---

## 6. How do you introduce a new technology (Kafka, Redis, CQRS) into a team that has never used it?

**Structure:**
- They test: change management, risk control, and pragmatism, not enthusiasm.
- Order: the problem first (what pain, measured), then why the existing tools cannot solve it, then the smallest pilot with a clear success metric, a fallback or kill switch, the operational plan (monitoring, on-call, upgrades, backup), training and a reference implementation, a go or no-go review, then wider rollout.
- Say what you will measure and when you would stop.

**Say it (template):**
"I begin with the problem, not the tool: [measured pain, like p95 of N ms on a hot read, or lost events]. I check whether simpler options fix it, like [index, existing cache, existing queue]. If not, I propose a small pilot on a non-critical path, with a success metric such as [latency from X to Y, error rate] and a kill switch so we can go back. Before we ship I make sure we can operate it: dashboards, alerts, a runbook, backup, who is on call, and the failure behaviour, for example the app must still work if the new component is down. I run a short session and write a short example in the repo, so the team learns by reading working code. After [N weeks] we review the numbers and decide to expand or drop. On [real example] we did this with [tech] and [result]."

**Evidence you can draw on (a real, honest pattern in your repo):**
- Redis introduced as an optimisation that cannot hurt: [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs) falls back to the database on any cache failure, and [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs) uses `AbortOnConnectFail = false` with short timeouts, so Redis being down never blocks startup or requests. That is a concrete kill-switch style answer. Notes: [Redis caching](../../03_Caching-And-CDN/5_Redis-Caching.md), [Cache-aside](../../03_Caching-And-CDN/8_Redis-Basics-And-Cache-Aside.md), [Cache stampede](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md).
- CQRS introduced in steps, not as a big bang: read side first with `ICaseReadService`, see [CQRS note](../../10_Architecture-And-Distributed-Theory/6_CQRS.md) and [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs).
- Kafka vs RabbitMQ, when and why: [Kafka basics](../../07_Messaging/23_Kafka-Basics.md), [MassTransit and RabbitMQ topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md). The honest line: "I know Kafka's model and when to pick it, and I built the messaging in the POC on RabbitMQ."
- Your repo is itself a "reference implementation" you could show a team.

**Weak answers:** "I proposed Kafka because it is the industry standard"; no success metric; no plan for when it fails; resume-driven design; forcing it on a critical path first; training nobody.

**Trap:** *"The pilot works but the team still resists. What do you do?"* → "I ask what they fear, usually operations or learning cost, and fix that: pairing, runbooks, a simpler setup. If the evidence is good and they are still against it, I accept their veto on timing, and I keep the evidence for next quarter."

---

## 7. How do you balance technical debt with feature delivery? Give a real example.

**Structure:**
- They test: whether you treat debt as a business trade-off with numbers, not as a moral issue.
- Order: classify the debt (deliberate and prudent vs reckless), find the **interest** it costs (bugs, slow delivery, incidents, onboarding time), prioritise by interest times how often you touch that code, then fund it in a predictable way (a fixed share of each sprint, or attach it to features that touch the area), make it visible (a debt register with cost), and communicate to product in business terms.
- Say how you avoid creating the bad kind: definition of done, tests, small refactors in the same pull request.

**Say it (template):**
"I treat debt like a loan: some is a smart choice to ship, but it has interest. I keep a visible list and for each item I write the cost: [for example 'adds 2 days to every change in the billing module' or 'caused 3 incidents last quarter']. I prioritise items where the interest is high and the code changes often. I do not ask for a big refactor sprint. I agree with product on a steady share, around [10 to 20 percent] of capacity, and I attach cleanup to feature work in the same area, using the boy-scout rule and small safe steps with tests. On [real example] the problem was [debt], it cost us [measured effect], we fixed it by [approach], and the result was [metric like lead time or defect rate]. I also say no to debt that has no payoff plan."

**Evidence you can draw on:**
- A real, honest debt register already exists in your notes: [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md) (gaps in the repo, priority order) and the roadmap trackers in [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md) and [01_Remaining-Part.md](../../00_Roadmap/01_Remaining-Part.md). Use this as proof you prioritise explicitly.
- Concrete debt items in code you can discuss with their cost and fix order: no consumer idempotency noted in [Duplicate events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md); `CaseController` without a cancellation token ([CaseController.cs](../../../../CoreApplication/EC.Api/EC.Api/Controllers/CaseController.cs)); `GetAllAsync` with no paging ([CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs)); empty `EC.Infrastructure` stub ([Class1.cs](../../../../CoreApplication/EC.Infrastructure/Class1.cs)); no security headers or rate limit on [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs). Say "in my POC I keep a list like this, and I rank by risk and cost".
- Your real work example must come from your job. Pick one with a measurable interest.

**Weak answers:** "we never had time for it"; "I refuse to ship with debt"; a vague "we did a refactor"; no measure; asking for a "rewrite"; no communication with product.

**Trap:** *"Product says no time for debt, ever. What now?"* → "I show the interest in their language: delivery time per feature and incident count. Then I embed small cleanups inside feature work, which needs no separate approval, and I flag the one item that is a real risk, with a date by which it will hurt."

---

## 8. How do you mentor engineers and raise the bar of a team?

**Structure:**
- They test: multiplier effect. At 11 years, your impact is measured through others.
- Order: how you mentor one person (goals, regular 1:1, stretch tasks, feedback that is specific and timely, pairing, letting them own and fail safely), then how you raise the team (code review standards, shared checklists, design reviews, documentation, brown-bag sessions, templates and automation, hiring bar), and then how you measure it (fewer repeated review comments, juniors leading designs, faster onboarding, fewer incidents of the same class).
- Prefer systems over heroics: a checklist and a pipeline raise the bar permanently, a review comment does not.

**Say it (template):**
"With individuals, I start with what they want to grow into, then give them work slightly beyond their comfort, with support: pairing early, review that explains the why, not just 'change this', and regular feedback. I let them own a small design end to end. For the team, I turn repeated feedback into a system: a PR checklist, an automated check, a design template, an ADR habit, and a short regular session on [topic]. On [real example] I mentored [role, not name] who [started at level X], and [outcome: they led a release, reduced bugs, were promoted]. In the team, [what changed, measured by review comments, onboarding time or defects]. I also raise the bar in hiring by [interview rubric, practical exercise]."

**Evidence you can draw on:**
- Your notes themselves show you turn knowledge into teachable material: the structured topic notes under `Notes/System Design/` (concept, problem, solution, interview one-liners) and these answer files use the same teaching format. Reference them as how you would prepare a team session, for example [Security Basics](../../05_Auth-And-Security/Security-Basics/00_Overview.md) is already a ready-made walkthrough for a team talk.
- A reusable review checklist: [Security answers Q1](22_Security-Beyond-Auth.md), [Architecture answers Q1 (architecture tests)](26_Architecture-Onion-Clean-Hexagonal.md) (turn a rule into a failing test).
- The Practice Method in your question file is a mentoring technique you can reuse: [questions file, Practice Method](../01_Interview-Questions-By-Topic.md).
- Your real mentoring stories must come from work. Only claim what happened.

**Weak answers:** "I help whenever they ask"; "I do the hard tasks myself so quality stays high"; no example of someone who grew; only technical tips, no career or feedback side; no mention of scaling beyond one-to-one.

**Trap:** *"A mentee keeps making the same mistake."* → "I check if it is a skill gap, a misunderstanding of expectations, or a tooling gap. Then I fix the cause: pair on it, write the rule down, or automate it so it cannot happen."

---

## 9. A deadline is fixed but the design needs two more weeks. What do you do?

**Structure:**
- They test: judgment under constraint, communication, and the integrity to not hide risk.
- Order: first clarify what is really fixed (date, scope, quality) and why. Then expose the options early, with costs: (1) cut scope to a smaller first release that is safe, (2) ship the simple design behind a feature flag with a clear follow-up, (3) add people (rarely helps), (4) move the date. Recommend one with the risk stated. Get a decision from the owner. Never silently cut quality.
- Protect the non-negotiables: security, data integrity, ability to roll back. Debt is allowed only if recorded and funded.

**Say it (template):**
"First I find out what is really fixed and why: the date, the scope, or both, and what happens if we miss, like [contract, event, regulation]. Then I go to the owner early, with options and costs, not with a complaint. Option one: cut scope to a smaller release that is safe, [what we would ship now]. Option two: ship the simpler design behind a feature flag, with a dated follow-up for the rest, and I list which shortcuts are safe to take, like [manual step, limited volume], and which are not, like [data loss, security, no rollback]. Option three: move the date. I give a recommendation and the risk of each. On [real example] we [chose], and [result]. Whatever we pick, I write down the debt we took on and put it in the plan, so it does not become permanent."

**Evidence you can draw on:**
- Technical techniques that make a fast safe first release possible: expand and contract and backward-compatible schema ([Docker answers Q8](01_Docker-Containers.md)), feature flags and routing at the gateway ([API Gateway](../../04_APIs-And-Realtime/13_ApiGateway.md)), outbox so the simple version does not lose events ([Outbox](../../07_Messaging/2_Outbox-Pattern.md)).
- Non-negotiables you can name from your notes: ownership checks ([Security answers Q2](22_Security-Beyond-Auth.md)), idempotency for payments ([API answers Q5](23_REST-gRPC-GraphQL-API-Design.md)), rollback safety ([Q10 below](#10-how-do-you-migrate-a-live-system-with-zero-downtime-and-rollback-safety-database-change-plus-code-change)).
- Your own plan shows scope control: the roadmap tells you what to stop adding and what to finish ([Honest Position Assessment, plan to Feb end](../../Archive/9_Honest-Position-Assessment.md)).

**Weak answers:** "we worked nights and made it"; "I told them it is impossible"; silently shipping something unsafe; hiding the risk until the last day; promising the date and missing it.

**Trap:** *"The business says all scope, all date, no negotiation."* → "Then I ask them to rank the scope, so if something slips, it is the lowest value item, and I put the risk in writing. I do not absorb it silently."

---

## 10. How do you migrate a live system with zero downtime and rollback safety (database change plus code change)?

This one is technical, so I give a full answer as well as the template.

**Say it:**
"I never couple a schema change and a code change in one step. I use expand and contract, also called parallel change, in several small deployments that are each backward compatible and reversible. Expand: add the new column or table, nullable or with a default, so old code still works. Deploy code that writes to both old and new, and reads the old. Backfill existing rows in small batches, throttled, so I do not lock the table or flood the log. Verify that old and new match with a query and a metric. Switch reads to the new, behind a feature flag so I can flip back in seconds. Run like that for a while. Then stop writing the old, and only after a safe window, contract: drop the old column in a later release. At every step the previous version of the code must still run, because during a rolling deploy old and new versions run together. Rollback is simple at each step: flip the flag or redeploy the previous version, because the data is still in the old shape too. For big tables I watch lock duration and replication lag, use online operations where the edition supports them, and rehearse on a production-sized copy first."

**Why it's true:**
- Rolling deployments mean two code versions live at the same time, so each schema state must work with both. This is why a rename is never a single step: it is add new, copy, switch, drop old.
- SQL Server specifics: adding a nullable column is a metadata-only change and fast. Adding a NOT NULL column with a default is also metadata-only in modern versions for many cases, but verify for your version and column type. Index creation can be done with `ONLINE = ON` on editions that support it. A batch backfill with a `TOP (N)` loop and short transactions avoids long locks and a huge transaction log.
- Dangerous operations to avoid on a big live table: changing a column type in place, dropping a column that old code still reads, big single-transaction updates, adding a foreign key with check on a huge table without planning.
- Data migration beyond one database (moving to a new service or store): dual write through the outbox, or change data capture, run both, compare, shift read traffic gradually, then retire the old. See the strangler pattern in [Architecture answers Q7](26_Architecture-Onion-Clean-Hexagonal.md).
- Rollback safety has two parts: code (previous image, feature flag) and data (the old representation is still correct, or you can reverse-migrate). A step you cannot undo, like dropping a column, gets its own change and a backup point.
- Monitor during each step: error rate, p95 latency, lock waits, replication lag, queue depth, and a data comparison metric.

```sql
-- 1. Expand: nullable, metadata-only
ALTER TABLE Cases ADD StatusCode INT NULL;

-- 3. Backfill in small batches
WHILE 1 = 1
BEGIN
    UPDATE TOP (5000) Cases
    SET StatusCode = CASE Status WHEN 'Open' THEN 1 WHEN 'Closed' THEN 2 END
    WHERE StatusCode IS NULL;
    IF @@ROWCOUNT = 0 BREAK;
    WAITFOR DELAY '00:00:00.200';   -- let the log and replicas breathe
END

-- 6. Contract (a later release, after the safe window)
ALTER TABLE Cases DROP COLUMN Status;
```

```csharp
// Step 2: code writes both, reads old; flag flips reads to new
case.Status = status;                 // old
case.StatusCode = (int)status;        // new
var value = _flags.IsEnabled("read-status-code") ? (Status)case.StatusCode!.Value : case.Status;
```

**Evidence you can draw on:** [Docker answers Q8](01_Docker-Containers.md) (rolling deploy, readiness, graceful shutdown, backward-compatible schema), [Outbox](../../07_Messaging/2_Outbox-Pattern.md), [Rowversion](../../02_Database/5_Concurrency-Rowversion.md), the EF Core migrations folder [EC.Persistance/Migrations](../../../../CoreApplication/EC.Persistance/Migrations) (real migrations you can show, and discuss how you would split a breaking one), [Strangler fig](26_Architecture-Onion-Clean-Hexagonal.md).

**Your real-story template:** "At [company] we had to [change] on [system] with [N users or rows] and no maintenance window. We did it in [N] steps: [expand], [backfill], [switch], [contract]. We tested rollback by [rehearsal on a copy]. We saw [metric] stay flat. The one thing that surprised us was [real surprise]."

**Weak answers:** "we scheduled a maintenance window at night"; one big script and one deploy; no rollback plan; no rehearsal; forgetting that two code versions run together; dropping the old column in the same release.

**Trap:** *"The backfill is running and replication lag grows. What do you do?"* → "Pause it. I throttle with smaller batches and a delay, and watch lag as the control signal. The migration is allowed to take days, the system is not allowed to degrade."

---

## 11. How do you estimate a project with unknowns?

**Structure:**
- They test: honesty about uncertainty and a method, not a number pulled from the air.
- Order: break the work down, separate **known** work from **unknowns**, turn the biggest unknowns into time-boxed spikes first, estimate known work with ranges (best, likely, worst), add buffer in proportion to uncertainty, state assumptions and what is out of scope, give a range with a confidence level, and re-estimate at checkpoints as unknowns shrink. Track estimate versus actual to improve.
- Use relative sizing or three-point estimates, not a single date. Communicate the **cone of uncertainty**: early estimates are wide.

**Say it (template):**
"I split the work into what we know and what we do not. For the unknowns, like [integration with unfamiliar system, performance requirement, new technology], I run a short time-boxed spike first, [1 to 3 days], because that is the cheapest way to turn a guess into a fact. For the known parts I give three numbers: best, likely and worst, and combine them, for example a simple three-point formula (best + 4 x likely + worst) / 6, and I add buffer based on risk and on how often we have been late before. I write down assumptions and what is not included. I give a range, such as [N to M weeks, with about 80 percent confidence], not one date, and I plan a checkpoint at [milestone] where we re-estimate. On [real example], the estimate was [X], the actual was [Y], and what I learned was [calibration lesson]."

**Evidence you can draw on:**
- Quantitative estimation skills (capacity, storage, throughput): [Back-of-envelope estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md).
- A POC as a spike: your POC folders (AuthPoc, ResiliencePoc) are exactly time-boxed spikes that answered "can we do this and what are the pitfalls": [AuthPoc README](../../../../AuthPoc/README.md), [Resilience POC implementation](../../08_HTTP-Resilience/39_DotNet-Implementation-POC.md), [Auth implementation plan](../../05_Auth-And-Security/Auth/8_Implementation-Plan.md).
- Your roadmap with explicit remaining items shows breakdown and tracking: [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md), [01_Remaining-Part.md](../../00_Roadmap/01_Remaining-Part.md).
- Risky items to flag in any estimate, from your notes: data migration, new messaging, security review, performance testing, cross-team dependencies.

**Weak answers:** a single confident date; "two weeks" for everything; padding everything by double without reason; no mention of unknowns or spikes; never revisiting the estimate; blaming product when the estimate was wrong.

**Trap:** *"Give me one number."* → "Okay: the likely case is [X], and I would commit to [Y], which has about [80 percent] confidence. I tell you now which assumptions would move it."

---

## 12. What is the most expensive performance problem you fixed and how did you find it?

**Structure:**
- They test: method (measure, hypothesis, fix, verify), depth in the stack, and business sense ("expensive" in money, user pain or engineer time).
- Order: the symptom and its cost (users, revenue, infrastructure spend), how you narrowed it down (metrics, then traces, then profiler or query plan, a hypothesis you disproved), the root cause, the fix and its trade-off, the verified before and after number, and the guard against regression (a test, alert, or budget).
- Show that you ruled out wrong theories. Good answers include "I first thought it was X, and the data said no".

**Say it (template):**
"The symptom was [slow page or API, timeouts, high infrastructure cost], costing [users, money, SLA]. I started with metrics: [p95, error rate, CPU, DB waits]. That narrowed it to [layer]. Then a trace or a profile showed [the slow part]. My first guess was [wrong theory], and I disproved it by [measure]. The root cause was [for example an N+1 query, a missing or non-covering index, a scan caused by a function on a column, lock contention, thread-pool starvation, a cache stampede, allocation and GC pressure]. The fix was [change], with the trade-off [write cost, memory, complexity]. The result was [p95 from X to Y, cost from A to B], verified under [load test or production metric]. To keep it fixed I added [alert, performance test, query review step]."

**Evidence you can draw on (real, built notes with mechanisms you can explain; the numbers must come from your own measurements):**
- Query level: [EF Core N+1](../../02_Database/6_EF-Core-N-Plus-1.md), [Clustered vs non-clustered index](../../02_Database/1_Clustered-vs-NonClustered-Index.md), [Covering index](../../02_Database/2_Covering-Index-And-Included-Columns.md), [Selectivity and execution plans](../../02_Database/3_Selectivity-And-Execution-Plans.md), [Pagination: offset vs keyset](../../02_Database/7_Pagination-Offset-vs-Keyset.md), [Isolation levels and deadlocks](../../02_Database/4_Isolation-Levels-And-Deadlocks.md).
- App level: [Concurrency answers Q2 (starvation), Q15 (GC)](25_Concurrency-DotNet.md), [Cache stampede](../../03_Caching-And-CDN/9_Redis-Cache-Stampede.md).
- Real code that embodies a fix: [CaseReadService.cs](../../../../CoreApplication/EC.Persistance/CaseReadService.cs) (projection with `AsNoTracking().Select` instead of loading tracked entities), [CachingBehavior.cs](../../../../CoreApplication/EC.Application/Caching/CachingBehavior.cs).
- Tooling you can describe: execution plans in SSMS, Query Store and DMVs in SQL Server, `dotnet-counters`, `dotnet-trace`, OpenTelemetry traces (EF Core instrumentation is wired in [EC.Api Program.cs](../../../../CoreApplication/EC.Api/EC.Api/Program.cs)), Prometheus metrics ([Metrics](../../09_Observability/9_Metrics.md)).
- Do not copy the sample numbers from your notes ("page 1 about 5 ms") as your own results. They are illustrations.

**Weak answers:** "I added an index" with no measurement; "I added caching" as a first move; no before and after number; guessing without profiling; a fix that moved the problem elsewhere; no regression guard.

**Trap:** *"How did you know the index was the fix and not just luck?"* → "I compared the execution plan and logical reads before and after, and ran the same load test. I watch reads and plan shape, not only elapsed time."

---

## 13. Why are you leaving a stable company, and why this one?

**Structure:**
- They test: motivation, risk of leaving quickly again, and whether you researched them. This matters extra for you, because your own assessment notes that the history of several job changes in 11 years will be probed and needs one coherent answer. Read the "5 switches" point in your [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md).
- Order: pull, not push. Say what you are moving **toward** (scope, ownership, problem type, scale, architecture responsibility), not what you are running from. Be positive about your current employer. Connect to a specific thing about **this** company (product, scale, technical problem, engineering culture) that you verified. Show that this is a step in a consistent direction, so the interviewer does not worry that you will leave in 18 months.
- Never criticise people, pay or management. If compensation matters, treat it as a fair consequence, not the reason.

**Say it (template, use only reasons that are true for you):**
"I have had a good run at [current company]. I [grew in what, delivered what]. What I want next is [a specific direction: owning architecture across services, working at larger scale, a product-first engineering culture, deeper platform work]. In my current role the opportunities for that are [honest, neutral limit, like 'limited because the product is mature' or 'the architecture decisions sit elsewhere'], and I do not want to wait for them. Why [this company]: [two specific, verified reasons: a product or technical problem you read about, an engineering blog post, the scale, the way they run reliability, a team or role description]. And I am looking for a place to stay and grow for several years, because [reason: the depth of problem, the path to architect, the team]. In my last roles I [honest framing of the pattern, like 'moved when scope grew']."

**Evidence you can draw on:**
- Your learning plan shows direction and consistency: [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md) and [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md) record a goal of architect-level work and how you have been preparing. Use that to show "I am moving toward architecture work and have been building for it".
- Company research: read each target's engineering blog, tech stack, and public API docs before the interview. A clear answer names one real thing. Do not invent facts about the company.
- Domain scarcity (from your own assessment note): niche domain experience in your current field is an asset to mention only if true and not confidential. Do not share confidential employer details.

**Weak answers:** badmouthing the manager or team; "for more money" as the lead reason; "I was bored"; a generic reason that fits any company; no knowledge of the company; no answer to the short-tenure pattern.

**Trap:** *"You have changed jobs several times. Why would this be different?"* → "[A true, specific answer. For example: earlier moves were for scope growth, and this role gives a multi-year path to the architect scope I want, which I picked deliberately.] I would also ask what a successful first year here looks like, so we both know."

---

## 14. Where do you want to be in 3 years: architect or people manager? Why?

**Structure:**
- They test: self-knowledge, fit with the role they are hiring for, and realism.
- Order: state your choice clearly (do not hedge between both). Give 2 reasons from what energises you, with evidence from your past. Describe what the role is in practice (architect: technical direction, design reviews, trade-offs, cross-team influence, hands-on prototypes; manager: hiring, growth, delivery, performance, people conflicts). Show you understand the cost of your choice. Connect it to the role you are interviewing for. Mention how you are building toward it.
- A good honest middle: "technical leadership with strong mentoring" (staff or principal path) is a real path, but do not use it to avoid answering.

**Say it (template):**
"In three years I want to be [a software architect or principal engineer at a product company, owning technical direction for a product area]. The reason is [what energises you, true: design trade-offs, solving ambiguous system problems, making a team technically better]. I have seen that in [real example where you enjoyed the technical-leadership side, like design reviews, mentoring, an incident post-mortem, a migration]. I know the role is less about writing the most code and more about influence: [writing designs and ADRs, reviewing, aligning teams, staying hands-on enough to be credible]. I am preparing by [concrete things: practising system design with real numbers, building and measuring POCs, mentoring, writing design docs]. I would still want to work closely with managers on growth and hiring, because [reason]. For this role specifically, I see [how this path exists at the company]."

**Evidence you can draw on:**
- Your own stated goal and the preparation record: [Honest Position Assessment](../../Archive/9_Honest-Position-Assessment.md), [0_RoadMapLearning.md](../../00_Roadmap/0_RoadMapLearning.md).
- Concrete architect-level artifacts you can point to: Clean architecture and dependency rule ([Architecture answers](26_Architecture-Onion-Clean-Hexagonal.md)), messaging and outbox design ([Outbox](../../07_Messaging/2_Outbox-Pattern.md), [Saga](../../07_Messaging/6_Orchestration-Saga-Customer-Onboarding.md)), resilience design ([HTTP Resilience intro](../../08_HTTP-Resilience/29_HTTP-Resilience-Intro.md)), security design ([Security answers](22_Security-Beyond-Auth.md)), auth architecture ([Auth roadmap](../../05_Auth-And-Security/Auth/0_Auth-RoadMap.md)), and the POCs as design-validation work: [AuthPoc](../../../../AuthPoc/README.md), [ResiliencePoc](../../../../ResiliencePoc/Demo.OrderApi/Demo.OrderApi.slnx), [CoreApplication](../../../../CoreApplication/README.md).
- Be honest in the interview about what is POC and what is production, and how you want to turn the first into the second.

**Weak answers:** "whatever the company needs" (no direction); "both" with no reasoning; "architect" meaning "stop coding and draw boxes"; "manager" for the title or pay; no plan; a goal that does not exist at the company.

**Trap:** *"Architects at our company still code. Are you fine with that?"* → "Yes, and I prefer it. An architect who stops building loses touch with the cost of the decisions. I keep a hands-on slice, like prototypes, reviews and the hard 10 percent of the code."

---

### Quick recall
Do not invent stories. Fill a story bank of 6 to 8 real stories, then reuse them: situation, decision, trade-off, number, result, what you would change. Incident: stop the bleeding, trigger vs root cause, what changed. Scale: numbers, first bottleneck measured, order things break, what you did not build. Regret: real, reasonable at the time, rule you apply now. Build vs buy: core vs commodity, 3-year cost, risk, exit, proof of concept, ADR. Confident junior: find what is right, ask failure questions, evidence not authority, escalate risk not person. New tech: problem first, pilot, success metric, kill switch, operate it, review. Debt: interest, register, steady share, attach to features. Mentoring: individuals plus systems (checklists, automation). Deadline: clarify what is fixed, options with costs, protect non-negotiables, record debt. Zero-downtime migration: expand, backfill, switch behind a flag, contract later, rollback at each step. Estimate: spikes for unknowns, three-point ranges, assumptions, checkpoints. Performance: measure, disproved theory, root cause, before and after, guard. Leaving: pull not push, specific to the company, coherent pattern. Three years: pick one, reasons from experience, know the cost, show preparation.

End of the answer files for topics 22 to 27.
