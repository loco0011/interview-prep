---
id: laravel
title: Laravel
short: Laravel
color: #ef4444
blurb: Request lifecycle, Eloquent, queues, auth and caching — each with a picture you won't forget.
---

## Cheatsheet
- **Request = airport:** route → middleware (security) → Form Request (passport check) → controller (the gate).
- **N+1 = a waiter fetching one plate at a time.** Fix it with `with()`.
- **Bind in `register()`, use in `boot()`.**
- **Dispatch jobs `afterCommit()`**, or the worker may look for an order that doesn't exist yet.
- **Octane workers are long-lived:** no user state in singletons or statics.
- **`$fillable` is a guest list.** Never `update($request->all())`.

## Architecture

### Explain the Laravel request lifecycle. Where can a 403 happen before your controller runs? {mid, hot, id=huaog5}
**Definition:** The **request lifecycle** is the ordered path a request takes through the framework. In Laravel it is `public/index.php` → HTTP Kernel → global middleware → route matching → route middleware (`auth`, `can:`) → Form Request (`authorize()` then `rules()`) → controller → response back through middleware.

**Answer:** Any step before the controller can stop the request. A 403 usually comes from `can:` middleware (a policy) or from a Form Request whose `authorize()` returns `false`.

> [!remember] An **airport**: check-in (global middleware), security (`auth`), passport control (`can:`/policy), boarding pass check (Form Request) — and only then the plane (controller).

#### How it works
- `php artisan route:list -v` shows each route's middleware.
- `FormRequest::authorize()` returning `false` gives a 403 before validation even runs.
- A policy called via `can:update,project` middleware rejects before the controller.

> [!real] "My controller `Log::info` never prints" almost always means middleware or a Form Request rejected the request first.

#### Senior follow-up
**"Where should authorization live?"** In policies (one per model), called from middleware, Form Requests or `$this->authorize()`. Never only in the UI.

#### Practice task
A logged-in user edits another team's project. What's the earliest point that can reject it?

> [!check] Once the user and project are both known (route model binding), the policy via `can:` middleware or the Form Request can deny it.

### How do you test checkout without calling the real shipping API? {mid, hot, id=1l9ihr}
**Key terms**
- **Service container:** Laravel's dependency-injection container. It builds objects and resolves their dependencies.
- **Binding:** telling the container which concrete class to use for an interface (`bind(ShippingQuotes::class, UpsAdapter::class)`).
- **Test double (fake/mock):** a stand-in object used in tests instead of a real dependency.

**Answer:** Depend on an **interface** (`ShippingQuotes`), bind the real adapter in the container, and swap in a fake in tests with `$this->app->instance()` or `Http::fake()`.

> [!remember] A **flight simulator**: same cockpit (interface), fake sky (fake adapter). The pilot (checkout code) can't tell the difference.

#### How it works
```php
$this->app->bind(ShippingQuotes::class, FakeShipping::class);
Http::fake(['api.shipper.com/*' => Http::response(['rate' => 499])]);
Http::preventStrayRequests(); // fail if anything calls the real network
```

> [!real] Teams test timeouts with `Http::fake(fn () => throw new ConnectionException())` to prove checkout doesn't give free shipping on error.

#### Senior follow-up
**"Mocks vs fakes?"** Fakes (a working in-memory version) make tests less brittle than mocks that assert every method call.

#### Practice task
The fake times out. What should the test assert about the total?

> [!check] It follows the policy you defined (for example the order stays pending). It must never silently charge zero shipping.

### `register()` vs `boot()` in a service provider? {mid, id=1qgbu1}
**Definitions**
- **Service provider:** the class where a Laravel package or app registers its services during boot.
- **`register()`:** runs first for every provider. It should only **bind** things into the service container.
- **`boot()`:** runs after **all** providers are registered. This is where you **use** other services (event listeners, routes, gates, macros).
- **Key difference:** `register` puts things in the container, `boot` uses them. Resolving another service inside `register` can fail because that service may not be registered yet.

> [!remember] `register()` is **everyone putting their tools on the table**. `boot()` is **starting work**. Don't grab a tool before everyone has put theirs down.

#### How it works
- Resolving another service inside `register()` can fail if that provider hasn't registered yet.
- Put `Event::listen`, `Gate::define`, view composers and `Model::preventLazyLoading()` in `boot()`.

> [!real] "Target class [TaxClient] does not exist" errors after adding a package often come from resolving in `register()`.

#### Senior follow-up
**"Deferred providers?"** Implement `DeferrableProvider` so a provider only loads when its binding is requested. That saves boot time.

#### Practice task
Where do the tax-client binding and the listener that uses it go?

> [!check] Binding in `register()`, listener in `boot()`.

### How do facades work, and how do you test a `Storage` upload? {mid, id=1fdg4p}
**Key terms**
- **Facade:** a class that provides a **static-looking interface** (`Storage::put()`) to an object resolved from the service container.
- **`Storage::fake()`:** replaces the real disk with a temporary local one for the test.

**Answer:** A facade is a static-looking proxy that resolves a real object from the container. That's why `Storage::fake('s3')` can swap it for an in-memory disk in tests.

> [!remember] A facade is a **TV remote**. It looks like it does everything itself, but it just signals the real TV (the container object). Swap the TV and the remote still works.

#### How it works
```php
Storage::fake('avatars');
$this->post('/avatar', ['avatar' => UploadedFile::fake()->image('me.jpg')]);
Storage::disk('avatars')->assertExists($user->fresh()->avatar_path);
```

> [!real] Upload tests run in milliseconds with no S3 bucket and no cleanup.

#### Senior follow-up
**"Facades vs injection?"** Both are testable. Constructor injection makes dependencies visible, which helps in large domain classes.

#### Practice task
Send an invalid image, then a valid one. What side effects should each have?

> [!check] Invalid: no file and no saved path. Valid: a saved path that exists on the fake disk.

### How do you safely implement multi-tenancy from a tenant header or subdomain? {basic, hot, id=1e6h3u}
**Key terms**
- **Multi-tenancy:** one application serving many customers (tenants) whose data must be kept separate.
- **Tenant context:** the "current tenant" for this request, used to scope every query.
- **Single-database vs database-per-tenant:** all tenants in shared tables with a `tenant_id` column, vs a separate database for each tenant.

**Answer:** Treat the header as a **request**, not a fact. Authenticate → verify the user **belongs** to that tenant → set tenant context → then run tenant-scoped queries.

> [!remember] Saying "I'm from company B" at reception doesn't get you into B's office. Reception **checks your badge** first.

#### How it works
- Middleware: `abort_unless($user->tenants()->whereKey($id)->exists(), 403)`.
- A global scope adds `where tenant_id = ?` to every tenant model.
- Reset the tenant context after each request (critical in Octane and queues).

> [!real] Packages like stancl/tenancy and Spatie multitenancy follow this pattern. Cross-tenant data leaks are among the worst SaaS incidents.

#### Senior follow-up
**"Queued jobs?"** Store the `tenant_id` in the job payload and re-establish the context in `handle()`.

#### Practice task
A user in company A requests company B. Sketch the middleware flow.

> [!check] Authentication passes, the membership check fails, and the response ends before any B data is queried.

## Eloquent & Database

### What is the N+1 problem and how do you prove you fixed it? {mid, hot, id=iemqnv}
**Definition:** The **N+1 query problem** happens when code runs **1 query** to load a list and then **1 more query per item** to load a related record. 50 orders + their customers = 51 queries.

**Answer:** Fix it with **eager loading** (`Order::with('customer')`), which loads all related rows in one extra query. Prove the fix by checking that the query count stays the same at page size 5 and page size 50.

> [!remember] A waiter brings 50 plates **one trip each**. Eager loading is one trip with a **trolley**.

#### How it works
- `with()` runs 2 queries: orders + `WHERE id IN (...)` for customers.
- `Model::preventLazyLoading(! app()->isProduction())` throws on N+1 in development.
- Debugbar/Telescope shows duplicate queries.

> [!real] An orders admin page went from 51 queries / 600 ms to 2 queries / 40 ms with one `with()`.

#### Senior follow-up
**"Counts too?"** Use `withCount('items')` instead of `$order->items->count()` per row.

#### Practice task
Render 5 orders, then 50. Predict the query counts with lazy vs eager loading.

> [!check] Lazy: 6 → 51. Eager: 2 → 2.

### What is mass assignment, and how do you stop a user setting `is_admin`? {basic, hot, id=1fcnj4}
**Definition:** **Mass assignment** means filling many model attributes at once from an array, e.g. `User::create($request->all())`. The vulnerability: a user adds an extra field (`is_admin=1`) to the request and it gets saved.

**Answer:** Save only validated fields (`$request->validated()`), and restrict which attributes may be mass-assigned with `$fillable` (an allow-list) or `$guarded` (a deny-list).

> [!remember] `$fillable` is a **guest list** at a party. `is_admin` isn't on the list, so it's not getting in, however it's dressed.

#### How it works
```php
$user->update($request->validated()); // validated() has only rules you declared
// never: $user->update($request->all());
```

> [!real] GitHub's 2012 mass-assignment incident (in Rails) let a user add their key to any repo. It's the classic example.

#### Senior follow-up
**"`$guarded = []`?"** Fine only if every write uses validated input. It removes your second line of defence.

#### Practice task
A normal user submits a name plus `is_admin=1`. What persists?

> [!check] The name only (or the request is rejected). The role stays unchanged.

### Where do you store a user's role if it differs per team? {mid, hot, id=hid6v6}
**Key terms**
- **Many-to-many relationship:** each user can belong to many teams and each team has many users, linked through a **pivot (junction) table** (`team_user`).
- **Pivot attributes:** extra columns on the junction table that describe the relationship itself (e.g. `role`).

**Answer:** On the **pivot**, the membership between user and team. Use `belongsToMany(Team::class)->withPivot('role')` with a unique `(user_id, team_id)`.

> [!remember] Your **job title belongs to the employment contract**, not to you. You can be a manager at one company and a consultant at another.

#### How it works
- `$user->teams()->updateExistingPivot($teamId, ['role' => 'admin'])`.
- Use a custom pivot model (`->using(Membership::class)`) when the membership has behaviour.

> [!real] Slack/GitHub-style apps: owner in one workspace, guest in another.

#### Senior follow-up
**"When is the pivot its own model?"** When it has its own lifecycle (invited_at, invited_by, status). Then make it a full `Membership` entity.

#### Practice task
Lee is an editor on Red and a viewer on Blue. Red promotes Lee. What changes?

> [!check] Only the Red membership row. The user and the Blue membership are untouched.

### How do casts and API Resources keep types consistent? {basic, id=1fb8xl}
**Key terms**
- **Attribute casting:** Eloquent automatically converting a column to a PHP type when reading and writing (`'enabled' => 'boolean'`).
- **API Resource:** a class that transforms a model into the JSON shape the API returns.

**Answer:** **Validate** the input (`'enabled' => 'boolean'`), **cast** in the model (`'enabled' => 'boolean'`), and **shape** the output with an API Resource. Then the database and JSON always agree.

> [!remember] Input customs (validation) → storage label (cast) → shop window (Resource). Three checkpoints, one truth.

#### How it works
- PHP treats the string `"false"` as `true`. Never trust raw strings as booleans.
- Casts: `'meta' => 'array'`, `'paid_at' => 'datetime'`, `'status' => OrderStatus::class` (an enum).

> [!real] Mobile apps crash when one endpoint returns `"1"` and another `true` for the same flag.

#### Senior follow-up
**"Custom casts?"** Implement `CastsAttributes` for value objects such as `Money`.

#### Practice task
Submit both accepted "off" values. What does the response show?

> [!check] Both store the same value and serialize as JSON `false`.

### Global scope vs local scope — when do you use each? {mid, id=bmc1hj}
**Definitions**
- **Global scope:** a query constraint applied **automatically to every query** on a model (e.g. hide archived rows, or filter by tenant). `SoftDeletes` is a built-in global scope.
- **Local scope:** a reusable query constraint you **call explicitly**, defined as `scopeOverdue()` and used as `Order::overdue()`.
- **Key difference:** global = always on unless removed. Local = off unless called.

> [!remember] A global scope is the **default dress code** for everyone. A local scope is **an outfit you pick** when you want it.

#### How it works
```php
Order::withoutGlobalScope(ArchivedScope::class)->get(); // support report only
Order::overdue()->get();                                  // local: scopeOverdue()
```
- **Never** remove the tenant scope with `withoutGlobalScopes()` (all of them).

> [!real] `SoftDeletes` is a built-in global scope. `withTrashed()` removes it for admin restore screens.

#### Senior follow-up
**"Pitfall?"** Global scopes are invisible in code reviews. Name them clearly and test both cases.

#### Practice task
Active and archived orders exist in two tenants. What does tenant A's support report see?

> [!check] All of A's orders (both statuses), and zero rows from B.

### Why can `chunk()` skip rows when updating them, and what do you use instead? {senior, hot, id=14xhmf}
**Key terms**
- **`chunk()`:** processes query results in pages using `LIMIT/OFFSET`.
- **`chunkById()`:** processes results in pages using `WHERE id > last_id`, a stable cursor.
- **Offset drift:** rows shifting position between pages because earlier rows were changed or removed from the result set.

**Answer:** `chunk()` uses OFFSET. If you update rows so they **leave** the filtered set, the next offset skips rows. Use `chunkById()` (`WHERE id > last_id`) or `lazyById()`.

> [!remember] Reading page 2 of a list while **tearing out the pages you've read**. Page 2 is now what used to be page 3.

#### How it works
- `chunkById(1000, fn ($rows) => ...)` keeps a stable cursor on the primary key.
- For huge jobs, store the last processed ID so a crash resumes from there.

> [!real] A "mark 1M notifications sent" job only processed half the rows. Classic offset drift.

#### Senior follow-up
**"Fastest way?"** If no per-row logic is needed, run a single `UPDATE ... WHERE` in batches by ID range. No models are loaded.

#### Practice task
Pending IDs are 1–6 with chunk size 2. Mark 1, 2 done, then take offset 2 of what's left.

> [!check] Offset 2 picks 5 and 6, so 3 and 4 are skipped. A cursor after ID 2 continues at 3.

### Two users buy the last seat at the same time. How do you prevent double booking? {senior, hot, id=1cthzl}
**Key terms**
- **Race condition:** a bug where the result depends on the timing of concurrent operations.
- **Pessimistic locking (`SELECT ... FOR UPDATE`, `lockForUpdate()`):** locking rows when you read them so other transactions must wait until you commit.
- **Optimistic locking:** not locking. Instead you check a version or condition at write time and retry if it changed.

**Answer:** `DB::transaction()` + `lockForUpdate()` on the seat row → check availability → write the reservation → commit. The second request waits, then sees it's taken.

> [!remember] A **single fitting-room key**: whoever holds it goes in. The other waits outside, then finds the room occupied.

#### How it works
```php
DB::transaction(function () use ($id) {
    $seat = Seat::whereKey($id)->lockForUpdate()->firstOrFail();
    abort_if($seat->reserved_at, 409);
    $seat->update(['reserved_at' => now(), 'user_id' => auth()->id()]);
});
```
- Keep **payment calls out** of the lock. Short locks keep throughput high.
- Alternative: an atomic `UPDATE seats SET user_id=? WHERE id=? AND user_id IS NULL`, then check affected rows.

> [!real] Ticketing and flash sales use this or a Redis lock plus a DB unique constraint as the final guard.

#### Senior follow-up
**"Deadlocks?"** Lock rows in a consistent order (sorted IDs) and retry on deadlock errors. `DB::transaction($fn, 3)` retries.

#### Practice task
Walk two transactions through the same seat.

> [!check] The second waits for the lock, then sees it's reserved and returns "unavailable".

### How do you add a required column with zero downtime? {basic, id=nhmi24}
**Key terms**
- **Zero-downtime migration:** changing the schema while the application keeps serving traffic.
- **Expand/contract (parallel change):** first add the new structure in a backward-compatible way (expand), migrate code and data, then remove or tighten the old structure (contract).
- **Backfill:** populating a new column for existing rows.

**Answer:** **Expand → migrate → contract.** Add it nullable → deploy code that writes it → backfill → stop old writers → make it `NOT NULL`.

> [!remember] Renovating a bridge while traffic flows: build the new lane, move cars over, **then** close the old one.

#### How it works
1. Migration: `$table->string('zone')->nullable();`
2. Deploy: new code writes `zone`.
3. Job: backfill old rows in ID batches.
4. Once all old instances and workers are gone: `->nullable(false)->change()`.

> [!real] Making a column required in one deploy breaks old pods still inserting without it, so you get 500s during rollout.

#### Senior follow-up
**"Big tables in MySQL?"** Check whether the DDL is online (`ALGORITHM=INPLACE/INSTANT`) or use gh-ost / pt-online-schema-change.

#### Practice task
The backfill finishes, but an old worker still inserts nulls. What's missing?

> [!check] Drain or upgrade the old worker, re-run the backfill for new nulls, then add the constraint.

## Queues, Events & Jobs

### A queued job can't find the order that dispatched it. Why? {mid, hot, id=1r78d3}
**Key terms**
- **Queued job:** work pushed onto a queue and executed later by a separate worker process.
- **Transaction commit visibility:** changes made inside a transaction are invisible to other connections until it commits.
- **`afterCommit()`:** delays dispatching a job until the surrounding database transaction has committed.

**Answer:** The job ran **before the transaction committed**. Use `->afterCommit()` (or `after_commit => true` in the queue config). For "never lose it", use an outbox. [Laravel docs](https://laravel.com/docs/12.x/queues#jobs-and-database-transactions)

> [!remember] Sending the courier to pick up a parcel **before you've finished packing it**. They arrive and find nothing.

#### How it works
- The worker reads the DB through a different connection, so it can't see uncommitted rows.
- `afterCommit` holds dispatch until commit. If rolled back, it's never sent.

> [!real] Intermittent `ModelNotFoundException` in a `SendReceipt` job that only happens under load. A classic race.

#### Senior follow-up
**"What if the app crashes between commit and dispatch?"** The job is lost. An outbox row written inside the transaction closes that gap.

#### Practice task
Compare a rollback vs a crash right after commit. Which does `afterCommit` solve?

> [!check] Rollback: correctly, no job. Crash after commit: the job may be lost, and that's the outbox's job.

### Why might a model observer not fire? {mid, id=1658ay}
**Key terms**
- **Model events / observers:** Eloquent hooks (`creating`, `updated`, `deleted`…) that run when a **model instance** is saved or deleted.
- **Mass (bulk) update:** `Model::where(...)->update([...])` runs one SQL `UPDATE` without loading models, so no model events fire.

**Answer:** Mass updates (`Order::where(...)->update()`) run one SQL query. **No models are loaded, so no events fire.** Don't hide critical business actions in observers.

> [!remember] An observer is a **doorbell**. A bulk update climbs through the window, so no ring.

#### How it works
- Events fire only on `$model->save()/update()/delete()` of loaded models.
- Make important transitions explicit: `$order->markShipped()` dispatches `OrderShipped`.

> [!real] Admin "bulk ship" skipped every invoice email because it used a query-builder update.

#### Senior follow-up
**"Recovery?"** Store a durable "invoice pending" record per order and let a job send unsent ones.

#### Practice task
Three orders are shipped via one bulk update. What lets you recover the missing emails?

> [!check] A per-order delivery record that a retrying job can find.

### A scheduled task runs 3 times after scaling to 3 servers. Fix? {basic, id=ut6zeb}
**Key terms**
- **Task scheduler:** Laravel's cron-driven scheduler (`schedule:run` every minute) that runs tasks defined in code.
- **`onOneServer()`:** uses a shared cache lock so a scheduled task runs on only one server per scheduled time.
- **`withoutOverlapping()`:** prevents a new run of a task while the previous run is still going.

**Answer:** `->onOneServer()` (needs a shared cache lock: Redis, DB or Memcached) so only one server runs it. Add `->withoutOverlapping()` if a run can last longer than the interval.

> [!remember] Three alarm clocks in three rooms: everyone gets up. `onOneServer` = **one shared alarm**.

#### How it works
- `onOneServer` picks one host per scheduled time.
- `withoutOverlapping` blocks a new run while the previous one is still going.
- Safety net: a unique key like `report:2026-11-28` so a duplicate run does nothing.

> [!real] Three replicas sent customers three "daily summary" emails until someone added `onOneServer()`.

#### Senior follow-up
**"In Kubernetes?"** Run the scheduler as one dedicated CronJob or Deployment, not on every web pod.

#### Practice task
Two schedulers start at midnight while yesterday's report still runs. Name the two locks.

> [!check] Single-server election (who runs today) and overlap prevention (don't run while the last one is active).

## Auth & Security

### Sanctum vs Passport — when do you use each? {mid, hot, id=k24adf}
**Definitions**
- **Sanctum:** Laravel's lightweight auth package. It offers cookie-based session auth for your own SPA, plus simple personal API tokens for mobile apps and scripts.
- **Passport:** a full **OAuth2 server** implementation. It issues access and refresh tokens with scopes so **third-party apps** can act on behalf of users.
- **Key difference:** Sanctum authenticates *your own* clients. Passport lets *other people's* apps get delegated access.

> [!remember] Sanctum is **your house key** (for family). Passport is a **valet key** you hand to strangers, limited and revocable.

#### How it works
- SPA: `/sanctum/csrf-cookie` → login → cookie session. No tokens in localStorage.
- Mobile: `$user->createToken('ios', ['orders:read'])`.
- Partners: OAuth authorization code + PKCE, scopes, revocable grants.

> [!real] "Login with YourApp" for partner integrations needs OAuth (Passport). Your own Vue/React frontend needs only Sanctum.

#### Senior follow-up
**"Revoke one partner?"** Revoke that client's tokens and grant. The user's SPA session continues.

#### Practice task
A user revokes one partner but stays signed in. How?

> [!check] Delete that partner's grant and tokens. The SPA session is independent.

### Gates vs policies? {mid, id=1quo4a}
**Definitions**
- **Gate:** a closure that answers a yes/no authorization question not tied to a specific model, e.g. `Gate::define('manage-billing', ...)`.
- **Policy:** a class that groups authorization rules for **one model**, e.g. `PostPolicy@update(User $user, Post $post)`.
- **Key difference:** gates are for general abilities, policies are for actions on a particular record. Both must be checked on the server.

> [!remember] A policy is the **lock on each room**. A gate is **access to the building's control panel**.

#### How it works
```php
Gate::define('manage-billing', fn (User $u) => $u->isOwner());
$this->authorize('update', $post); // PostPolicy@update
```
- Hiding a button is UX, not security.

> [!real] An editor in team A tried a direct `PUT /posts/{teamB-post}`. The policy blocked it even though the UI never showed the button.

#### Senior follow-up
**"`before()` in policies?"** Use it for super-admins, but log it. It bypasses all checks.

#### Practice task
An editor has posts in teams A and B but belongs only to A. Expected outcomes?

> [!check] Edit in A is allowed (if the role permits). Edit in B is denied.

### How does Blade prevent XSS, and when is it unsafe? {mid, hot, id=1fqfim}
**Key terms**
- **Output escaping:** converting special HTML characters (`<`, `>`, `&`, `"`) into entities so the browser shows them as text instead of running them as markup.
- **`{{ }}` vs `{!! !!}`:** Blade's escaped output vs raw (unescaped) output.
- **Sanitization:** removing disallowed tags and attributes from HTML while keeping an allow-list (e.g. HTMLPurifier).

**Answer:** `{{ $x }}` escapes HTML (safe). `{!! $x !!}` prints raw (dangerous). For allowed formatting, **sanitize** with an allow-list (HTMLPurifier) before printing raw.

> [!remember] `{{ }}` puts the text **behind glass**: you see it, it can't touch you. `{!! !!}` removes the glass.

#### How it works
- Escaping turns `<script>` into visible text.
- Sanitize on output or on save, with a strict allow-list (b, i, a[href]).
- CSRF (`@csrf`) protects state-changing forms, which is a different attack.

> [!real] Stored XSS in a support-ticket comment can steal an admin's session. That's how many breaches start.

#### Senior follow-up
**"Defence in depth?"** Add a Content-Security-Policy header so inline scripts won't run even if escaping fails.

#### Practice task
The comment `<b>hi</b>` is shown in a plain-text preview. What appears?

> [!check] The literal text `<b>hi</b>`, not bold.

## Performance & Caching

### A page takes 900 ms but PHP CPU is only 50 ms. Where's the time? {senior, hot, id=4q2fkd}
**Key terms**
- **Wall-clock time vs CPU time:** total elapsed time for the request vs the time the CPU actually spent executing your code.
- **APM / distributed tracing:** tools that record each step (span) of a request with its duration, such as DB queries and HTTP calls.

**Answer:** **Waiting**: database queries, connection waits, external HTTP calls, cache round trips. Trace one slow request (Telescope, Debugbar, New Relic, OpenTelemetry) and fix the biggest span.

> [!remember] A chef cooks for 50 seconds but the meal takes 15 minutes. The time went to **waiting for deliveries**, not cooking.

#### How it works
- Look for many sequential small queries (N+1) or slow external APIs.
- Batch queries, eager-load, parallelise HTTP with `Http::pool()`, cache stable data.

> [!real] 20 sequential 40 ms reads = 800 ms. One `whereIn` query took it to about 50 ms.

#### Senior follow-up
**"How do you avoid regressions?"** Add query-count assertions in tests and set p95 alerts per route.

#### Practice task
A trace shows 20 × 40 ms customer reads in sequence. How much can batching save?

> [!check] About 800 ms is spent there. Batching recovers most of it, minus the cost of one bigger query.

### When should you invalidate a cache after an update? {senior, id=830vf8}
**Key terms**
- **Cache invalidation:** removing or updating cached data when the source data changes.
- **Cache-aside:** the app reads the cache first. On a miss it reads the DB and stores the result in the cache.
- **Race condition:** here, a reader re-caching the old value between your eviction and your commit.

**Answer:** **After the transaction commits.** If you evict before the commit, another request can re-cache the **old** value.

> [!remember] Don't take down the old price tag until the **new one is printed**. Otherwise a helpful colleague puts the old tag back.

#### How it works
- `DB::afterCommit(fn () => Cache::forget("product:$id"))`.
- Or **versioned keys**: `product:{id}:v{updated_at}`, so old entries are simply never read.
- For prices at checkout, always read from the DB.

> [!real] "I changed the price and it reverted" tickets are usually this race.

#### Senior follow-up
**"Thundering herd on expiry?"** Use `Cache::flexible()` (stale-while-revalidate, Laravel 11+) or locks around `remember()`.

#### Practice task
A read happens between an early evict and the commit. What stays cached?

> [!check] The old price, until the next eviction or expiry.

### Why does Laravel Octane show the previous user's data? {senior, id=1d0u82}
**Key terms**
- **Laravel Octane:** runs Laravel on long-lived application servers (Swoole, RoadRunner, FrankenPHP). The app boots **once** and serves many requests from memory.
- **Singleton binding:** one shared instance for the lifetime of the container, which under Octane means across requests.
- **Scoped binding:** one instance per request (or job) lifecycle, reset afterwards.

**Answer:** Octane keeps the app **in memory across requests**. A singleton or static property holding user, locale or tenant data **leaks into the next request**.

> [!remember] Classic PHP-FPM is a **fresh hotel room every night**. Octane is the **same room reused**. If you don't clean it, the next guest finds your stuff.

#### How it works
- Use `scoped()` bindings (reset each request) instead of `singleton()` for request state.
- Don't inject `Request` or `Auth` into singleton constructors. Resolve them when needed.
- Avoid static caches holding user data.

> [!real] A pricing service built as a singleton cached the first user's currency for everyone on that worker.

#### Senior follow-up
**"How do you test?"** Send alternating French/English requests to one warm worker and assert each response.

#### Practice task
Why does alternating requests on one warm worker test better than restarting?

> [!check] Reuse is exactly what exposes leaked state. Each response should follow its own locale.

## Testing & Misc

### Unit tests pass but the API fails. Which test do you add? {mid, id=12zv82}
**Key terms**
- **Unit test:** tests one class or function in isolation, with dependencies replaced.
- **Feature (integration) test:** sends a real HTTP request through routing, middleware, validation and the database.
- **Contract test:** checks that a real external API still behaves the way your code expects.

**Answer:** A **feature test** that sends a real HTTP request through routing, middleware, validation and the DB, with a fake payment gateway. Assert both the response and the DB state.

> [!remember] Testing the engine on a bench (unit) vs **driving the car around the block** (feature).

#### How it works
```php
$this->actingAs($user)->postJson("/orders/$id/refund", ['amount' => 500])
     ->assertCreated();
$this->assertDatabaseHas('refunds', ['order_id' => $id, 'status' => 'pending']);
```

> [!real] Bugs from a missing route middleware, a wrong validation rule or a bad mass-assignment config only show up in feature tests.

#### Senior follow-up
**"Gateway contract?"** Keep a small separate integration suite against the sandbox, run nightly.

#### Practice task
The fake gateway times out. What must be stored before a retry?

> [!check] A refund with a stable idempotency key and status "pending/unknown", reconciled before trying again.

### How do you share validation rules between endpoints? {basic, id=jioohs}
**Key terms**
- **Form Request:** a Laravel class that holds a request's validation rules and authorization check.
- **Custom rule object:** a reusable validation rule class (`implements ValidationRule`).
- **TOCTOU (time-of-check to time-of-use):** a race where something checked as valid changes before it is used.

**Answer:** Use a shared **Form Request** or custom **Rule** object for input shape. Check business state (is the coupon still available?) **atomically inside the operation**.

> [!remember] Validation checks **the coupon looks real**. The till checks **it hasn't been used up**, at the moment you pay.

#### How it works
- `class CouponCode implements ValidationRule` reused in both requests.
- Redemption: an atomic `UPDATE coupons SET used = used + 1 WHERE code=? AND used < max_uses`.

> [!real] Two buyers using the last coupon at the same time both pass validation. Only the atomic update decides.

#### Senior follow-up
**"Why not check the limit in validation?"** It's a time-of-check vs time-of-use race.

#### Practice task
The coupon passes validation, but another buyer uses the last redemption first. Who decides?

> [!check] The redemption operation, at write time.

### A secret column leaked into an API response. How do you prevent it? {basic, id=m2ml9h}
**Key terms**
- **Over-exposure (excessive data exposure):** an API returning more fields than the client needs, including sensitive ones. It's in the OWASP API Top 10.
- **API Resource:** an explicit allow-list of the fields a model exposes in JSON.

**Answer:** Never return models directly. Use **API Resources** that list public fields explicitly. Use `whenLoaded()` for relations to avoid hidden N+1.

> [!remember] A Resource is a **shop window**: you choose what's displayed. Returning a model is **opening the stockroom**.

#### How it works
```php
return ['id' => $this->id, 'total' => $this->total,
        'customer' => CustomerResource::make($this->whenLoaded('customer'))];
```
- A new DB column won't appear unless someone adds it here.

> [!real] Adding `cost_price` to `orders` exposed margins to customers on APIs that returned `$order` directly.

#### Senior follow-up
**"How do you enforce it?"** Contract tests with `assertExactJson`/`assertJsonStructure` on public endpoints.

#### Practice task
Add an internal `margin` field. What should the contract test check?

> [!check] The public keys are unchanged and `margin` is absent, even when relations are loaded.
