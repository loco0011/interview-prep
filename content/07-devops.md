---
id: devops
title: DevOps & Cloud
short: DevOps
color: #f97316
blurb: Docker, CI/CD, Nginx, Kubernetes, AWS and monitoring — explained with everyday pictures.
---

## Cheatsheet
- **Image = recipe + ingredients (read-only). Container = the meal being eaten (temporary).**
- **Dockerfile layer cache: put what changes least at the top.**
- **Build once, promote the same digest everywhere.**
- **Readiness = "open for customers". Liveness = "still breathing".**
- **502 = upstream gave a bad answer. 504 = upstream never answered in time.**
- **Alert on customer pain (failed checkouts), not on CPU.**

## Docker

### Image vs container — why did my uploads vanish after redeploy? {basic, hot, id=16nzm8}
**Definitions**
- **Image:** a **read-only, layered template** containing the app, its dependencies and its filesystem. It's built from a Dockerfile.
- **Container:** a **running instance** of an image, plus a thin **writable layer** that exists only for that container's lifetime.
- **Key difference:** an image is like a class and a container like an object. Files written inside a container disappear when it's replaced.

**Answer:** The uploads were in the container's writable layer. Store them in object storage (S3) or a volume.

> [!remember] The image is a **class**, the container is an **object**. Or: the image is a **frozen pizza**, the container is **the one you're eating**. Crumbs on the plate don't go back into the box.

#### How it works
- Volumes persist beyond the container. Bind mounts map a host folder.
- With multiple replicas, use **object storage**. Local volumes aren't shared between hosts.

> [!real] A Laravel app stored avatars in `storage/app/public`. Every deploy "deleted" all avatars.

#### Senior follow-up
**"Containers should be…"** stateless and disposable (12-factor). State goes in DBs, caches and object stores.

#### Practice task
Upload lands on replica A, download goes to B. Which storage works?

> [!check] A shared object store (S3) with the key saved in the DB.

### How do you make Docker builds fast with layer caching? {mid, hot, id=1iyp6w}
**Key terms**
- **Layer:** each Dockerfile instruction (`RUN`, `COPY`) produces a cached filesystem layer.
- **Layer cache invalidation:** when a layer changes, **it and every layer after it** are rebuilt.
- **Multi-stage build:** several `FROM` stages in one Dockerfile. Later stages copy only the needed output from earlier ones, keeping the final image small.

**Answer:** Order matters: **copy `package.json` + lockfile → install → then copy source.** A source edit then reuses the cached `npm ci` layer. Use **multi-stage** builds for small runtime images.

> [!remember] Packing a suitcase: put the **things you never change at the bottom**. Changing your top shirt shouldn't mean unpacking everything.

#### How it works
```dockerfile
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-slim
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```
- Add `.dockerignore` with `node_modules`, `.git`, `.env`.

> [!real] Builds dropped from 6 minutes to 40 seconds by moving `COPY . .` below `npm ci`.

#### Senior follow-up
**"Production deps only?"** `npm ci --omit=dev` in a separate stage. Also: a non-root `USER`, and pinned base image digests.

#### Practice task
Which layer is invalidated first by a source edit? By a lockfile edit?

> [!check] Source: `COPY . .` onward. Lockfile: `COPY package*.json` onward, so `npm ci` reruns.

### Web is updated but queue workers run old code. Why? {mid, id=k4ch2d}
**Key terms**
- **Queue worker:** a long-running process (`php artisan queue:work`) that pulls and runs jobs. It loads the application code **once at start**.
- **Immutable release:** one built image or artifact deployed unchanged to every process type.

**Answer:** Workers are **long-running processes**: they loaded the code at start. Deploy the **same image** for web and workers, and **restart workers** (`php artisan queue:restart`) on each release.

> [!remember] You updated the **menu at the counter**, but the **kitchen staff are still reading yesterday's printout**.

#### How it works
- One image, different commands: `php-fpm` vs `php artisan queue:work`.
- Old jobs already in the queue must still deserialise → keep payloads backward compatible.

> [!real] A renamed job class caused "class not found" for jobs queued before the deploy.

#### Senior follow-up
**"Graceful worker restart?"** Workers finish the current job, then exit. The supervisor starts the new version.

#### Practice task
A job serialized before the release. What must the new worker handle?

> [!check] Decode and process the old payload (or route it to a compatible handler).

### Why does my container ignore SIGTERM (the PID 1 problem)? {basic, id=12hc0l}
**Key terms**
- **PID 1:** the first process in a container. It receives signals from `docker stop` and must reap zombie child processes.
- **Shell form vs exec form:** `CMD npm start` (runs via `/bin/sh -c`, so the shell is PID 1) vs `CMD ["node", "server.js"]` (the app is PID 1).
- **Init process (tini, `--init`):** a tiny PID 1 that forwards signals and reaps zombies.

**Answer:** With shell-form `CMD npm start` or a wrapper script, **the shell is PID 1** and doesn't forward signals. Use exec form `CMD ["node","server.js"]`, `exec node server.js` in scripts, or `--init` / tini.

> [!remember] A message for the manager goes to the **receptionist (the shell)**, who **doesn't pass it on**. Docker waits, then forcibly evicts everyone (SIGKILL after 10 s).

#### How it works
- `docker stop` sends SIGTERM → waits (default 10 s) → SIGKILL.
- `npm start` also doesn't forward signals well, so run `node` directly.

> [!real] Every deploy took exactly 10 s per container and dropped in-flight requests.

#### Senior follow-up
**"Zombie processes?"** PID 1 must reap child processes. tini/`--init` does this.

#### Practice task
The process tree before and after adding `exec` to the script's last line?

> [!check] Before: sh → node. After: node is PID 1 and gets the signal.

### Why can't my app connect to the database at `localhost` in Docker Compose? {basic, id=1evq00}
**Key terms**
- **Network namespace:** each container has its own network stack, so `localhost` inside a container refers to the container itself.
- **Compose network & service discovery:** Docker Compose puts services on a shared network where each **service name** resolves to that container's IP.
- **Port publishing (`ports: "5433:5432"`):** maps a host port to a container port, for access from the host machine.

**Answer:** Inside a container, `localhost` is **that container itself**. Use the **service name** (`db`) and the **container port** (5432).

> [!remember] Each container is its **own house**. "localhost" means **"my own house"**. To visit the neighbour, use their **address (service name)**.

#### How it works
- Compose creates a network where service names resolve via DNS.
- `ports: "5433:5432"` is host:container. Only the host uses 5433.
- `depends_on` + `condition: service_healthy`, plus retry logic in the app.

> [!real] The single most common Docker beginner bug.

#### Senior follow-up
**"From container to host?"** `host.docker.internal`.

#### Practice task
`db` publishes 5433:5432. Endpoint from the app? From the host?

> [!check] App: `db:5432`. Host: `localhost:5433`.

## CI/CD

### How do you guarantee production runs the exact build you tested? {mid, hot, id=t14h8e}
**Key terms**
- **Image tag:** a movable, human-friendly label (`app:1.4`, `latest`). It can be re-pointed to a different image.
- **Image digest:** an immutable content hash (`sha256:...`) that identifies exactly one image.
- **Build once, promote:** build a single artifact and deploy that same artifact to each environment in turn.

**Answer:** **Build once**, push the image, and **promote the same digest** (`sha256:…`) from staging to production. Tags like `latest` can move; digests can't. Config comes from the environment.

> [!remember] Taste the **exact cake** you'll serve, not "a cake from the same recipe" baked later.

#### How it works
- CI: build → test → push `app@sha256:abc` → deploy staging → smoke test → deploy the same digest to prod.
- Log the deployed digest with release metrics.

> [!real] Rebuilding for production pulled a new base image patch, a "tested" release that wasn't.

#### Senior follow-up
**"Supply chain?"** Sign images (cosign), generate an SBOM, scan (Trivy), and pin base image digests.

#### Practice task
Same tag, different digests. What does that prove?

> [!check] They're different builds. Deploy by digest.

### Why do rolling deploys error during startup, and how do you fix it? {senior, hot, id=jn3exe}
**Key terms**
- **Rolling deployment:** replacing instances gradually so some old and some new versions serve traffic during the rollout.
- **Readiness probe:** checks if a pod can serve traffic. If not, it's removed from Service endpoints.
- **Liveness probe:** checks if a pod is alive. If not, Kubernetes restarts it.
- **Connection draining:** letting existing requests finish before an instance stops.

**Answer:** Traffic hits new pods **before they're ready**, or old pods are killed mid-request. Use **readiness probes**, `maxUnavailable: 0`, graceful **draining**, and **backward-compatible** DB changes.

> [!remember] A new cashier opens their till **only after counting the float** (readiness). The leaving cashier **finishes the current customer** before closing (draining).

#### How it works
- Readiness: checks DB connection and warm-up. Only then do Service endpoints include the pod.
- `preStop: sleep 5` lets the load balancer stop sending traffic before SIGTERM.
- Both versions run at once, so the schema must work for both (expand/contract).

> [!real] JVM/Node apps warming caches for 15 s returned 503s on every deploy until a readiness probe was added.

#### Senior follow-up
**"Liveness pitfalls?"** Don't make liveness check the DB. A DB blip would restart every pod (cascading failure).

#### Practice task
Startup 15 s, old request 5 s. Draw the rollout.

> [!check] Start new → wait ready → shift traffic → old one drains → old one stops.

### Secret rotated in the vault, but workers still use the old one. Why? {mid, id=j8rhlu}
**Key terms**
- **Secret rotation:** replacing a credential with a new one on a schedule or after exposure.
- **Secrets manager (Vault, AWS Secrets Manager):** a service that stores, versions and distributes secrets.
- **Environment variable injection:** secrets passed as env vars are read when the process **starts** and don't change while it runs.

**Answer:** Env vars are read **at process start**. Running processes keep the old value until restarted. Rotate with **overlap**: both old and new valid → roll all consumers → verify → revoke the old one.

> [!remember] Changing the office door code: **tell everyone and confirm they all got in** with the new code before you disable the old one.

#### How it works
- Dual credentials (two active API keys / DB users) make rotation zero-downtime.
- Or the app fetches secrets at runtime with a short-lived cache (AWS Secrets Manager, Vault agent).

> [!real] Revoking the old DB password immediately broke the nightly cron that nobody remembered.

#### Senior follow-up
**"Best practice?"** Short-lived, dynamic credentials (Vault DB secrets, IAM roles) instead of long-lived static ones.

#### Practice task
What must you see before disabling the old credential?

> [!check] Successful auth with the new credential from every consumer, including cron and background workers.

## Servers & Networking

### Nginx says 1 s, the app says 50 ms. Where did the time go? {mid, hot, id=147zak}
**Key terms**
- **Reverse proxy:** a server (Nginx) that receives client requests and forwards them to backend (upstream) servers.
- **`$request_time`:** total time Nginx spent on the request, from the first client byte to the last byte sent.
- **`$upstream_response_time`:** time spent waiting for and receiving the upstream's response.

**Answer:** Compare `$request_time` with `$upstream_connect_time` / `$upstream_response_time`. The gap is often **sending a big response to a slow client**, buffering, or queueing for an app worker.

> [!remember] The chef plated in 50 seconds, but the **waiter walked it to a table across town**.

#### How it works
- `log_format` with upstream timings + `$body_bytes_sent`.
- Slow client + large download = long `request_time`, short upstream time.

> [!real] Large CSV exports looked "slow" in Nginx logs, but only mobile users on 3G were affected.

#### Senior follow-up
**"Fix?"** gzip/brotli, a CDN for big files, signed S3 URLs, and smaller payloads.

#### Practice task
Upstream is fast, total is slow, only on big downloads. What's next?

> [!check] Compare bytes sent and transfer time by client or network.

### Why is the first page visit slow? {mid, hot, id=c3agfc}
**Key terms**
- **TCP handshake:** the round trip that opens a connection.
- **TLS handshake:** extra round trips to set up encryption (TLS 1.3 needs one).
- **TTFB (Time To First Byte):** time from sending the request to receiving the first byte of the response.
- **Keep-alive / connection reuse:** later requests reuse an open connection and skip the handshakes.

**Answer:** A new connection costs **DNS + TCP + TLS handshakes** before any request. Later requests reuse the connection. Read the DevTools waterfall: DNS, Connect, SSL, **TTFB** (server time), Download.

> [!remember] The first phone call needs **finding the number, dialling, and "who's this?"**. Later calls on the same line go straight to talking.

#### How it works
- Fixes: CDN near users, HTTP/2 or HTTP/3, TLS 1.3, keep-alive, `preconnect` hints.
- TTFB = server work + network latency.

> [!real] Users in India hitting a US-only server: 600 ms just in handshakes. A CDN edge cut that to ~80 ms.

#### Senior follow-up
**"HTTP/3?"** QUIC over UDP: fewer round trips and no TCP head-of-line blocking.

#### Practice task
200 ms TLS, 40 ms wait. What shrinks with connection reuse?

> [!check] The 200 ms TLS. The ~40 ms server wait stays.

### 502 vs 503 vs 504? {mid, id=1ck51p}
**Definitions**
- **502 Bad Gateway:** the proxy reached the upstream server but got an **invalid response** or the connection failed (refused, reset, crashed process).
- **503 Service Unavailable:** the server is **temporarily unable to handle** the request (overloaded, maintenance, no healthy backends).
- **504 Gateway Timeout:** the proxy **didn't get a response in time** from the upstream.
- **Key difference:** 502 = a bad answer, 503 = "can't serve now", 504 = no answer in time.

> [!remember] Calling a shop. **502**: someone picks up and **hangs up** or talks nonsense. **504**: it **rings and rings**. **503**: a recorded "we're closed".

#### How it works
- 502 → check if the app is running, the port, the socket, crashes (php-fpm down).
- 504 → slow queries or APIs, `proxy_read_timeout`.

> [!real] PHP-FPM out of workers → 502/504 depending on whether connections were refused or queued until timeout.

#### Senior follow-up
**"Raise the timeout?"** Rarely the fix. Find why the upstream is slow.

#### Practice task
Classify an upstream reset vs no headers before the deadline.

> [!check] 502 and 504.

### "No space left on device", but `df` shows free space. Why? {basic, id=14k6po}
**Key terms**
- **Inode:** a filesystem record holding a file's metadata (owner, permissions, block locations). Each file uses one, and their number is fixed when the filesystem is created.
- **`df -h` vs `df -i`:** free disk **space** vs free **inodes**.

**Answer:** You ran out of **inodes** (file-count slots), not bytes. Check `df -i`. Millions of tiny files (sessions, cache) cause it. Another cause: **deleted files still held open** (`lsof +L1`).

> [!remember] A car park with **empty space but no numbered bays left**. You can't park another car.

#### How it works
- Find the culprit: `find /var -xdev -type f | cut -d/ -f2-3 | sort | uniq -c | sort -n`.
- Fix: retention or cleanup, or fewer, bigger files.

> [!real] PHP file sessions without garbage collection filled every inode on a server.

#### Senior follow-up
**"Docker hosts?"** `docker system prune` for images and volumes. Log rotation for container logs.

#### Practice task
40% bytes, 100% inodes. Does compressing files help?

> [!check] No. You need fewer files.

## Cloud & Kubernetes

### Design image upload with thumbnails on AWS. {mid, hot, id=1qzdyx}
**Key terms**
- **S3:** AWS object storage for files.
- **Pre-signed URL:** a time-limited URL that lets a client upload or download one S3 object directly, without AWS credentials.
- **SQS:** AWS's managed message queue. **Lambda:** AWS's serverless functions, triggered by events.

**Answer:** Client uploads to **S3 via a pre-signed URL** → S3 event → **SQS** → worker/Lambda resizes → saves the thumbnail. The API stays fast. Make processing **idempotent**.

> [!remember] Drop a film at the **photo lab counter** and get a receipt. Developing happens **in the back**. You collect prints later.

#### How it works
- Pre-signed URL = the file never passes through your API servers.
- Thumbnail key = `{key}/{versionId}/{w}x{h}.webp`, so duplicates overwrite the same thing.
- DLQ for images that fail repeatedly.

> [!real] The standard pattern at almost every SaaS with user media. CloudFront serves the results.

#### Senior follow-up
**"Security?"** Limit content type and size in the pre-signed policy. Scan uploads. Keep the bucket private.

#### Practice task
The same event arrives twice, and tomorrow the photo is replaced. Thumbnail identity?

> [!check] Key + version + size spec. Duplicates converge, and a replacement gets a new thumbnail.

### Pods are running but get no traffic. What do you check? {mid, id=t46728}
**Key terms**
- **Pod:** the smallest deployable unit in Kubernetes, one or more containers.
- **Service:** a stable virtual IP and DNS name that load-balances to pods matching its **label selector**.
- **Endpoints:** the list of ready pod IPs a Service currently routes to.
- **Ingress:** HTTP routing from outside the cluster to Services.

**Answer:** Follow the chain **Ingress → Service → Endpoints → Pod**. Usually the **Service selector doesn't match the pod labels**, the pod **isn't Ready**, or the **targetPort** is wrong.

> [!remember] Mail isn't arriving: check the **street sign (Ingress)**, the **house number (Service selector)**, and whether **anyone's home (readiness)**.

#### How it works
```bash
kubectl get endpoints orders        # empty = selector/readiness issue
kubectl describe svc orders
kubectl get pods --show-labels
```

> [!real] A Helm change set `app: orders-v2` and the Service still selected `app: orders`, so there were zero endpoints.

#### Senior follow-up
**"Requests vs limits?"** Requests = scheduling guarantees. Limits = caps (CPU throttling, memory OOMKill).

#### Practice task
Pods have `app=orders-v2`, the Service selects `app=orders`. Endpoints?

> [!check] None.

### Vertical vs horizontal scaling — why didn't more replicas help? {basic, hot, id=1k83rm}
**Definitions**
- **Vertical scaling (scale up):** give one machine **more resources** (CPU, RAM).
- **Horizontal scaling (scale out):** add **more machines or instances** and spread the load across them.
- **Key difference:** vertical is simple but has a ceiling and a single point of failure. Horizontal scales further but needs stateless services and a load balancer.

**Answer:** More web replicas only help if the web tier is the bottleneck. If everyone waits on one database row or a saturated DB, they don't.

> [!remember] Hiring **more cashiers** doesn't help if everyone's waiting for **the only card machine**.

#### How it works
- Find the saturated resource: CPU, memory, connections, locks, I/O.
- Stateless web scales out easily. Databases usually scale up, then use replicas or shards.

> [!real] Ten more pods didn't help a checkout updating one "global counter" row on every order.

#### Senior follow-up
**"Autoscaling metric?"** CPU for compute-bound services. Queue depth or request latency for I/O-bound workers (KEDA).

#### Practice task
Trace 1: web CPU bound. Trace 2: lock wait on one row. Which benefits from replicas?

> [!check] Trace 1. Trace 2 needs a write redesign.

## Monitoring

### How do you evaluate a canary release? {senior, id=16sct0}
**Key terms**
- **Canary release:** deploying a new version to a **small share of traffic** first, comparing it with the current version, then promoting or rolling back.
- **Baseline:** the current version's metrics over the same period, used for comparison.

**Answer:** Compare **canary vs baseline side by side** (same routes, regions, time). A 5% canary's errors are **diluted** in global graphs. Set automatic rollback thresholds.

> [!remember] One **bad apple** in a crate of 20 barely changes the crate's average. **Look at the apple.**

#### How it works
- Split metrics by `version` label.
- Tools: Argo Rollouts / Flagger with automated analysis.

> [!real] Old: 19/9,500 errors = 0.2%. Canary: 10/500 = **2%**. Combined: 0.29%, which "looks fine".

#### Senior follow-up
**"Sample size?"** Too little traffic means noisy results. Run longer or route more traffic before deciding.

#### Practice task
The limit is 0.5%. Promote?

> [!check] No. The canary is at 2%. Pause and investigate.

### What should page the on-call engineer? {mid, hot, id=etplom}
**Key terms**
- **SLI (Service Level Indicator):** a measured value of user experience (e.g. % of successful checkouts).
- **SLO (Service Level Objective):** the target for an SLI (e.g. 99.9% over 30 days).
- **Error budget:** the allowed failure (100% − SLO). The **burn rate** is how fast you're using it.
- **Symptom vs cause alerting:** alert on what users feel, and use resource metrics to diagnose.

**Answer:** **Symptoms customers feel** (SLOs): checkout success rate, latency p99, error-budget burn. CPU and memory are for **diagnosis**, not paging.

> [!remember] A smoke alarm should go off for **smoke in the house**, not because the **oven is warm**.

#### How it works
- SLI (what you measure) → SLO (target, e.g. 99.9%) → error budget (allowed failure).
- Alert on burn rate (fast burn = page, slow burn = ticket).
- Golden signals: latency, traffic, errors, saturation.

> [!real] Every server was green while the payment provider returned "unavailable" with HTTP 200. Only a business metric caught it.

#### Senior follow-up
**"Alert fatigue?"** Every page must be actionable. Delete or downgrade the noisy ones.

#### Practice task
Everything returns 200, but the body says "payment unavailable". What signal catches it?

> [!check] Successful checkouts ÷ valid attempts, with failure reasons.
