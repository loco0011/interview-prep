---
id: system-design
title: System Design
short: System Design
color: #5f7391
blurb: APIs, queues, sagas, CAP, load balancing and classic design problems — each with a picture and a real system.
---

## Cheatsheet
- **Interview flow: requirements → numbers → API → data model → high-level design → bottlenecks → trade-offs.**
- **Long job? Return 202 + a status URL** (a claim ticket).
- **Idempotent = pressing the lift button twice.** "Set to 3" is safe. "Add 1" needs a key.
- **Queue = to-do list (one worker takes it). Log = newspaper (every team reads its own copy).**
- **Saga = a chain of local steps + undo steps.** No distributed transactions.
- **CAP:** during a network split, pick **correct** (refuse) or **available** (accept and reconcile later).
- **Token bucket = burst allowed, steady rate enforced.**

## API Design

### How do you design an API for a job that takes 5 minutes? {mid, hot, id=1rbgug}
**Short answer:** `POST /exports` → **202 Accepted** + `Location: /exports/123` → client **polls** (or gets a webhook or push) → status `done` with a download URL. Accept an **idempotency key** so retries return the same job.

> [!remember] **Dry cleaning**: you hand over the clothes, get a **ticket**, and come back later. You don't stand at the counter for 5 minutes.

#### How it works
```http
POST /exports  Idempotency-Key: k1      →  202 { "id": "123", "status": "queued" }
GET  /exports/123                       →  200 { "status": "running", "progress": 40 }
GET  /exports/123                       →  200 { "status": "done", "url": "..." }
```
- Authorize both status and download. Expire files after N days.

> [!real] Stripe reports, AWS async jobs, GitHub archive downloads.

#### Senior follow-up
**"Polling cost?"** Return `Retry-After` and use backoff. Use webhooks or SSE for push.

#### Practice task
The client timed out after submitting. How does it find the same export?

> [!check] Retry with the same idempotency key (or a client-supplied ID). The server returns the existing job.

### What is idempotency? Is PATCH idempotent? {basic, hot, id=1qoh98}
**Short answer:** Idempotent = **doing it twice gives the same result as once**. GET, PUT and DELETE are meant to be idempotent. POST isn't. **PATCH depends on the content**: "set qty = 3" is idempotent, "increment by 1" is not, so it needs an idempotency key.

> [!remember] A **light switch "ON"** is idempotent: press it 5 times, it's on. A **"+1 volume" button** isn't.

#### How it works
- Server stores `(idempotency_key → response)` and replays it.
- For concurrent edits: `If-Match: <etag>` → 412 on conflict (optimistic locking).

> [!real] Mobile apps on flaky networks retry automatically. Without this, carts get double quantities.

#### Senior follow-up
**"Safe vs idempotent?"** Safe = no side effects (GET). Idempotent = repeatable side effects (PUT/DELETE).

#### Practice task
Qty 2. Replay "set to 3" twice, and "increment" twice with no dedupe.

> [!check] 3 and 4.

### REST vs GraphQL vs gRPC — when do you use each? {mid, id=7tdmmo}
**Short answer:**
- **REST** for simple, cacheable public APIs.
- **GraphQL** when clients (mobile, web) need **flexible field selection** from many sources.
- **gRPC** for **fast, typed service-to-service** calls and streaming.

> [!remember] REST = a **set menu** (fixed dishes). GraphQL = a **buffet** (take what you want, but the kitchen must handle greedy plates). gRPC = **kitchen-to-kitchen intercom**: fast and strict.

#### How it works
- GraphQL risks: N+1 resolvers (use DataLoader), expensive queries (depth and cost limits), harder HTTP caching.
- gRPC: Protobuf, HTTP/2, bidirectional streaming. Not browser-native (needs gRPC-Web).

> [!real] GitHub offers REST + GraphQL. Netflix and Uber use gRPC internally.

#### Senior follow-up
**"BFF?"** A Backend-for-Frontend per client type is an alternative to GraphQL.

#### Practice task
A query asks for reviews of 100 products. What do you check first?

> [!check] The number of DB round trips. Batch with DataLoader and limit sizes.

### How do you secure a bulk export across multiple accounts? {mid, hot, id=3crjpu}
**Short answer:** **Authorize every record** against the caller's accounts while building the export, store it privately, and serve it through an endpoint that **re-checks access** (or with **short-lived** signed URLs).

> [!remember] Photocopying files for someone: check their clearance **for each file**, and check again **when they collect the copies**.

#### How it works
- Query scoped by `account_id IN (allowed)`, never by IDs from the client alone.
- Signed URLs expire (5–15 min). Long-lived links can't be revoked.
- Audit-log who exported what.

> [!real] Data leaks from "export all" endpoints that forgot tenant scoping are common SaaS incidents.

#### Senior follow-up
**"Instant revocation?"** A download proxy that re-authorizes before streaming the bytes.

#### Practice task
The export was created yesterday and access was removed today. How do you block it?

> [!check] Re-authorize in the download endpoint. A long-lived link alone can't.

## Architecture

### One tenant floods the queue. How do you keep it fair for others (noisy neighbour)? {senior, id=ef38xv}
**Short answer:** **Fair scheduling**: per-tenant queues (or partitions) + round-robin dispatch + a **per-tenant concurrency cap**. Idle capacity can still serve the big tenant.

> [!remember] A **buffet line**: one person with 100 plates shouldn't block someone who wants **one bread roll**. Let them take turns.

#### How it works
- Monitor **queue age per tenant**, not just total depth.
- Weighted fair queuing for paid tiers.
- Separate queues for bulk vs interactive jobs.

> [!real] One customer's 100k-image import delayed every other customer's thumbnails by hours.

#### Senior follow-up
**"Implementation?"** Redis list per tenant + a dispatcher, Kafka partitions keyed by tenant, or SQS FIFO message group IDs.

#### Practice task
8 workers busy on tenant A, B sends 1 job, jobs take ≤ 10 s. FIFO vs fair?

> [!check] FIFO: B waits behind thousands. Fair: B starts within about 10 s.

### Monolith vs microservices — when should you split? {mid, hot, id=1o3k8t}
**Short answer:** Split when there's **real evidence**: teams blocked on each other, very different scaling needs, or fault isolation. Start with a **modular monolith**. Microservices add network failures, distributed data and ops cost.

> [!remember] Don't build **five separate houses** for a family of four. Start with **one house with good rooms** (modules). Move out when someone truly needs their own place.

#### How it works
- Signals to split: independent deploy cadence, clear bounded context, separate data, a team per service.
- Anti-signal: services that always change together = a distributed monolith.

> [!real] Amazon Prime Video moved one monitoring workload from microservices back to a monolith and cut costs by 90%.

#### Senior follow-up
**"How to split safely?"** Strangler fig: route one capability at a time to the new service behind a facade.

#### Practice task
Pricing and checkout change together and share a transaction. Split?

> [!check] Not yet. Improve the module boundary first.

### Payment succeeded but inventory timed out. How do services stay consistent (Saga)? {senior, id=1wd5xp}
**Short answer:** A **saga**: a sequence of local transactions, each with a **compensation** (undo). Persist workflow state, use **operation IDs**, resolve "unknown" by looking up, and compensate (refund) if a step fails for good.

> [!remember] Booking a **trip**: flight booked, hotel failed → **cancel the flight**. There's no magic "book everything atomically" button.

#### How it works
- **Orchestration**: a coordinator (Temporal, Step Functions) drives the steps.
- **Choreography**: services react to each other's events.
- Timeout = unknown → query the reservation by ID **before** retrying or refunding.

> [!real] E-commerce order flows (pay → reserve → ship) at Uber, Netflix and Airbnb run on Temporal/Cadence.

#### Senior follow-up
**"Why not 2PC?"** Two-phase commit blocks on coordinator failure and few modern services or brokers support it.

#### Practice task
Inventory timed out and may have reserved. What comes first?

> [!check] Look up (or idempotently replay) the reservation by its ID.

### Queue vs log (RabbitMQ/SQS vs Kafka)? {mid, hot, id=m1bfu5}
**Short answer:** **Queue**: a message is **taken by one worker and deleted** (task distribution). **Log**: messages are **kept**, and each consumer group keeps its own **offset**, so many teams can read and **replay**.

> [!remember] A queue is a **to-do list**: once someone does a task, it's crossed off. A log is a **newspaper archive**: every team reads at its own pace and can **re-read old issues**.

#### How it works
- Kafka: partitions (ordering per key), retention (days or forever), consumer groups.
- SQS/RabbitMQ: ack, visibility timeout, DLQ.
- Both: at-least-once, so consumers must be idempotent.

> [!real] Order events in Kafka feed fraud, analytics, search indexing and email independently.

#### Senior follow-up
**"Ordering?"** Only within a partition. Key by order ID to keep one order's events in sequence.

#### Practice task
Analytics rewinds a day. Does fulfillment re-ship?

> [!check] No. Separate offsets, plus fulfillment is idempotent.

### Explain the CAP theorem with a real example. {mid, id=ymrqe5}
**Short answer:** During a **network partition**, a distributed system must choose: **Consistency** (refuse requests it can't confirm) or **Availability** (accept and maybe conflict). For a seat, choose **C**: one region owns it, the other can't sell it.

> [!remember] Two ticket booths **lose phone contact**. Either they **stop selling the last seat** (consistent), or **both sell it** and someone is disappointed later (available).

#### How it works
- CP: banking, inventory, seat booking.
- AP: likes, view counts, shopping-cart adds (merge later).
- PACELC: even without partitions you trade **latency vs consistency**.

> [!real] DynamoDB (configurable), Cassandra (AP, tunable), Spanner (CP, using TrueTime).

#### Senior follow-up
**"CAP isn't binary."** Per operation: strong for payments, eventual for feeds.

#### Practice task
Region A owns seat 8 and B can't reach A. Who can sell?

> [!check] Only A. B can take a waitlist entry, with no promise.

### Load balancing algorithms — why did round robin overload one server? {basic, id=1wb18x}
**Short answer:** Round robin spreads **new connections evenly** but ignores **how long they last**. With long-lived connections (WebSockets), use **least connections** (or weighted, or consistent hashing for affinity).

> [!remember] Round robin = **seating guests in turn at tables**, even if one table's guests **never leave**. Least connections = **seat them at the emptiest table**.

#### How it works
- L4 (TCP) vs L7 (HTTP: routes by path or header).
- Health checks remove bad nodes.
- Deploys: drain, then clients reconnect with jittered backoff.

> [!real] Chat servers with WebSockets: after a deploy, all clients reconnected to the first new pod.

#### Senior follow-up
**"Consistent hashing?"** Keeps the same key on the same node, and adding a node moves only ~1/N of the keys (caches, sharding).

#### Practice task
A has 90 sessions, B has 10. Least connections picks?

> [!check] B.

## Design Problems

### Design a URL shortener. How do edits propagate with heavy caching? {mid, hot, id=1oh75m}
**Short answer:** Short code → long URL in a key-value store. **Cache hot codes** (Redis + CDN). Use **302** redirects with a short `Cache-Control` if links are editable (**301** gets cached by browsers essentially forever). Invalidate on edit.

> [!remember] A **signpost**: if you **carve it in stone (301)**, you can't change it. If you **chalk it (302 + short TTL)**, you can.

#### How it works
- Code generation: base62 of an ID counter (no collisions) or random + uniqueness check.
- Reads ≫ writes, so cache heavily. Analytics through an async queue.
- Scale: 100M links × 500 bytes ≈ 50 GB, which fits one DB plus a cache.

> [!real] Bitly-style services use 301 for SEO only when the destination never changes.

#### Senior follow-up
**"Abuse?"** Malware/phishing scanning, rate limits per user, and preview pages.

#### Practice task
Edits must apply within 1 minute. What breaks it even if the server cache clears?

> [!check] Browser or CDN caching a long-lived redirect. Every layer needs a ≤ 60 s TTL.

### Design a notification system. How do you avoid duplicates after a lost acknowledgement? {senior, hot, id=14dz5w}
**Short answer:** Event → notification service → **per (recipient, channel, event) delivery record** → channel workers (email/SMS/push) using **provider idempotency keys**. Retries reuse the same key. If the provider has none, decide: risk a duplicate or risk a miss.

> [!remember] Sending a **registered parcel**: the **tracking number** (delivery key) lets you ask "did it arrive?" instead of sending another one.

#### How it works
- Respect user preferences, quiet hours, rate limits.
- Priority queues (OTP ≫ marketing).
- Track status: queued → sent → delivered → opened, plus a DLQ.

> [!real] OTP SMS sent twice cost money. Marketing pushes sent twice annoy users into uninstalling.

#### Senior follow-up
**"Fan-out to 10M users?"** Batch per channel, use provider bulk APIs, and spread the send over time.

#### Practice task
Keys for one order update via email and push. What changes on retry?

> [!check] The keys differ by channel. A retry reuses the same channel's key.

### Reservation expired at minute 10, payment arrived at minute 11. What now? {senior, hot, id=1s3fiu}
**Short answer:** Treat **reservation** and **payment** as separate states. On late payment, **try to re-reserve atomically**. If stock is gone, mark the order unfulfillable and issue **one idempotent refund**, then notify the customer.

> [!remember] A restaurant holds your table for 10 minutes. You arrive at 11 and someone's sitting there. They **don't throw them out**. They **seat you elsewhere or apologise and refund your deposit**.

#### How it works
- Reservation: `expires_at` + a sweeper that releases expired holds.
- Payment success webhook → check the reservation → reserve again or refund.
- Ideally, the payment window is shorter than the hold, or the hold is extended when payment starts.

> [!real] Ticketing and flash sales: "Payment received but tickets released" tickets are common.

#### Senior follow-up
**"Prevent it?"** Extend the hold when the customer enters the payment page. Cap payment-session lifetime below the hold.

#### Practice task
The last item sold at minute 10 and the late payment captured. Outcomes?

> [!check] The new buyer keeps it. The late order is unfulfillable, with one refund tracked to completion.

### Design a distributed rate limiter (burst 20, sustain 5/s). {senior, id=uiujdc}
**Short answer:** A **token bucket** per partner: capacity **20**, refill **5/s**. Store it in **Redis** and run refill + consume **atomically** (a Lua script). Decide fail-open vs fail-closed if Redis is down.

> [!remember] A **jar holding 20 tokens** that refills **5 per second**. Each request takes a token. Empty jar = wait.

#### How it works
```text
tokens = min(20, tokens + (now - last) * 5); if tokens >= 1: tokens -= 1 → allow else 429
```
- Alternatives: fixed window (bursty at edges), sliding window log/counter, leaky bucket (smooth output).
- Return `429` + `Retry-After` and `RateLimit-*` headers.

> [!real] Stripe, GitHub and AWS API Gateway all use token-bucket-style limits.

#### Senior follow-up
**"Redis latency on every call?"** A local token cache per replica with a periodic sync (approximate but fast), or limit at the edge (Envoy, Kong).

#### Practice task
Full bucket, 25 calls at once, then 2 s idle. Results?

> [!check] 20 allowed, 5 limited, then 10 tokens back after 2 s.

### Design chat message delivery. How do you avoid duplicate messages on reconnect? {senior, id=1myxj7}
**Short answer:** The client generates a **message ID (UUID)** → the server **dedupes** it (unique per conversation) and assigns a **sequence number** → the client reconnects with **last seen sequence** → merges by message ID.

> [!remember] Each letter has a **unique stamp** written by the sender. The post office **ignores a second letter with the same stamp**, and numbers each letter so you know if you missed one.

#### How it works
- WebSocket for live messages, REST for history (`?after=seq`).
- Delivery states: sent ✓, delivered ✓✓, read (blue).
- Ordering: a sequence per conversation (one writer per conversation shard).

> [!real] WhatsApp, Slack and Messenger all use client-generated IDs + server sequences.

#### Senior follow-up
**"Group chats with 100k members?"** Fan-out on read (pull) instead of fan-out on write (push to every inbox).

#### Practice task
The same client ID is sent twice, then a live copy arrives after the history fetch. Bubbles?

> [!check] One message, one sequence number, one bubble.
