---
id: nodejs
title: Node.js
short: Node.js
color: #3c9a3f
blurb: Diagnose a stalled event loop, stream a large export and drain in-flight requests during a rollout.
---

## Cheatsheet
- A waiting database call gives the event loop a turn. A long JavaScript callback holds it.
- When a writable stream signals backpressure, pause the producer.
- Multiply the per-process pool size by the number of live replicas.

## Core & Event Loop

### An API waits 80 ms for a database read. Why can one Node process serve another request meanwhile? {basic, hot, id=15zzqb}
**Waiting frees the JavaScript thread.** When the database client yields on network I/O, the event loop can run another handler. The query still occupies a database connection until it finishes.

#### Practice task
Sketch two requests that each wait 80 ms. Give them two free connections, then only one.

> [!check] With two connections the waits can overlap. With one, the second query waits for the connection even though Node can accept its request.

### A 10 ms timer fires after 90 ms. Where did the other 80 ms go? {mid, hot, id=dbq888}
**A timer sets the earliest eligible time.** If a request callback is still parsing a large document, the event loop must finish it before it can run the timer. Compare callback duration with event-loop delay. [Node.js event loop guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

#### Practice task
Schedule a 10 ms timer, then do 80 ms of synchronous work in the same callback. Predict the earliest firing time.

> [!check] Roughly 80 ms after scheduling, plus any further scheduling delay. The timer was already eligible when the callback returned.

### A batch processor recursively calls `process.nextTick`. Why do health checks stall? {mid, hot, id=1jjis1}
Node drains the next-tick queue before returning to ordinary I/O. A batch that keeps refilling it can monopolize the thread. Process a bounded chunk and schedule the next chunk with `setImmediate`.

#### Practice task
Split 10,000 cheap records into chunks of 100. Where would you yield, and what would you measure?

> [!check] Yield after each chunk with work remaining. Compare health-check p99 and total batch duration while tuning the chunk size.

### Logins slow down file reads, yet a plain HTTP ping stays fast. Which queue would you inspect? {mid, hot, id=dtqzca}
Asynchronous password hashing and filesystem work can share the **libuv worker pool**. A burst of hashes can queue reads while the event loop still handles sockets. Measure time waiting for those operations under login load.

#### Practice task
Compare a ping route and a tiny file-read route during a controlled burst of password checks. Which result supports pool contention?

> [!check] File-read latency rises alongside hash latency while ping and event-loop delay stay near baseline. Also check disk and CPU before changing pool size.

### A JSON import doubles latency on unrelated routes. What evidence would justify a worker thread? {senior, hot, id=cayy6y}
Measure event-loop delay during the import and take a CPU profile. If parsing dominates the main thread, cap the input size and move expensive parsing to a bounded worker pool. Copying a huge payload to workers has a cost too.

#### Practice task
Compare import throughput and ping p99 before and after moving parsing. What would count as a win?

> [!check] Ping p99 recovers under the same import load and the workers keep up within the CPU and memory budget.

### A command runs locally but rejects `import` on the build server. What would you compare? {basic, id=1fatb9}
Check the Node versions, the actual entry file and its nearest `package.json`. Use an explicit module format so the build and runtime agree. A copied output folder can lose its package metadata.

#### Practice task
Package an ES module entry as `worker.mjs` and a CommonJS helper as `old.cjs`. Identify the module format of each after copying them.

> [!check] The extensions preserve the two formats even without a surrounding package declaration. Check that the built imports still resolve.

## Async Patterns

### A receipt route returns success before the email operation settles. Where should its promise go? {basic, hot, id=qxq30s}
An async function only waits for operations it awaits or returns. If success promises delivery, await the sender and handle rejection. If success promises acceptance, durably enqueue the work and say so in the response.

#### Practice task
Stub the sender to reject after the handler starts. What should the client see under each contract?

> [!check] Synchronous delivery reports failure. An accepted job can return success after durable enqueue and record the later delivery failure for retry.

### One dashboard widget fails. How do you keep the other two useful? {mid, hot, id=1pjpg3}
Each widget can succeed independently, so use `Promise.allSettled` and render each outcome. For a screen requiring every result, `Promise.all` lets a failure reject the group. Already-started operations can still finish.

#### Practice task
Prices succeed, reviews reject and stock succeeds. Sketch the three states the dashboard renders.

> [!check] Prices and stock show data. Reviews show an unavailable state with a retry scoped to reviews.

### A mailing job has 10,000 recipients and the provider allows 20 in flight. How would you dispatch it? {senior, hot, id=la5s3k}
Give 20 workers one shared queue. Each claims another recipient only after its current request settles. A requests-per-second quota needs a separate rate limiter, because fast completions can still produce a burst.

#### Practice task
At 50 ms per send, estimate the throughput of 20 continuously busy workers. Would a quota of 100 sends per second hold?

> [!check] Roughly 400 sends per second before overhead. Limit starts over time to stay within 100.

### An order emits a `paid` event and then the process restarts. What happens to its invoice? {basic, id=jpq2nz}
An EventEmitter calls local listeners in the emitting process. It keeps no durable delivery record. For an invoice that must survive a restart, save an outbox entry alongside the payment and let a retryable worker deliver it.

#### Practice task
Draw a crash immediately after payment commit. Point to the record a restarted worker reads.

> [!check] The committed outbox row identifies the invoice to send. Give the send operation a stable key so replay does not bill or issue twice.

## Streams & Buffers

### An export serves a 4 GB file from a 512 MB container. How should the response be built? {mid, hot, id=1y5ade}
Stream bytes from the source into the response through `pipeline`. Bounded buffers keep memory tied to active transfers. Propagate disconnects upstream so an abandoned download releases its file or cursor.

#### Practice task
Run the export with a fast reader and a slow reader. Which two measurements would you compare?

> [!check] Time increases for the slow reader, while buffered memory should stay bounded for a fixed number of downloads.

### A socket's `write()` returns false. Should the producer resend the chunk? {senior, id=1che3t}
**The chunk was accepted.** False means the writable buffer has reached its threshold. Pause before producing another chunk and resume on `drain`, or let a stream pipeline handle backpressure.

#### Practice task
Chunks A and B are accepted, and B returns false. List the first chunk to send after drain.

> [!check] Send C. Resending B duplicates data, and continuing immediately lets buffered data grow.

### An uploaded café menu gains a broken character at a chunk boundary. Why? {basic, id=4zb0a7}
A Buffer contains bytes. A UTF-8 character can span two chunks, and decoding each independently can insert replacement characters. Use a streaming decoder or keep binary uploads as bytes throughout.

#### Practice task
Split the two UTF-8 bytes of é across buffers. Predict a streaming decoder's output when it receives both.

> [!check] It waits for the second byte and emits one é. Flush the decoder at the end to handle any incomplete final sequence.

## Scaling & Processes

### A service generates PDFs and also invokes a vendor executable. Which work belongs in which process? {senior, hot, id=auqll1}
Use a bounded worker-thread pool for CPU-heavy JavaScript layout. Run the vendor executable in a child process with input and time limits. Multiple web processes can spread incoming requests but still need enough CPU left for rendering.

#### Practice task
Given two cores, explain why eight render workers could make checkout slower.

> [!check] The workers compete with checkout for CPU. Compare checkout latency and render backlog with a smaller cap.

### Adding Node replicas made the database slower. What limit did the scale-out cross? {senior, hot, id=bp4nk6}
Each replica can open its own connection pool. Multiply pool size by replica count, reserve capacity for other clients, then size the pools and bound queued requests. Check query time as well as pool wait.

#### Practice task
A database allows 100 connections and 20 are reserved. How many can each of eight equal replicas use?

> [!check] At most ten each within that budget. Leave room for overlapping replicas during a rollout.

### A rollout interrupts uploads halfway through. How do you drain an instance? {senior, id=qc7e9n}
On shutdown, mark it unready, stop accepting new work and let active requests finish within a deadline. Close dependencies after the handlers finish. A resumable upload can recover when an upload outlasts the deadline.

#### Practice task
Draw a 15-second deadline against uploads with 3 and 30 seconds remaining.

> [!check] The short upload can finish. The long one needs a recoverable interruption and a saved offset or a clean retry.

## Express & APIs

### An Express route sees an empty JSON body. Where does middleware order matter? {basic, hot, id=12ih3g}
Express visits matching middleware in registration order. Register the JSON parser before routes that read parsed bodies, and verify the request content type. A webhook needing signed raw bytes may require its own earlier parser.

#### Practice task
Order a raw-body webhook route, the general JSON parser and an ordinary JSON route.

> [!check] Mount the webhook with its raw parser first, then the general parser, then the ordinary route.

### A database promise rejects in an async Express route. How do you get one error response? {mid, hot, id=1521in}
Check the Express major version. Express 5 forwards rejected promises returned by handlers. In Express 4, catch the rejection and call `next(err)`. Put error middleware after routes and delegate if headers were already sent.

#### Practice task
Stub the database to reject before the response starts. Name two assertions for the route test.

> [!check] Expect one error response with the intended status and no internal stack trace in the body.

### A user has a valid JWT but their account was disabled five minutes ago. What should the API do? {mid, hot, id=1738hf}
Verify the signature and expected claims, then apply the account-state policy. A self-contained access token can remain valid until expiry. For immediate disablement, consult revocation or account state on sensitive requests.

#### Practice task
An access token lasts 15 minutes and the account is disabled after two. Bound the stale-access window without a state check.

> [!check] Up to roughly 13 more minutes, plus any configured clock tolerance.

### A per-process rate limit allows 100 requests. Why did a client get 300 through three replicas? {mid, id=1ktq05}
Each process kept a separate counter. Enforce the client quota at a shared gateway or use a shared store with atomic updates and expiry. Pick the key carefully because an IP may represent an entire office.

#### Practice task
Send 40 requests to each of three replicas in one fixed window. How many should a shared limit of 100 admit?

> [!check] The first 100 across the group pass and the remaining 20 receive a limit response.

### A customer can download an invoice by ID. What checks belong in the handler? {mid, hot, id=hsyzga}
Authenticate the caller and fetch the invoice within their authorized account scope. Validate the ID and keep private billing fields out of logs. A valid identifier tells the handler which record the caller wants.

#### Practice task
Write an authorization test with account A, account B and an invoice owned by B.

> [!check] A can retrieve its own invoice. An authenticated request by A for B's invoice returns no invoice data.

## Debugging & Production

### Heap usage climbs after every export. How would you separate a leak from normal allocation? {senior, hot, id=l7je53}
Compare the heap after similar work has ended and garbage collection has run. Inspect retained objects and their paths to long-lived roots in a controlled replica. Also track external Buffer memory if RSS grows faster than the heap.

#### Practice task
After three equal batches, post-GC heap is 80, 110 and 140 MB. Which object sample would you inspect?

> [!check] Look for objects from completed batches still held by a cache, listener or request registry and identify the retaining reference.

### An uncaught exception escapes a request. Should the process keep accepting orders? {mid, id=h6q7t4}
Treat an uncaught exception as a fatal process failure. Record minimal diagnostics, stop taking work and exit under supervision. Handle routine rejected promises at their ownership boundary so ordinary failures have a defined response.

#### Practice task
A crash occurs after an order commits but before the reply. What must survive restart for retry to work?

> [!check] The order and its request key must be durably associated. A retry can return the committed outcome.

### Both an HTTP route and a queue worker create orders. Where should the stock rule live? {mid, id=18l1as}
Put the stock check and order write in one application operation with a transaction boundary. The route translates HTTP input and the worker translates its message. Both call the same operation and handle its result.

#### Practice task
Sketch both entry points for an out-of-stock cart. What behavior should be identical?

> [!check] Neither path creates an order or decrements stock. Only the transport-specific response or job outcome differs.
