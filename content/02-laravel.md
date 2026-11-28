---
id: laravel
title: Laravel
short: Laravel
color: #ef4444
blurb: Trace a Laravel request, fix repeated Eloquent queries and decide when a queue job can safely run.
---

## Cheatsheet
- If query count grows with the page size, inspect relationship loading.
- Write business changes inside the transaction and dispatch dependent work after commit.
- In a long-lived worker, keep tenant and user state scoped to one request.

## Architecture

### An authenticated Laravel request returns 403 before the controller logs anything. Where do you look? {mid, hot, id=huaog5}
Follow the request through route matching, middleware and Form Request authorization. Any of those access checks can finish the response before controller code runs. Inspect the matched route and its middleware first.

#### Practice task
Trace a signed-in user editing another team's project. Mark the earliest point that can reject that specific edit.

> [!check] Once both user and project are known, a policy invoked by middleware or Form Request authorization can deny the edit.

### How would you test checkout without contacting the shipping provider? {mid, hot, id=1l9ihr}
Inject a shipping interface into checkout and bind the production adapter in the service container. The test binds a fake that returns a known quote or times out. The checkout logic uses the same contract in both cases.

#### Practice task
Make the fake return a timeout. What should the test assert about the order total?

> [!check] The total follows the explicit checkout policy, such as keeping the order pending until a quote is available. A timeout must never silently become free shipping.

### A package resolves a dependency before another provider registers it. Where should the setup move? {mid, id=1qgbu1}
Register container bindings in `register()`. Put setup that relies on other providers' registered services in `boot()`. Resolving collaborators while registering a provider couples it to registration order.

#### Practice task
Place a tax-client binding and a listener that consumes it into the two provider methods.

> [!check] Bind the client in register. Install the listener in boot after bindings are available.

### A controller calls `Storage` directly. How do you verify an avatar upload in a feature test? {mid, id=1fdg4p}
Laravel facades resolve services through the container. Use `Storage::fake` for the configured disk, send the request, and check that the database path points to a file on that disk.

#### Practice task
Submit an invalid image before trying a valid one. What side effects should each case produce?

> [!check] The invalid request creates no avatar file or saved path. A valid request produces a path that exists on the fake disk.

### A tenant header selects the company workspace. When should middleware trust it? {basic, hot, id=1e6h3u}
Treat the header as a requested workspace. Authenticate first, verify membership, then establish tenant context before tenant-scoped queries run. Clear request-scoped state when the request ends.

#### Practice task
Sketch the middleware order for a user who belongs only to company A and requests company B.

> [!check] Authentication succeeds, membership fails, and the request ends before any B records are returned.

## Eloquent & Database

### A page of 50 orders issues 51 queries. How would you prove the fix? {mid, hot, id=iemqnv}
The first query loads orders and the template lazily loads one customer per row. Eager-load `with('customer')` before pagination, then compare repeated SQL and query counts as page size grows.

#### Practice task
Render 5 orders, then 50, excluding paginator count and unrelated queries. Predict counts for a simple belongs-to relation.

> [!check] Lazy loading can grow from 6 to 51. Eager loading typically keeps both runs at two queries.

### A profile update contains `is_admin`. How do you keep that field out of the write? {basic, hot, id=1fcnj4}
Pass only validated, explicitly allowed profile attributes into the update. Set model mass-assignment rules as a second boundary. Granting a role belongs to a separately authorized operation.

#### Practice task
Submit a valid display name together with a role change as an ordinary user. What should persist?

> [!check] Depending on validation policy, the request is rejected or only the name changes. The stored role stays the same.

### Where should a team member's role go if it differs across teams? {mid, hot, id=hid6v6}
The role belongs to the membership. Use a many-to-many relationship with a role on the pivot record and enforce uniqueness on the user/team pair. Load pivot data when displaying the roster.

#### Practice task
Model Lee as an editor on Red and a viewer on Blue. Which record changes when Red promotes Lee?

> [!check] Only the Red membership changes. The user record and Blue membership keep their values.

### An API sends a feature flag as a JSON string. Where should its type become consistent? {basic, id=1fb8xl}
Validate the input representation first. Use an Eloquent boolean cast for the stored flag and an API Resource for the response. Blindly treating arbitrary strings as PHP booleans makes the string "false" surprising.

#### Practice task
Submit the two inputs your contract accepts for off, then inspect the serialized response.

> [!check] Both accepted off values should store the same flag and serialize as the JSON boolean false.

### A support report needs archived orders, while the storefront hides them. How should scopes work? {mid, id=bmc1hj}
Use a global scope for the default exclusion, and remove only the archive scope in the authorized report. Keep tenant scoping in force. A local scope is a better fit for optional filters like overdue.

#### Practice task
Write a fixture with active and archived orders in two tenants. Which rows should tenant A's support report see?

> [!check] Both statuses from A and zero rows from B.

### A job marks a million pending rows done. Why can offset-based chunking skip work? {senior, hot, id=14xhmf}
As rows leave the pending set, later offsets shift. Iterate by an indexed, stable ID with `chunkById` and checkpoint completed work. Define whether rows arriving during the run belong to this batch.

#### Practice task
Use pending IDs 1–6 and a chunk of two. Mark 1 and 2 done, then apply offset two to the remaining set.

> [!check] Offset two selects 5 and 6, skipping 3 and 4. A cursor after ID 2 resumes at 3.

### Two checkout requests both see one seat left. Where does `lockForUpdate` belong? {senior, hot, id=1cthzl}
Open a transaction, lock the seat row, check availability under the lock and write the reservation before committing. Keep remote payment calls outside the locked interval.

#### Practice task
Walk two transactions through the same seat. What should the second observe after the first commits?

> [!check] It obtains the lock and sees the updated reservation, then returns an unavailable outcome.

### How would you release a required shipping-zone field while older Laravel instances still write orders? {basic, id=nhmi24}
Add a compatible nullable column, deploy code that writes it, backfill existing rows, then enforce the constraint after old writers drain. Use factories for edge cases and a migration for the schema change.

#### Practice task
A backfill finishes while an old worker still inserts nulls. Identify the missing deployment checkpoint.

> [!check] Drain or upgrade that writer, recheck and repair remaining nulls, then enforce the constraint.

## Queues, Events & Jobs

### A queued receipt sometimes cannot find the order that dispatched it. How do you fix the race? {mid, hot, id=1r78d3}
A fast worker may run before the database commits. Dispatch the job with `afterCommit()`. If losing a message between commit and publication is unacceptable, save a pending job record alongside the order and have a worker publish it. [Laravel queues and transactions](https://laravel.com/docs/12.x/queues#jobs-and-database-transactions)

#### Practice task
Compare a transaction rollback and a crash just after commit. Which failure does after-commit dispatch address?

> [!check] Rollback should produce no job. A crash after commit can still interrupt publication, which is the gap an outbox covers.

### An invoice email goes missing after a bulk order update. Would you rely on a model observer? {mid, id=1658ay}
Eloquent mass updates can bypass per-model events. Make the business transition explicit, record which invoices need delivery and let a retryable listener or worker deliver them.

#### Practice task
Ship three orders using one bulk update. What evidence would let you recover a missing email?

> [!check] A durable delivery record linked to each shipped order identifies pending work independently of model hooks.

### A scheduled report now runs three times after scaling the app. How would you coordinate it? {basic, id=ut6zeb}
Elect one scheduler for that run using `onOneServer()` with a supported shared lock store. Use `withoutOverlapping()` if the previous run can still be active. Give the report a unique period key as a final safeguard.

#### Practice task
Two schedulers start at midnight while yesterday's report is still running. Name the two different lock purposes.

> [!check] Election chooses one host for today's trigger. An overlap lock prevents concurrent runs of the same task.

## Auth & Security

### Your Laravel app serves a first-party SPA and partners needing delegated access. Which auth flows fit? {mid, hot, id=k24adf}
For a first-party SPA on supported domains, Sanctum can use session cookies and CSRF protection. For partner apps acting with user consent and scoped grants, use an OAuth authorization server such as Passport.

#### Practice task
Sketch how a user can revoke one partner's access while staying signed into the SPA.

> [!check] Revoke that partner's grant and associated tokens while preserving the independent application session.

### An editor can update some posts but cannot manage billing. Where should these rules live? {mid, id=1quo4a}
Put per-post update rules in a Post policy and check them server-side on each write. A gate can express an account-wide billing ability. Hiding an edit button only changes the interface.

#### Practice task
Give an editor posts in teams A and B but membership only in A. Write the two expected update outcomes.

> [!check] Allow the A edit if the role permits it and deny the B edit regardless of what the client displays.

### A Blade preview displays customer comments. What must happen when a comment contains markup? {mid, hot, id=1fqfim}
Render plain text with escaped Blade output. If the product allows formatting, sanitize to a deliberately limited HTML policy before rendering it as HTML. Keep browser-session writes behind CSRF checks.

#### Practice task
Enter a comment containing a bold tag in a plain-text preview. What should appear on screen?

> [!check] The literal tag characters should be visible and the comment should be ordinary text.

## Performance & Caching

### A Laravel page takes 900 ms, but PHP runs for only 50 ms. What do you investigate first? {senior, hot, id=4q2fkd}
Trace database calls, connection waits and outgoing HTTP calls for one slow request. Fix the span that consumes the budget, then repeat the measurement with representative data.

#### Practice task
A trace shows twenty sequential 40 ms customer reads. Estimate the time available to recover by batching.

> [!check] Those reads consume about 800 ms. Batching can remove most round trips, though the replacement query still takes time.

### A product price reverts in cache right after an edit. When should you invalidate it? {senior, id=830vf8}
Evict after the price transaction commits. An earlier eviction lets another reader cache the old value. If simultaneous reads can still refill stale data, use versioned keys or a stronger read path where fresh prices matter.

#### Practice task
Draw a read between a pre-commit eviction and the commit. Which value can remain cached afterward?

> [!check] The reader can refill the previous price, which then survives the commit until another eviction or expiry.

### A Laravel Octane worker shows the previous user's locale. What changed about object lifetime? {senior, id=1d0u82}
Octane reuses workers across requests. A singleton holding mutable user context can survive into the next request. Resolve context per request or use a scoped binding and avoid static user state.

#### Practice task
Alternate French and English requests on one warm worker. What makes this a stronger test than restarting each time?

> [!check] Reuse exposes leaked state across requests. Every response should follow its own locale.

## Testing & Misc

### A refund workflow passes unit tests but fails through the API. Which test would you add? {mid, id=12zv82}
Send an authenticated feature request through routing, validation and persistence with a fake payment gateway. Assert both the HTTP response and the stored refund state. Keep separate integration coverage for the gateway contract.

#### Practice task
Make the fake gateway time out. List the stored evidence needed before retrying.

> [!check] The refund has a stable operation key and a pending or unknown outcome that can be reconciled before another attempt.

### How would you keep two endpoints from disagreeing about a coupon's input format? {basic, id=jioohs}
Put shared request rules into a Form Request or shared rule object. Use its validated data in the controller and handle changing business state, such as redemption limits, atomically in the domain operation.

#### Practice task
A coupon passes format validation but another buyer uses its last redemption first. Which layer decides the outcome?

> [!check] The redemption operation checks availability at write time and returns the business failure.

### An internal cost column appears in an order response after a migration. How would you prevent that? {basic, id=m2ml9h}
Map public fields explicitly in an API Resource. Include optional relations with `whenLoaded` so serialization does not trigger a query per order. Test the public response shape.

#### Practice task
Add an internal margin field to the model. What should an API contract test verify?

> [!check] Public keys stay the same and the internal margin is absent, including when relations are loaded.
