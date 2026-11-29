---
id: nodejs
title: Node.js
short: Node.js
color: #3c9a3f
blurb: Event loop, async patterns, streams, scaling and production debugging — explained with one picture each.
---

## Cheatsheet
- **One chef, many orders:** Node has one JavaScript thread. Waiting is free, cooking (CPU work) blocks everyone.
- **Timers are "not before", never "exactly at".**
- **`nextTick` cuts the queue; `setImmediate` goes to the back.**
- **Streams = a hose, not a bucket.** Respect backpressure (`write()` → false means pause).
- **Replicas × pool size ≤ database connection limit.**
- **Uncaught exception = crash on purpose and restart clean.**

## Core & Event Loop

### How can a single Node.js process serve another request while one waits on the database? {basic, hot, id=15zzqb}
**Key terms**
- **Event loop:** the mechanism that lets Node run one JavaScript thread while handling many operations. It repeatedly takes the next ready callback from its queues and runs it to completion.
- **Non-blocking I/O:** starting an operation (network, disk) and continuing other work. The OS reports back when it's done.
- **Connection pool:** a fixed set of open database connections that requests borrow and return.

**Answer:** Waiting for I/O doesn't use the JavaScript thread. While the database works, the event loop runs other callbacks.

> [!remember] A waiter takes your order to the kitchen and serves other tables while it cooks. They don't stand at the kitchen door. The kitchen here is the database, and **the waiter is your one JS thread.**

#### How it works
- `await db.query()` hands the socket to the OS and returns control to the event loop.
- When the reply arrives, the callback is queued and runs on the same thread.
- The concurrency limit becomes **the connection pool**, not Node.

> [!real] An API with a pool of 10 connections and 80 ms queries handles roughly 10 / 0.08 = 125 queries per second. Request 11 waits for a connection, not for Node.

#### Senior follow-up
**"So is Node single-threaded?"** JavaScript runs on one thread. libuv uses OS async I/O plus a small thread pool (default 4) for file system, DNS lookup, crypto and zlib.

#### Practice task
Two requests each wait 80 ms on the database. Draw the timeline with a pool of 2 connections, then with a pool of 1.

> [!check] Pool 2: both finish around 80 ms. Pool 1: the second waits for the connection and finishes around 160 ms, even though Node accepted it immediately.

### Why did a 10 ms `setTimeout` fire after 90 ms? {mid, hot, id=dbq888}
**Key terms**
- **`setTimeout(fn, ms)`:** schedules `fn` to run **no earlier than** `ms` milliseconds from now. It's a minimum delay, not an exact one.
- **Blocking the event loop:** running synchronous code long enough that no other callback (timers, requests) can run meanwhile.
- **Event-loop delay (lag):** how late callbacks start compared with when they were ready.

**Answer:** A timer means "run **no earlier than** 10 ms". If synchronous code holds the thread for 80 ms, the timer waits for it.

> [!remember] A bus timetable says 10:10. If the road is blocked by a parade (your 80 ms loop), the bus still arrives late. The timetable only promises it won't leave **before** 10:10.

#### How it works
- The event loop checks timers only between callbacks.
- A long callback (JSON.parse of 50 MB, a sync crypto call, a big loop) blocks every timer, request and health check.
- Measure it with **event-loop delay** (`perf_hooks.monitorEventLoopDelay`).

> [!real] Health checks time out in Kubernetes during a big report, so the pod is restarted. The cause was a 2-second synchronous CSV build, not the network.

#### Senior follow-up
**"What do you alert on?"** Event-loop delay p99 (for example over 100 ms), next to CPU. High delay with low CPU usually means a synchronous call. High delay with high CPU means real compute that needs a worker.

#### Practice task
Schedule a 10 ms timer, then run 80 ms of synchronous work in the same callback. When does the timer fire?

> [!check] At about 80 ms or slightly later. The timer became eligible at 10 ms but could only run once the thread was free.

### Why does recursive `process.nextTick` stall health checks? {mid, hot, id=1jjis1}
**Key terms**
- **`process.nextTick`:** queues a callback to run **immediately after the current operation**, before the event loop continues to I/O.
- **`setImmediate`:** queues a callback for the event loop's **check phase**, after pending I/O has been processed.
- **Starvation:** one kind of work keeps getting priority, so another kind (here, I/O) never runs.

**Answer:** Node empties the whole `nextTick` queue before touching I/O. If a task keeps adding to that queue, I/O never gets a turn.

> [!remember] `nextTick` lets you **cut the line**. A person who keeps cutting back in front means the line never moves. `setImmediate` sends them to **the back of the line**.

#### How it works
- Order after each callback: `nextTick` queue → promise microtasks → the next event-loop phase.
- Use `setImmediate` (or chunking) for long batch work so I/O can run between chunks.

> [!real] A batch importer processes 100 rows per chunk and yields with `setImmediate`. The total time rises slightly, while API p99 stays flat.

#### Senior follow-up
**"Are promises safer?"** No. A recursive `.then` chain starves I/O the same way. Microtasks drain completely too.

#### Practice task
Split 10,000 records into chunks of 100. Where do you yield and what two numbers do you track while tuning the chunk size?

> [!check] Yield with `setImmediate` after each chunk. Track health-check or API p99 and the total batch duration.

### Logins slow down file reads, but a plain ping stays fast. Why? {mid, hot, id=dtqzca}
**Key terms**
- **libuv:** the C library under Node that provides the event loop and async I/O.
- **libuv thread pool:** a small pool of background threads (4 by default, set with `UV_THREADPOOL_SIZE`) used for work the OS can't do asynchronously: file system calls, `dns.lookup`, `crypto.pbkdf2/scrypt`, `zlib`.

**Answer:** Async `bcrypt`/`crypto.pbkdf2` and `fs` share libuv's **thread pool (4 threads by default)**. Password hashing fills it, so file reads queue behind it.

> [!remember] Four checkout counters serve both "returns" (slow hashing) and "quick buys" (file reads). A rush of returns makes quick buyers wait. The door greeter (the event loop) still says hello instantly, so pings stay fast.

#### How it works
- Thread pool: `fs`, `dns.lookup`, `crypto` (pbkdf2, scrypt), `zlib`.
- Network sockets do **not** use it.
- Tune it with `UV_THREADPOOL_SIZE`, set before startup. Bigger only helps if CPU cores are free.

> [!real] A login storm after a marketing email slowed image uploads in the same service. Moving hashing to its own service fixed both.

#### Senior follow-up
**"Would you just raise UV_THREADPOOL_SIZE to 64?"** Not blindly. On 4 cores, 64 hash threads still compete for CPU. Measure queue wait, then size it to the cores or isolate the work.

#### Practice task
Fire a burst of password checks. Compare a ping route and a small file-read route. Which result points to pool contention?

> [!check] File-read latency rises with hash latency while ping and event-loop delay stay normal.

### When would you move work to a worker thread? {senior, hot, id=cayy6y}
**Key terms**
- **Worker thread:** a separate JavaScript thread in the same process (`worker_threads` module), with its own event loop and memory, communicating by messages.
- **CPU-bound work:** work limited by processor speed (parsing, hashing, image processing) rather than by waiting for I/O.

**Answer:** When a profile proves CPU-heavy JavaScript (parsing, image or PDF work, encryption) is blocking the event loop and hurting other routes.

> [!remember] The receptionist shouldn't also do the accounting. Hire an accountant (worker) for the heavy sums so the front desk stays responsive.

#### How it works
- Evidence first: event-loop delay plus a CPU profile (`--cpu-prof`, clinic.js).
- Use a **bounded pool** (for example Piscina). Don't spawn a thread per request.
- Cost: data is copied between threads. Large payloads can cost more than they save. Transfer `ArrayBuffer`s when you can.

> [!real] A 30 MB JSON import doubled latency on all routes. Moving parse plus validation to 2 workers brought ping p99 back to baseline.

#### Senior follow-up
**"Worker thread or child process?"** Worker threads suit JS CPU work with shared memory. Child processes suit running an external binary or isolating crash-prone code.

#### Practice task
Define what "success" means before and after moving parsing to a worker.

> [!check] Ping p99 recovers under the same import load, and import throughput stays within the CPU and memory budget.

### ESM vs CommonJS: why does `import` work locally but fail on the build server? {basic, id=1fatb9}
**Definitions**
- **CommonJS (CJS):** Node's original module system. Files load synchronously with `require()` and export with `module.exports`.
- **ES Modules (ESM):** the JavaScript language standard. Files use `import`/`export`, are loaded asynchronously, and support top-level `await`.
- **Key difference:** CJS is resolved at runtime and is synchronous. ESM is parsed statically before the code runs. Node picks the format per file from the extension (`.mjs`/`.cjs`) or the nearest `package.json` `"type"` field.

**Answer:** The build server decided the file was CommonJS. Usually the Node version differs, or the build output is missing the `package.json` that says `"type": "module"`.

> [!remember] Two people read the same letter in different languages. Node checks the "language label" on the envelope (`package.json` type or the extension) before reading.

#### How it works
- `"type": "module"` makes `.js` files ESM. Without it, `.js` is CommonJS.
- `.mjs` is always ESM and `.cjs` is always CommonJS.
- ESM can `import` CJS. CJS needs `await import()` or `require(esm)` on newer Node versions.

> [!real] A Docker build copied only `dist/`, leaving `package.json` behind, so `import` threw `SyntaxError: Cannot use import statement outside a module`.

#### Senior follow-up
**"How do you prevent it?"** Pin the Node version (`.nvmrc`/`engines`), use explicit extensions, and run the built artifact in CI the same way production does.

#### Practice task
You copy `worker.mjs` and `old.cjs` to a folder with no `package.json`. What format is each?

> [!check] `worker.mjs` is ESM and `old.cjs` is CommonJS. The extension decides, so they keep working.

## Async Patterns

### A route returns "sent" before the email is actually sent. What's wrong? {basic, hot, id=qxq30s}
**Key terms**
- **Floating promise ("fire and forget"):** a promise that is started but never awaited or handled, so its result and errors are ignored.
- **Unhandled rejection:** a rejected promise with no `.catch`. Since Node 15 it crashes the process by default.
- **202 Accepted:** an HTTP status meaning "request received and queued, not finished yet".

**Answer:** The promise was never awaited ("fire and forget"). Either `await` it and report the failure, or durably queue it and reply **"accepted"** instead of "sent".

> [!remember] Saying "your parcel is delivered" when you've only handed it to the courier. Be honest: **delivered** (await) or **dispatched** (queued).

#### How it works
- An un-awaited rejection becomes an `unhandledRejection` and can crash the process on Node 15+.
- Slow or flaky work belongs in a queue (BullMQ, SQS) with retries. The API returns 202.

> [!real] Checkout awaits the payment. The receipt email goes to a queue, so an outage at the email provider never blocks a sale.

#### Senior follow-up
**"What if the process crashes right after queuing?"** Write the job in the same DB transaction as the order (the outbox pattern), so it can't be lost.

#### Practice task
The email sender rejects. What does the client see under each contract?

> [!check] Synchronous: an error response. Queued: success after the durable enqueue, with the failure recorded and retried later.

### `Promise.all` vs `Promise.allSettled` — when do you use each? {mid, hot, id=1pjpg3}
**Definitions**
- **`Promise.all`:** takes several promises and resolves with an array of all results. It **rejects as soon as any one rejects**.
- **`Promise.allSettled`:** waits for **every** promise to finish and returns each outcome as `{status: 'fulfilled', value}` or `{status: 'rejected', reason}`. It never rejects.
- **Key difference:** `all` is all-or-nothing and fails fast. `allSettled` reports partial success.

**Answer:** Use `all` when every result is required. Use `allSettled` when each part is useful on its own, such as dashboard widgets.

> [!remember] `all` is a group trip: one person sick and the trip is cancelled. `allSettled` is a buffet: if the soup ran out, you still eat the rest.

#### How it works
- `all` rejects on the first failure. The other operations keep running, but nobody uses their results.
- `allSettled` returns `{status, value | reason}` for each item.
- `race` takes the first to settle. `any` takes the first success.

> [!real] A dashboard loads prices, reviews and stock. Reviews fail, so that widget shows "Unavailable — retry" and the rest render.

#### Senior follow-up
**"How do you add a timeout?"** Use `AbortSignal.timeout(ms)` passed to `fetch`, so the request is actually cancelled rather than just ignored.

#### Practice task
Prices succeed, reviews reject, stock succeeds. Describe the three widget states.

> [!check] Prices and stock show data. Reviews shows an error state with a retry button for reviews only.

### Send 10,000 emails when the provider allows only 20 at a time. How? {senior, hot, id=la5s3k}
**Key terms**
- **Concurrency limit:** the maximum number of operations **in progress at the same time**.
- **Rate limit:** the maximum number of operations **started per time window** (e.g. 100 per second).
- **Token bucket:** a rate-limiting algorithm where requests spend tokens that refill at a fixed rate.

**Answer:** Use a **worker pool of 20** pulling from a shared queue (concurrency limit). If there is also a requests-per-second quota, add a rate limiter. They are different limits.

> [!remember] A bank with 20 counters: the next person goes up only when a counter frees. "Max 100 customers per second" is a separate turnstile at the door.

#### How it works
- Concurrency: `p-limit(20)` or 20 async workers looping on a queue.
- Rate: token bucket (for example 100/s).
- Never use `Promise.all(10000 items)`. It fires everything at once.

> [!real] Sending SES or SendGrid campaigns via BullMQ with `concurrency: 20` and a `limiter: { max: 100, duration: 1000 }`.

#### Senior follow-up
**"What about retries?"** Retry only on 429/5xx with exponential backoff and jitter. Use an idempotency key so a retried send isn't duplicated.

#### Practice task
Each send takes 50 ms with 20 busy workers. What's the throughput? Does a 100/s quota hold?

> [!check] About 400/s, which breaks a 100/s quota. You need a rate limiter on top.

### Is EventEmitter safe for "order paid → send invoice"? {basic, id=jpq2nz}
**Key terms**
- **EventEmitter:** Node's in-process publish/subscribe class. `emit()` synchronously calls the listeners registered **in the same process**. Nothing is stored.
- **Transactional outbox:** a pattern where an event is saved as a row in an `outbox` table **in the same database transaction** as the business change, then published by a separate worker.
- **At-least-once delivery:** a message may be delivered more than once but is never lost, so consumers must be idempotent.

**Answer:** No. EventEmitter is in-memory and synchronous to listeners in **this process**. If the process restarts, the event is gone. Use an **outbox table** plus a worker.

> [!remember] EventEmitter is shouting across the office. If nobody's there, the message is lost. An outbox is **writing it in the logbook**.

#### How it works
- Save the payment and an `outbox` row in **one transaction**.
- A worker reads unsent rows, delivers them, and marks them sent.
- Delivery is at-least-once, so the consumer must be idempotent.

> [!real] Most payment teams use outbox + Kafka/SQS, so invoices are never skipped during deploys.

#### Senior follow-up
**"Exactly-once?"** It doesn't really exist over a network. Aim for at-least-once delivery plus idempotent processing (a unique invoice key).

#### Practice task
The process crashes right after the payment commits. What does the restarted worker read?

> [!check] The committed outbox row. It sends the invoice once thanks to a stable idempotency key.

## Streams & Buffers

### How do you serve a 4 GB file from a container with 512 MB RAM? {mid, hot, id=1y5ade}
**Key terms**
- **Stream:** an interface for processing data **piece by piece (chunks)** as it arrives, instead of loading it all into memory.
- **`stream.pipeline()`:** connects streams, forwards errors, handles backpressure, and cleans up all streams on failure or disconnect.

**Answer:** Stream it. Use `pipeline(fs.createReadStream(file), res)`. Memory stays at a few chunk-sized buffers (about 64 KB each), not the whole file.

> [!remember] Water through a **hose**, not carried in a **bucket**. You never need a bucket as big as the lake.

#### How it works
- `pipeline` wires the streams, handles backpressure, and **destroys everything on error or client disconnect**.
- `readFile` + `res.send` loads all 4 GB and gets killed for out-of-memory.

> [!real] CSV exports from a DB cursor are streamed through a transform to the response, so memory stays flat with 50 concurrent downloads.

#### Senior follow-up
**"Better still?"** For big static files, generate a **signed S3 URL** so the bytes never pass through Node at all.

#### Practice task
Compare one fast and one slow downloader. What two metrics do you watch?

> [!check] Duration grows for the slow client, while memory per download stays bounded.

### `socket.write()` returned `false`. Should you resend the chunk? {senior, id=1che3t}
**Key terms**
- **Backpressure:** a slow consumer signalling a fast producer to **slow down**, so buffered data doesn't grow without limit.
- **`highWaterMark`:** the buffer size threshold of a stream. When it's exceeded, `write()` returns `false`.
- **`'drain'` event:** emitted when the buffer has emptied enough to accept more writes.

**Answer:** No. The chunk **was accepted**. `false` means "my buffer is full, stop for now". Wait for the `'drain'` event, then continue with the **next** chunk.

> [!remember] A waiter says "tray's full, hold on". They took your plate. Don't hand it over again. Wait until they say "ready" (drain).

#### How it works
- `highWaterMark` is the buffer threshold.
- Ignoring `false` makes memory grow without limit (a slow client drives memory up).
- `pipeline()` handles this for you.

> [!real] A WebSocket broadcaster ignored backpressure. One slow mobile client made the server reach several GB of RAM.

#### Senior follow-up
**"What if the client never drains?"** Set a timeout or maximum buffered size and disconnect slow consumers.

#### Practice task
A and B are written, and B returned false. What's the next chunk after `drain`?

> [!check] C. Resending B duplicates data.

### Why does "café" sometimes become "caf�" in an upload? {basic, id=4zb0a7}
**Key terms**
- **Buffer:** Node's type for raw binary data (bytes).
- **UTF-8:** a variable-length text encoding. ASCII characters take 1 byte, and characters like "é" take 2 or more.
- **`StringDecoder`:** decodes bytes to text while holding back incomplete multi-byte characters until the rest arrives.

**Answer:** "é" is 2 bytes in UTF-8. If a chunk boundary splits those bytes and you decode each chunk separately, you get a broken character.

> [!remember] Tearing a word across two pages and reading each page alone: "ca-" "-fé" makes no sense. Read the whole word first.

#### How it works
- Use `StringDecoder` or `stream.setEncoding('utf8')`, which hold incomplete bytes until the next chunk.
- Or collect the Buffers and `Buffer.concat` them before decoding.

> [!real] CSV imports of names with accents (José, Zoë) were corrupted at random rows, only when files were large.

#### Senior follow-up
**"Binary files?"** Never decode them to strings. Keep Buffers all the way through.

#### Practice task
The 2 bytes of "é" arrive in separate chunks. What does a streaming decoder output?

> [!check] Nothing for the first byte, then "é" when the second byte arrives. Call `.end()` to flush at the end.

## Scaling & Processes

### Worker threads vs child processes vs cluster — which for what? {senior, hot, id=auqll1}
**Definitions**
- **Worker thread:** a separate JavaScript thread inside the same Node process, with its own event loop. It can share memory through `SharedArrayBuffer`.
- **Child process:** a completely separate OS process (`spawn`, `execFile`, `fork`) with its own memory. It talks to the parent through pipes or IPC.
- **Cluster:** several copies of the same Node server process sharing one port, used to use all CPU cores for incoming requests (in production this is often PM2 or container replicas).
- **Key difference:** threads are for CPU-heavy JS work, child processes are for running other programs or isolating risky code, and cluster/replicas are for scaling request handling.

> [!remember] Workers are **colleagues in your office** (shared building, fast to talk). A child process is **an outside contractor** (separate, isolated). Cluster is **opening more branches**.

#### How it works
- Use a bounded pool. Total threads should not exceed the CPU cores.
- Child process: always set a timeout, an output size limit, and never pass user input to a shell.

> [!real] A PDF service: layout in a 2-thread Piscina pool, and the `wkhtmltopdf` binary via `execFile` with a 30 s timeout.

#### Senior follow-up
**"Why is 8 render workers on 2 cores slower?"** CPU contention. Checkout requests now fight PDF threads for the same cores.

#### Practice task
On 2 cores, why could 8 workers make checkout slower?

> [!check] They compete for CPU. Compare checkout latency and render backlog with a smaller cap.

### Adding more Node replicas made the database slower. Why? {senior, hot, id=bp4nk6}
**Key terms**
- **Connection pool:** each app process keeps its own set of open DB connections.
- **`max_connections`:** the database server's limit on simultaneous connections. Each connection also uses server memory.
- **Connection pooler (PgBouncer, RDS Proxy):** a proxy that lets many app connections share fewer real database connections.

**Answer:** Each replica opens its own connection pool. **Replicas × pool size** went over what the DB can handle, causing connection exhaustion and contention.

> [!remember] Each new shop branch gets 10 delivery vans, but the warehouse has only 100 loading bays. Open 12 branches and the vans block each other.

#### How it works
- Budget = DB max connections − reserved (admin, migrations, other services).
- Per-replica pool = budget ÷ max replicas (include rollout surge).
- Use PgBouncer/RDS Proxy when replicas autoscale.

> [!real] Autoscaling to 30 pods with `pool: 20` meant 600 connections against Postgres `max_connections=200`, giving "too many clients" errors at peak.

#### Senior follow-up
**"Bigger pool = faster?"** No. Past the DB's CPU core count, more concurrent queries mostly add lock and context-switch overhead.

#### Practice task
The DB allows 100, with 20 reserved. With 8 replicas, how many connections per replica?

> [!check] At most 10, and fewer if you must allow extra pods during a rolling deploy.

### How do you shut down gracefully during a deploy? {senior, id=qc7e9n}
**Key terms**
- **Graceful shutdown:** stopping a process by refusing new work and letting in-flight work finish before exiting.
- **SIGTERM:** the signal asking a process to terminate politely. **SIGKILL** kills it immediately and can't be caught.
- **Readiness probe:** a health check that tells the load balancer whether an instance should receive traffic.

**Answer:** On `SIGTERM`: mark the instance unready, stop accepting new connections, finish in-flight requests within a deadline, then close the DB and queues and exit.

> [!remember] Closing a restaurant: lock the door to new guests, let seated ones finish eating, **then** turn off the kitchen.

#### How it works
```js
process.on('SIGTERM', () => {
  ready = false;                 // readiness probe now fails
  server.close(async () => {     // waits for open requests
    await db.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 25_000).unref(); // hard deadline
});
```

> [!real] In Kubernetes, `terminationGracePeriodSeconds` must be longer than your drain deadline, or the pod gets SIGKILLed mid-request.

#### Senior follow-up
**"Long uploads?"** Use resumable uploads (S3 multipart/tus) so a cut upload continues from the last part.

#### Practice task
The deadline is 15 s. One upload has 3 s left, another 30 s. What happens?

> [!check] The 3 s one finishes. The 30 s one is cut and must resume from a saved offset or retry cleanly.

## Express & APIs

### Why is `req.body` empty in my Express route? {basic, hot, id=12ih3g}
**Key terms**
- **Middleware:** a function that runs during the request/response cycle, `(req, res, next)`. Express runs middleware **in the order it was registered**.
- **Body parser (`express.json()`):** middleware that reads the raw request body and puts the parsed JSON on `req.body`.

**Answer:** Middleware runs **in registration order**. If `express.json()` is registered after the route, or the client didn't send `Content-Type: application/json`, the body is never parsed.

> [!remember] An airport line: security (the parser) must come **before** the gate (the route). Skip security and the bag is never opened.

#### How it works
- `app.use(express.json())` goes before the routes.
- **Exception:** webhook signature checks need the **raw** body, so mount `express.raw()` on that route **before** the global JSON parser.

> [!real] Stripe webhooks fail signature verification because `express.json()` already parsed and re-serialised the body.

#### Senior follow-up
**"Limits?"** Set `express.json({ limit: '1mb' })` to stop huge-payload attacks.

#### Practice task
Order these: the webhook route, the JSON parser, a normal route.

> [!check] Webhook (with raw parser) → JSON parser → normal routes.

### How do you handle errors in async Express routes? {mid, hot, id=1521in}
**Key terms**
- **Error-handling middleware:** Express middleware with **four arguments** `(err, req, res, next)`, registered after routes. It receives errors passed to `next(err)`.
- **Express 5 promise support:** if a route handler returns a rejected promise, Express 5 forwards it to the error middleware automatically. Express 4 doesn't.

**Answer:** **Express 5** forwards rejected promises to the error middleware automatically. In **Express 4**, catch the error and call `next(err)` (or use a wrapper or `express-async-errors`).

> [!remember] In Express 4, a thrown error from an async route is a ball thrown over the fence. Nobody catches it unless you hand it to `next()`.

#### How it works
```js
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  log.error(err);
  res.status(err.status ?? 500).json({ error: 'Something went wrong' });
});
```
- Register the error middleware **last**, with all 4 arguments.
- Never leak stack traces to the client.

> [!real] Without this, a failed DB call in Express 4 left requests hanging until the load balancer's 60 s timeout.

#### Senior follow-up
**"Expected vs unexpected errors?"** Throw typed errors (`NotFoundError` → 404). Unknown errors become 500 and get logged with a request ID.

#### Practice task
The DB rejects. Name two assertions for the test.

> [!check] Exactly one response with the right status, and no stack trace in the body.

### A user has a valid JWT, but their account was disabled. What happens? {mid, hot, id=1738hf}
**Key terms**
- **JWT (JSON Web Token):** a signed token containing claims (user ID, expiry). The server verifies the **signature** without a database lookup, so the token is self-contained.
- **Access token / refresh token:** a short-lived token used on each request, and a longer-lived token used only to get new access tokens.
- **Revocation:** invalidating a token before it expires (needs a server-side check).

**Answer:** A JWT stays valid until it expires. The server doesn't "ask" anyone. For instant lockout, keep access tokens short and **check account state or a revocation list** on sensitive actions.

> [!remember] A JWT is a **cinema ticket**. Once printed, it's valid until the show ends even if you were banned. A session is **the bouncer checking the list** every time.

#### How it works
- Short access token (5–15 min) + refresh token. Refresh is where you deny disabled users.
- Sensitive routes (payments, admin) re-check the DB or Redis status.

> [!real] Firing an employee: their refresh is blocked immediately, and the access token dies within 15 minutes at most.

#### Senior follow-up
**"Where to store JWTs in the browser?"** In an httpOnly, Secure, SameSite cookie. Avoid localStorage, because XSS can read it.

#### Practice task
The token lasts 15 min and the account is disabled at minute 2. What's the worst-case stale access?

> [!check] About 13 minutes, plus clock skew, unless you check account state.

### My rate limit is 100/min, but a client sent 300 across 3 replicas. Why? {mid, id=1ktq05}
**Key terms**
- **Rate limiting:** restricting how many requests a client may make in a time window.
- **Fixed window vs sliding window:** counting per fixed interval (e.g. per minute) vs over the last N seconds at any moment.
- **Distributed rate limit:** a limit enforced with a **shared counter** (e.g. Redis) so all replicas see the same count.

**Answer:** Each replica counted separately in memory. Use a **shared counter** (Redis with atomic `INCR` + expiry) or limit at the API gateway.

> [!remember] Three bouncers, each allowing 100 people, without talking. The club gets 300. They need **one shared clicker**.

#### How it works
- Redis: `INCR key` + `EXPIRE` (fixed window) or a Lua token bucket (smooth).
- Key by **API key or user ID** where possible. IP keys punish whole offices behind one NAT.

> [!real] Login brute-force protection is keyed by `username + IP` in Redis across all pods.

#### Senior follow-up
**"What should the response include?"** `429` + `Retry-After` and `RateLimit-*` headers.

#### Practice task
40 requests hit each of 3 replicas. How many pass with a shared limit of 100?

> [!check] 100 pass and 20 get 429.

### How do you secure "download invoice by ID"? {mid, hot, id=hsyzga}
**Key terms**
- **Authentication:** verifying **who** the caller is.
- **Authorization:** verifying what the caller is **allowed** to do or access.
- **IDOR (Insecure Direct Object Reference):** a vulnerability where changing an ID in a request (`/invoices/124`) gives access to someone else's record because ownership isn't checked. OWASP calls it Broken Object Level Authorization (BOLA).

**Answer:** Authenticate, then **fetch by ID and owner**: `WHERE id = ? AND account_id = ?`. Knowing an ID must never be enough. This is called IDOR (broken object-level authorization).

> [!remember] Having someone's **locker number** doesn't mean you can open it. The lock (owner check) must be your key.

#### How it works
- Scope every query by tenant or owner.
- Return 404 (not 403) for other people's records, so existence isn't leaked.
- Prefer non-guessable IDs (UUID), but **don't rely on them** for security.

> [!real] IDOR is #1 in the OWASP API Top 10. Many bug-bounty payouts come from changing `/invoices/123` to `/invoices/124`.

#### Senior follow-up
**"How do you prevent forgetting the check?"** Centralise it in a policy layer or repository that always scopes by tenant, and add tests for cross-account access.

#### Practice task
Write a test with accounts A and B and an invoice owned by B.

> [!check] A gets its own invoice. A requesting B's invoice gets 404 with no data.

## Debugging & Production

### Memory grows after every export. Is it a leak? {senior, hot, id=l7je53}
**Key terms**
- **Memory leak:** memory that is no longer needed but is **still referenced**, so the garbage collector can't free it.
- **Garbage collection (GC):** the runtime automatically freeing memory that nothing references any more.
- **Heap snapshot:** a dump of all objects in the JS heap and what references them (their *retainers*).
- **RSS (Resident Set Size):** the total memory the process occupies, including the heap and native memory such as Buffers.

**Answer:** Only if memory **after GC** keeps rising for the same workload. Take two heap snapshots and compare which objects are retained, and by what.

> [!remember] A leak is a sink that **doesn't drain**. Water rising while the tap runs is normal. Water still there after you close the tap is the leak.

#### How it works
- Common culprits: global caches without limits, event listeners never removed, a `Map` of requests never cleared, closures holding big objects.
- Use `--inspect` + Chrome DevTools heap snapshots → "Comparison" view → retainers.
- If RSS grows but the heap doesn't, look at **Buffers / native memory**.

> [!real] A `cache = {}` keyed by report ID with no expiry grew 30 MB per export until OOM. Replaced with an LRU (max 500 entries).

#### Senior follow-up
**"In production?"** Reproduce on one replica with `--heapsnapshot-signal=SIGUSR2`. Snapshots pause the process, so take it out of the load balancer first.

#### Practice task
After 3 identical batches, post-GC heap is 80 → 110 → 140 MB. What do you look for?

> [!check] Objects from finished batches still referenced by a cache, listener, or registry. Find the retainer path.

### After an uncaught exception, should the process keep running? {mid, id=h6q7t4}
**Key terms**
- **Uncaught exception:** an error that was thrown and never caught by any `try/catch`. It reaches `process.on('uncaughtException')` or crashes the process.
- **Process supervisor:** a system that restarts crashed processes (Kubernetes, systemd, PM2).

**Answer:** No. Log it, stop taking traffic, and **exit**. Let the supervisor (Kubernetes/PM2) start a clean process. Memory state may be corrupted.

> [!remember] If a pilot sees an unknown engine fault, they don't keep flying passengers. **Land, inspect, take off again.**

#### How it works
- `process.on('uncaughtException')` is only for logging and exiting.
- Run several replicas so one restart doesn't cause downtime.
- Expected errors (validation, 404) should be handled where they happen, never reach this point.

> [!real] Teams that "swallowed" uncaught exceptions saw half-open DB transactions and locked rows for hours.

#### Senior follow-up
**"How do retries stay safe after a crash?"** Use idempotency keys. A retry returns the already-committed order.

#### Practice task
A crash happens after the order commits, before the reply. What must exist for a safe retry?

> [!check] The order stored together with its request (idempotency) key, so the retry returns the same order.

### Both an HTTP route and a queue worker create orders. Where do business rules live? {mid, id=18l1as}
**Key terms**
- **Service layer / use case:** a module holding business logic, independent of how it's called (HTTP, queue, CLI).
- **Adapter (controller, job handler):** thin code that translates one transport's input and output to and from the service.
- **Hexagonal / clean architecture:** a design style where business logic sits in the centre and transports and databases plug in around it.

**Answer:** In **one service or use-case function** (for example `createOrder()`), with the transaction inside. The route and the worker are thin adapters that translate input and output.

> [!remember] Phone orders and walk-in orders go to the **same kitchen**. Only the front desk differs.

#### How it works
- Controller: parse HTTP → call `createOrder` → map the result to a status code.
- Worker: parse the message → call `createOrder` → ack, retry, or dead-letter.
- Rules (stock check, pricing) are tested once, at the service level.

> [!real] This is the "clean / hexagonal architecture" idea. It also lets you add a CLI or gRPC entry point later at no cost.

#### Senior follow-up
**"Where does validation go?"** Shape validation (types, required fields) at the adapter. Business validation (in stock? allowed?) in the service.

#### Practice task
An out-of-stock cart comes via both paths. What must be identical?

> [!check] No order created, no stock changed. Only the HTTP response or job result differs.
