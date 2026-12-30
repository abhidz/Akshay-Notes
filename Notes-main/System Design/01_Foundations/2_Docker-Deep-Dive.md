# Docker Deep Dive: Database Separation Discussion

Continuation of [1_Docker.md](1_Docker.md). This file captures the step-by-step discussion on **Database Separation** (API container + SQL container) and the Docker/Compose concepts behind it.

Status: Compose file exists ([docker-compose.yml](../../../CoreApplication/docker-compose.yml)) with `sqlserver`, `rabbitmq`, `ec-api`. nginx load balancer with 3 replicas is also done (see note 3).

---

## Step 1: Why separate the app and the DB?

```text
Without separation:            With separation:
[ One Server ]                       ┌─ API #1 ─┐
  ├── API                     Client →│─ API #2 ─│→ SQL Server (1 instance, owns data)
  └── SQL (data inside)              └─ API #3 ─┘
```

| Problem when together | Why |
|---|---|
| Scaling blocked | 3 API copies would mean 3 DB copies with different data |
| Data dies with the container | Containers are disposable; redeploying the API wipes the DB |
| Different resource needs | API needs CPU; DB needs RAM, disk, I/O |
| Different lifecycles | API deployed often; DB rarely replaced |
| Security | DB should be reachable only by the API |

**Rule:** stateless things scale by copying; stateful things live in one protected place.

- API = **stateless** (copy, kill, replace freely).
- DB = **stateful** (single source of truth, persistent volume).

---

## Step 1b: Is running 3 API instances on ONE server useful?

Mostly **no**. Limited benefit on one machine.

| Benefit on one server | Real? |
|---|---|
| Crash isolation (one process dies, others serve) | Yes, small gain |
| Zero-downtime deploy (restart one by one) | Yes, real benefit |
| More CPU usage | Weak. Kestrel/.NET already uses all cores from one instance |
| Survive server failure | **No.** All 3 die with the machine |
| Handle more load | **No.** Same CPU, RAM, network |

Real value appears when instances are on **different servers** behind a load balancer:

```text
Server A: API #1, API #2
Server B: API #3
        ↓
   Load Balancer
        ↓
   Shared SQL (one place)
```

Two separate arguments:

1. **Instance count and DB separation are different points.** Even with 1 API instance, separating the DB wins (data survives API deploys, tuned and secured separately, ready for later scaling).
2. **The 3-instance demo is for learning.** It proves the API is stateless and the shared DB keeps data consistent.

---

## Step 2: Why Docker? The portable unit

Without Docker, every machine needs .NET runtime, SQL, RabbitMQ (Erlang) installed and configured by hand, and each ends up slightly different ("works on my machine").

```text
Image     = frozen package (app + runtime + libs + config defaults)
Container = a running instance of that image
```

| Need | How Docker helps |
|---|---|
| Run 3 API copies | `docker run` the same image 3 times |
| Replace a broken API | Delete container, start a fresh one in seconds |
| Run SQL without installing it | Pull `mssql/server` image |
| Move to another server / AWS | Ship the image, nothing to reinstall |

Container vs VM: a VM carries a full OS (heavy, slow). A container shares the host kernel (light, seconds to start).

**Key idea:** a container is **disposable**. Anything written inside is lost when it is removed. Fine for a stateless API, dangerous for a DB. See Step 3.

---

## Dockerfile vs docker-compose.yml (TL;DR)

| | Dockerfile | docker-compose.yml |
|---|---|---|
| Answers | "How do I build this one app?" | "How do I run the whole system?" |
| Scope | 1 image | N containers (API, SQL, RabbitMQ) |
| Command | `docker build` | `docker compose up` |

- Dockerfile = recipe for one image.
- Compose = runs several containers together and defines ports, env vars, networks, volumes, start order.

---

## Reading Docker Desktop: what is a container, what is `ec`?

```text
ec  (Compose project / group label, NOT a container)
 ├── rabbitmq   (container)
 ├── sqlserver  (container)
 └── api        (container, stopped = faint row)
```

- `ec` comes from `name: ec` at the top of the compose file. It only groups containers.
- Green dot = running. Hollow dot / faint row = **stopped (exited)**.
- A faint `api` container with name `api` is likely a **leftover from an older compose version** (the current service is `ec-api`). Orphan.

Useful commands:

```powershell
docker logs api                                              # why it exited
docker compose ls                                            # projects and status
docker compose -f CoreApplication/docker-compose.yml ps -a   # containers of this project
docker compose -f CoreApplication/docker-compose.yml up -d --remove-orphans   # clean stale containers
```

---

## Step 3: Volumes (how the DB keeps data)

A container's filesystem is temporary. A **volume** is storage managed by Docker **outside** the container, mounted into it.

```text
sqlserver container ──mounts──► volume: ec-sql-data
   /var/opt/mssql  ◄────────────► (stored on host, survives)
```

```yaml
volumes:
  - ec-sql-data:/var/opt/mssql   # volume : path inside container
...
volumes:
  ec-sql-data:                   # declares the volume
```

| Action | Data |
|---|---|
| `docker compose stop` / `down` | **Kept** (volume stays) |
| Delete / recreate `sqlserver` container | **Kept** (new container mounts the same volume) |
| `docker compose down -v` | **Lost** (`-v` deletes volumes) |
| Delete volume in Docker Desktop | **Lost** |

Common misconception: plain `down` does **not** delete data. Only `down -v` does. After `down -v` + `up`, empty tables are expected, not a bug.

Database Separation in Docker terms: API is stateless and disposable (no volume); DB is stateful (gets a volume).

---

## Step 4: The Compose network (`Server=sqlserver`, not `localhost`)

Each container has its **own** `localhost`. In the API container, `localhost` is the API itself, so `Server=localhost` finds no SQL.

Compose creates a private network (`ec_default`) and Docker DNS makes each **service name a hostname**:

```text
        network: ec_default
 ┌────────────┬────────────┬────────────┐
 │  ec-api    │ sqlserver  │  rabbitmq  │
 └────────────┴────────────┴────────────┘
 ec-api → sqlserver:1433
 ec-api → rabbitmq:5672
```

```text
Server=sqlserver,1433
RabbitMqSettings__Uri: rabbitmq://rabbitmq
```

**Rule:** to reach service A from service B, use A's **service name** as the hostname.

| Where `sqlserver` appears | Meaning |
|---|---|
| `Server=sqlserver,1433` | Network hostname (how to reach it) |
| `depends_on: sqlserver` | Start-order dependency (when to start) |

### Two kinds of ports

```yaml
ports:
  - "1433:1433"   # host_port : container_port
```

| Who connects | Address | Uses |
|---|---|---|
| API container → SQL | `sqlserver:1433` | Internal network; `ports:` not involved |
| You (SSMS / Azure Data Studio) → SQL | `localhost:1433` | Published port on your PC |

`ports:` is only for access from **outside** Docker. Removing it from `sqlserver` keeps the API working but hides the DB from the outside (matches the "only the API talks to the DB" security goal).

---

## Step 5: Scaling the API to 3 instances

Terminology: **3 instances = 3 containers** of the **same service**, built from the **same image**.

| Term | Meaning | Count |
|---|---|---|
| Image | Package built from Dockerfile (`ecapi:compose`) | 1 |
| Service | Definition in compose (`ec-api:`) | 1 |
| Container | Running copy | 3 |

```powershell
docker compose up -d --scale ec-api=3
```

This fails with the current file for two reasons:

| Problem | Cause | Fix |
|---|---|---|
| Name clash | `container_name: ec-api` is fixed, only one container can have it | Remove `container_name`; Compose generates `ec-ec-api-1/2/3` |
| Port clash | `ports: "8080:8080"`: host port 8080 can be owned by **one** container | Do not publish the API port directly |

- **Inside Docker** all 3 containers can listen on 8080 (each has an isolated network). No clash.
- **The clash is only on the host side.** Alternatives like `"8080-8082:8080"` give each container a different host port, but users cannot be expected to choose a port.

Users need **one fixed address**. That is the job of a **load balancer**:

```text
Client → :8080 → [ Load Balancer ] ─┬→ ec-api-1:8080
                                    ├→ ec-api-2:8080
                                    └→ ec-api-3:8080
                                          ↓
                                      sqlserver
```

- Only the load balancer publishes a port; API containers stay internal and are reached by service name.
- Compose DNS resolves `ec-api` to several IPs, one per replica.

A load balancer also:

- spreads requests across instances
- stops sending traffic to a dead instance
- lets you add or remove instances without users noticing

Statelessness check: consecutive calls (`POST /customers`, `GET /customers/1`) may hit different instances. This only works if the API keeps **no state in memory** and everything lives in the shared DB.

---

## Step 6: Load balancer with nginx

An `nginx` service sits in front of `ec-api`; `ports` and `container_name` were removed from `ec-api`, scaled to 3 replicas, requests verified spreading across instances. Details in [3_Nginx-LoadBalancer-Proxy.md](3_Nginx-LoadBalancer-Proxy.md).

Status: ✅ Done

---

## Crux

1. **Dockerfile builds one image; Compose runs many containers.**
2. **Image = template, container = running copy, service = definition, project = group (`ec`).**
3. **Containers are disposable; DB data lives in a volume.** Plain `down` keeps data, `down -v` deletes it.
4. **Service name = hostname** inside the Compose network. `localhost` is the container itself.
5. **`ports:` is for outside access only.** Container-to-container traffic does not need it.
6. **Scaling the API needs no fixed `container_name` and no direct host port**, so a load balancer is placed in front.
7. **3 instances on one host = availability and deploy safety, not capacity.** Real scaling needs more hosts.
8. **API stateless, DB stateful.** That split is the whole point of Database Separation.
