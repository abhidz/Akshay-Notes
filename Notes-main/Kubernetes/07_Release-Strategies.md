# 07. Rolling, blue-green, canary and rollback

## Problem
You want to release v2 without downtime, and go back quickly if it is broken.

| Strategy | How | Good | Cost |
|---|---|---|---|
| Rolling (default) | Replace Pods a few at a time | No extra setup | v1 and v2 run together; rollback is gradual |
| Blue-green | Run v1 and v2 fully, then switch all traffic | Instant switch and rollback | Double the Pods for a while |
| Canary | Send a small share of traffic to v2 first | Limits the damage of a bug | Needs traffic control and monitoring |

## Picture it
`order-api` has **4 Pods on v1**, and you want to release **v2**, which might have a bug.

### 1. Rolling update: replace one at a time
Like replacing cashiers one by one, so the shop never closes.

```text
Start     [v1] [v1] [v1] [v1]
Step 1    [v2] [v1] [v1] [v1]
Step 2    [v2] [v2] [v1] [v1]
Step 3    [v2] [v2] [v2] [v1]
Done      [v2] [v2] [v2] [v2]
```

Each new Pod must be **ready** before an old one is removed.
**If v2 has a bug:** some users have already hit it, and you roll back gradually.

### 2. Blue-green: build a second shop, then move the signboard

```text
BEFORE    users ──► BLUE  [v1][v1][v1][v1]
                    GREEN [v2][v2][v2][v2]   (running, you test it, no users)

SWITCH    users ──► GREEN [v2][v2][v2][v2]
                    BLUE  [v1][v1][v1][v1]   (kept as backup)
```

**If v2 has a bug:** point users back to BLUE, almost instantly.
The extra 4 Pods are temporary: **4 → 8 (during release) → 4**. The team decides how long to keep v1.

### 3. Canary: let a few customers try first

```text
10:00   90% ──► v1      10% ──► v2    watch errors
11:00   50% ──► v1      50% ──► v2    still fine
12:00                   100% ──► v2
```

**If v2 has a bug:** out of 1,000 users, only about 100 saw it. Send everyone back to v1.

### 4. Rollback: the undo button

| Strategy | How you undo | Speed |
|---|---|---|
| Rolling | `kubectl rollout undo deployment/order-api` | Gradual |
| Blue-green | Switch back to blue | Instant |
| Canary | Send 100% to v1 | Fast |

Rollback brings back the old **code**, not the old **database**.

**Which one?** Normal release: rolling (the Kubernetes default). Need instant undo: blue-green. Risky change: canary.

## Environments before prod
The same build is promoted step by step: **Dev → Test → Stage → Prod**.

| | Question it answers |
|---|---|
| Environments | Does v2 work? (before prod) |
| Release strategy | How do we put v2 into prod safely? |

You need both: real traffic, more data and different config can expose bugs only in prod.

## Rolling update (YAML and commands)

```yaml
spec:                        # in the Deployment
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1            # at most 1 extra Pod
      maxUnavailable: 0      # never drop below the desired count
```

```bash
kubectl set image deployment/order-api order-api=order-api:v2
kubectl rollout status deployment/order-api
kubectl rollout history deployment/order-api
kubectl rollout undo deployment/order-api
```

A readiness probe is needed, otherwise traffic may reach a Pod that isn't ready.

## Blue-green
Two Deployments (`order-api-blue`, `order-api-green`) whose Pods have a `version` label. The Service picks one.

```yaml
  selector:
    app: order-api
    version: blue     # change to green to switch; back to blue to roll back
```

## Canary
Simple form: 9 Pods of v1 and 1 Pod of v2 behind the same Service, so roughly 10% goes to v2.
For exact percentages, use a tool such as Argo Rollouts.

## Database changes
Old and new code may run against the same database, and a rollback does not undo the schema.
Add first (new nullable column), remove later.

## Interview Q&A
**Rolling vs blue-green?** Rolling replaces gradually; blue-green switches all traffic at once and needs double capacity.

**What is canary?** Releasing to a small share of traffic first.

**How do you roll back?** `kubectl rollout undo` for rolling; switch the selector back for blue-green.
