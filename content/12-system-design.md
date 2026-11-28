---
id: system-design
title: System Design
short: System Design
color: #5f7391
blurb: Design checkout, notifications and chat around retries, scarce resources and recovery.
---

## Cheatsheet
- Give long-running operations a status resource the client can revisit.
- After a timeout, resolve what happened before starting a second side effect.
- Pick the authority for a scarce resource before deciding how to scale reads.

## API Design

### Exporting invoices takes five minutes. What HTTP contract lets the client disconnect? {mid, hot, id=1rbgug}
Create an export resource, return 202 with a stable status URL after durable acceptance, and expose progress, failure and the completed download. Authorize both polling and downloading. Document how clients safely retry creation.

#### Practice task
A client times out after submitting the request. How does it recover the same export?

> [!check] Retry with the original operation key or look up its client-supplied export ID. The server returns the existing job.

### A mobile client retries "increase quantity by one" after losing the reply. Does using PATCH make this safe? {basic, hot, id=1qoh98}
Idempotence depends on the operation. Setting quantity to three can be repeated, while incrementing twice changes the outcome. Use an operation key for increments and a version precondition when an absolute update must detect conflicting edits.

#### Practice task
Quantity starts at two. Replay set-to-three twice, then separately replay increment-by-one twice without deduplication.

> [!check] The absolute update ends at three. The two increments end at four.

### Your mobile app needs flexible product fields while internal services stream inventory updates. Which APIs fit? {mid, id=7tdmmo}
A GraphQL schema can let clients request related fields, with query cost and batched data access managed server-side. gRPC streaming fits typed service-to-service updates. REST resources remain a simple option for stable public operations.

#### Practice task
A product query requests reviews for 100 products. What would you inspect before releasing the GraphQL resolver?

> [!check] Count storage round trips and bound result sizes. Batch related reads to avoid one reviews query per product.

### How do you authorize a bulk download that contains orders from multiple accounts? {mid, hot, id=3crjpu}
Authenticate the caller and scope every selected record to their authorized accounts. Generate the export from that scoped dataset and protect the resulting object and download URL. Define behavior if access is revoked before download.

#### Practice task
An export was created yesterday and account access was removed today. How would you enforce immediate revocation?

> [!check] Reauthorize through a controlled download endpoint before serving bytes. Long-lived bearer download links cannot alone enforce immediate revocation.

## Architecture

### One tenant queues 100,000 thumbnails and everyone else's previews stall. How would you share worker capacity? {senior}
Measure queue age per tenant. A single FIFO queue lets a large upload sit ahead of every smaller customer. Schedule work fairly across active tenants and cap each tenant's in-flight jobs. Let idle capacity serve the busy tenant when nobody else is waiting.

#### Practice task
Eight workers are busy on tenant A when tenant B sends one thumbnail. Jobs take up to ten seconds. Compare draining A's queue first with giving B the next free slot.

> [!check] Draining A first can leave B behind thousands of jobs. With fair dispatch, B can start when one current job finishes, within about ten seconds under these assumptions.

### An eight-person team wants to split checkout into five services. What evidence would justify the split? {mid, hot, id=1o3k8t}
Identify a real need for independent delivery, ownership, scaling or fault isolation. First establish module boundaries and measure coupling. A split that turns one transaction into several network calls needs a credible recovery design.

#### Practice task
Pricing and checkout change together every release and share a transaction. Which boundary would you improve before extracting a service?

> [!check] Define the pricing contract and clarify transaction ownership within the existing application. Reassess when independent operation has measurable value.

### Payment succeeds but the inventory service times out. How can two services reach a recoverable order state? {senior, id=1wd5xp}
Persist the order workflow and each step's outcome. Use stable operation IDs, query uncertain outcomes and retry safe steps. If reservation ultimately fails, compensate according to policy, such as refunding a captured payment.

#### Practice task
Inventory timed out after possibly reserving stock. Which operation comes before refunding or issuing a second reservation?

> [!check] Look up or safely replay the original reservation using its ID. Choose the next step from the verified state.

### Fraud and analytics teams both need to replay last week's order events. Which queue behavior matters? {mid, hot, id=m1bfu5}
A retained event log with independent consumer positions lets each team replay history. A work queue fits jobs one worker should claim and acknowledge. Size retention for the replay window and make consumers tolerate repeated delivery.

#### Practice task
Analytics rewinds its offset by a day. Should fulfillment send yesterday's parcels again?

> [!check] Independent consumer positions leave fulfillment unchanged. Its own processing should also guard against repeated shipment.

### Two regions lose contact while both sell the same last seat. What choice does CAP force here? {mid, id=ymrqe5}
During the partition, a globally consistent claim needs coordination or preallocated ownership. Route the seat to one authority and reject or defer sales that cannot reach it. Accepting conflicting claims requires a business policy to resolve them later.

#### Practice task
Region A owns seat 8 and region B cannot reach A. Which region can confirm a sale under the single-owner design?

> [!check] Only A can confirm while it retains valid ownership. B may queue interest with no promise of a seat.

### A few long-lived connections overload one server despite round-robin balancing. Which signal would you use? {basic, id=1wb18x}
Round robin distributes arrivals without accounting for duration. Least connections can better spread long-lived sessions, while weighted capacity helps mixed instance sizes. Existing sockets still need graceful drain and reconnect handling.

#### Practice task
A holds 90 active sessions and B holds 10 of similar cost. Which receives the next connection with least connections?

> [!check] B, assuming equal weights and both servers healthy.

## Design Problems

### A viral short link receives a million reads while its owner edits the destination. How do you manage freshness? {mid, hot, id=1oh75m}
Store a unique short-code mapping and cache hot redirects. Choose redirect and cache policies around editability. Invalidate the cached mapping on edit and bound remaining staleness across clients and edge caches.

#### Practice task
The owner promises edits take effect within one minute. What breaks that promise if the server cache clears immediately?

> [!check] A browser or edge cache can still serve a long-lived redirect. Every cache layer must respect the freshness contract.

### A notification vendor accepts a message but the connection drops. How do you decide whether to send it again? {senior, hot, id=14dz5w}
Store a delivery record per recipient, channel and business event. Use a provider idempotency key or status lookup to resolve the ambiguous send. Without either, explicitly choose the cost of a duplicate versus a missed notification.

#### Practice task
Choose delivery keys for one order update sent by email and push. What changes on retry?

> [!check] Channel distinguishes the two keys. A retry on the same channel reuses its original key and recorded attempt.

### Stock is reserved for ten minutes and payment confirmation arrives at minute eleven. What should checkout do? {senior, hot, id=1s3fiu}
Treat reservation expiry and payment as separate durable states. Check whether stock is still held or can be reserved again atomically. If a captured payment cannot be fulfilled, initiate an idempotent refund and notify the customer.

#### Practice task
The last item sold at minute ten and the late payment is captured. List the order, inventory and refund outcomes.

> [!check] Keep the new buyer's reservation intact. Mark the late order unfulfillable, create one refund and track it to confirmation.

### A partner can burst 20 requests and sustain five per second. How would you enforce that across replicas? {senior, id=uiujdc}
Use a token bucket keyed by partner with capacity 20 and refill rate five per second. Perform refill and consumption atomically against shared state or apportion bounded quotas. Define how the gateway behaves if that state is unavailable.

#### Practice task
Start full, receive 25 simultaneous calls, then wait two seconds. How many pass immediately and how many tokens return?

> [!check] Twenty pass immediately, five are limited and ten tokens refill over two seconds if no further calls arrive.

### A chat client sends a message, loses the acknowledgement and reconnects. How do you avoid double messages? {senior, id=1myxj7}
Give the send a stable client message ID, deduplicate it durably within the sender or conversation scope and assign a server ordering cursor. Reconnect from the last confirmed cursor and merge overlapping history by message identity.

#### Practice task
Replay the same client ID twice, then receive the live copy after fetching history. How many bubbles should the user see?

> [!check] One durable message, one server ordering position and one bubble after the client merges the copies.
