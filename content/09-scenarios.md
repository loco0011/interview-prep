---
id: scenarios
title: Scenario-Based
short: Scenarios
color: #ec4899
blurb: Incidents, migrations, scaling and team situations — step-by-step answers an experienced engineer would give.
---

## Cheatsheet
- **Incident order: Stop the bleeding → find the cause → fix → write the postmortem.**
- **Compare a broken request with a healthy one** from the same minute.
- **Averages hide pain.** Look at p99 and split by route, region, shard and version.
- **Rollback is safe only if old code can read the new data.**
- **A lock stops overlap. Only a unique key stops duplicates.**
- **Behavioural answers = STAR:** Situation, Task, Action, Result (with a real number).

## Production Incidents

### p99 latency jumped from 300 ms to 4 s, but the median is flat. What do you do? {senior, hot, id=19az3h}
**Key terms**
- **Percentile (p50, p99):** the value below which that percentage of measurements fall. p99 = the slowest 1% start here.
- **Tail latency:** the slow end of the latency distribution (p95, p99).
- **Mitigation vs root cause:** stopping the user impact now vs finding and fixing why it happened.

**Answer:** A flat median + bad p99 = **a subset of requests** is hurting. **Slice** by route, region, customer, shard and version → compare slow traces with fast ones from the same minute → **mitigate** first, then root-cause.

> [!remember] The **average** temperature of a hospital is fine, but **one patient has a fever**. Find the patient, don't read the average.

#### How it works
1. Scope: which routes, tenants, regions? Since when? Any deploy or config change?
2. Traces: where do the slow ones spend time (DB pool wait, one shard, a third-party API)?
3. Mitigate: roll back, pause batch jobs, fail over, rate limit.
4. Verify p99 recovers. Then write a blameless postmortem.

> [!real] A nightly reindex job took all connections on shard B. Only customers on that shard saw 4 s checkouts.

#### Senior follow-up
**"How do you communicate?"** Incident channel, one commander, status-page updates on a schedule, and a timeline written live.

#### Practice task
Slow traces all wait on shard B connections. Give one confirming metric and one safe mitigation.

> [!check] Pool wait and active sessions on shard B. Pause the competing batch job and watch p99.

### A container OOMs every afternoon. Leak or spike? {senior, hot, id=msz854}
**Key terms**
- **OOMKilled:** the container exceeded its memory limit and the kernel killed it.
- **Working set / peak usage:** memory needed at the busiest moment of a workload, which is freed afterwards.
- **Memory leak:** memory that keeps growing across equal workloads because it's never freed.

**Answer:** Plot memory against **traffic and job timings**. If memory **drops back** after the job, it's a **peak** (fix with streaming or less concurrency). If the **baseline keeps climbing** after the same work, it's a **leak** (heap snapshots).

> [!remember] A **bathtub**: does the water drain after each bath (spike), or is the water line **higher every day** (leak)?

#### How it works
- Peak → stream instead of buffering, limit concurrent exports, raise the limit carefully.
- Leak → heap snapshot comparison, check caches, listeners, globals.
- Native memory (Buffers, images) shows up in RSS, not in the JS or PHP heap.

> [!real] A daily 3 pm sales export loaded all rows into memory. 3 at once = OOMKilled. Streaming fixed it.

#### Senior follow-up
**"Short-term fix?"** Limit export concurrency with a queue. Don't just double the memory limit.

#### Practice task
Exports peak at 900 MB and settle at 250 MB each time. Where do you start?

> [!check] Peak allocation (streaming, concurrency), not leak hunting.

### A release with a schema change breaks writes. Can you just roll back? {mid, hot, id=11ocod}
**Key terms**
- **Rollback:** deploying the previous version of the code.
- **Roll forward:** fixing the problem with a new release instead.
- **Backward-compatible migration:** a schema change the previous code version can still work with.
- **Feature flag:** a runtime switch that turns code paths on or off without a deploy.

**Answer:** Only if **old code can handle the data the new code already wrote**. Stop the rollout → check compatibility → roll back code if safe. Otherwise **disable via feature flag** or **roll forward** with a fix.

> [!remember] You can reverse a car only if **the road behind you is still there**. If new code paved over it (new data formats), go forward.

#### How it works
- Prevention: expand/contract migrations, so DB changes are always backward compatible for one release.
- Feature flags decouple deploy from release.
- Never make destructive schema changes (drop or rename) in the same release as the code change.

> [!real] New code wrote `status='on_hold'`. Rolling back crashed the old code on an unknown enum value.

#### Senior follow-up
**"Down migrations?"** Rarely safe in production with live data. Plan roll-forward instead.

#### Practice task
The new version wrote a status the old code rejects. What must you check before rolling back?

> [!check] Whether such rows exist and will be read. Restore compatibility first.

### Users get logged out when they hit a different replica. How do you debug? {mid, id=1mfw28}
**Key terms**
- **Session cookie signing/encryption:** the server signs or encrypts the cookie with a secret key (`APP_KEY`, `SECRET_KEY_BASE`). Another server with a different key rejects it.
- **Configuration drift:** servers that should be identical end up with different settings.

**Answer:** Log the replica ID + a safe session reference per request. If failures **alternate by replica**, compare configs: **session store**, **APP_KEY / signing secret**, cookie domain, clock.

> [!remember] Two security guards with **different stamp patterns**: your pass works with one, gets rejected by the other.

#### How it works
- Different `APP_KEY` / `SECRET_KEY_BASE` → cookies signed by A are invalid on B.
- Local file sessions → B has no session.
- Cookie `Domain`/`Secure` mismatch across hosts.

> [!real] A new replica launched from an old image with a different encryption key logged out 1/3 of all requests.

#### Senior follow-up
**"Key rotation without logouts?"** Support previous keys for decryption (Laravel `APP_PREVIOUS_KEYS`).

#### Practice task
A accepts the cookie and B rejects its signature. Same store. Next?

> [!check] Compare the signing/encryption keys and deploy history on A vs B.

## Data & Concurrency

### Two shoppers see "1 left". How do you guarantee one reservation? {senior, hot, id=128wa3}
**Key terms**
- **Oversell:** selling more units than exist, caused by concurrent purchases.
- **Conditional (atomic) update:** `UPDATE ... SET qty = qty - 1 WHERE qty > 0`, where the check and the change happen in one statement.
- **Affected rows:** how many rows an `UPDATE` changed (1 = success, 0 = sold out).

**Answer:** Let the **database decide atomically**: `UPDATE stock SET qty = qty - 1 WHERE id = ? AND qty > 0` → check **affected rows** → insert the reservation in the **same transaction**. Add an idempotency key for retries.

> [!remember] **Musical chairs**: two people can run for the last chair, but **only one can sit**. The chair (DB row) decides, not the runners.

#### How it works
- 1 row affected → won. 0 → sold out.
- High contention (flash sales) → a Redis counter or queue in front, but keep the DB constraint as the source of truth.

> [!real] Ticketing (BookMyShow-style), flash sales, coupon redemptions.

#### Senior follow-up
**"Hold for 10 minutes?"** A reservation with `expires_at` plus a sweeper that releases expired holds.

#### Practice task
Two attempts, qty 1. Affected rows, final qty, reservations?

> [!check] 1 and 0. Qty 0. One reservation.

### A cron lock was used, but reminders still went out twice. Why? {mid, hot, id=6eleaf}
**Key terms**
- **Distributed lock:** a lock shared across servers (Redis, DB) so only one process runs a task at a time.
- **Idempotency:** performing an operation more than once has the same effect as once.
- **Exactly-once vs at-least-once:** exactly-once delivery is not achievable over a network. At-least-once delivery plus idempotent handling is the practical equivalent.

**Answer:** A lock stops **two runs at the same time**. It doesn't stop a **retry after a crash** from resending. Store **one delivery record per (user, reminder, period)** and use the provider's idempotency.

> [!remember] A lock is "**only one cook in the kitchen**". It doesn't stop the next cook from **cooking the same dish again** if nobody wrote "done".

#### How it works
- `UNIQUE(user_id, reminder_type, period)` → insert before sending, so a duplicate insert fails.
- Crash between send and mark-sent → ambiguous → provider idempotency key or a status lookup.

> [!real] Workers restarted mid-run during a deploy and customers got two "your bill is due" SMS.

#### Senior follow-up
**"Exactly once?"** Not possible over a network. At-least-once + idempotent receiver = effectively once.

#### Practice task
The provider accepted, then the worker crashed before marking sent. What prevents a duplicate?

> [!check] A provider idempotency key or a lookup of the provider's outcome.

### Add a required column to a 50M-row table with live writes. {senior, id=1k982b}
**Key terms**
- **Online schema change:** altering a table without blocking reads and writes (Postgres `NOT VALID` constraints, MySQL `ALGORITHM=INPLACE`, gh-ost).
- **Backfill:** filling the new column for existing rows in batches.
- **Replica lag:** how far a read replica is behind the primary.

**Answer:** **Expand → backfill → contract.** Add nullable → deploy writers → backfill in **small, resumable batches** (watch locks and replica lag) → verify no nulls → add NOT NULL.

> [!remember] **Repainting a motorway lane by lane** while traffic keeps moving. Never close the whole road.

#### How it works
- Batches of 1–10k rows by ID range, with sleeps in between.
- Checkpoint the last ID. Make it idempotent (`WHERE new_col IS NULL`).
- Postgres: `ADD CONSTRAINT ... NOT VALID` then `VALIDATE CONSTRAINT` (lighter lock).

> [!real] A one-shot `UPDATE` on 50M rows locked the table and lagged replicas by 40 minutes.

#### Senior follow-up
**"Monitoring during backfill?"** Replica lag, lock waits, p99 of the main queries. Pause automatically if thresholds are crossed.

#### Practice task
Checkpoint at 20,000 and a crash mid-batch. Resume where?

> [!check] After 20,000. The `IS NULL` filter makes the replay safe.

### Migrate orders to a new database while customers keep editing. {senior, id=1vzi13}
**Key terms**
- **Snapshot:** a consistent copy of the data as of one point in time.
- **CDC (Change Data Capture):** reading the database's change log (MySQL binlog, Postgres WAL) to stream every insert, update and delete (Debezium, AWS DMS).
- **Cutover:** the moment traffic switches from the old database to the new one.

**Answer:** **Snapshot + change data capture (CDC).** Take a consistent snapshot with its log position → copy → **replay changes from that position** (Debezium, DMS) → verify → cut over (dual-read or brief write freeze).

> [!remember] **Moving house while still living there**: move the furniture (snapshot), then **forward your mail** (CDC) until the day you switch addresses.

#### How it works
- Verify: counts + checksums or sampled comparisons at the same watermark.
- Cutover: stop writes briefly, or dual-write behind a flag, then switch reads.
- Rollback plan: keep reverse replication for a while.

> [!real] MySQL → Postgres migrations at large companies use exactly this (AWS DMS, Debezium + Kafka).

#### Senior follow-up
**"Why not dual-write from the app?"** Two writes can't be atomic. One fails, they drift. CDC is more reliable.

#### Practice task
Order 42 is edited after its snapshot row was copied. What updates the destination?

> [!check] The change stream after the snapshot position.

## Scaling & Design

### Traffic will be 10× on Friday's sale. How do you prepare? {senior, hot, id=1wdmxq}
**Key terms**
- **Capacity planning:** estimating the load each component must handle and confirming it can.
- **Load test:** generating synthetic traffic to find limits before real users do.
- **Load shedding:** deliberately rejecting or disabling low-priority work to protect critical paths.

**Answer:** Turn traffic into **numbers for the critical path** (checkouts/s, stock writes/s, payment calls/s) → **load test with realistic hot items** → find the first bottleneck → add **limits, queues and feature shedding**.

> [!remember] Planning a **wedding**: don't count guests, count **plates the kitchen can serve per minute**, then plan the queue.

#### How it works
- Pre-scale (autoscaling is too slow for spikes), warm caches.
- Virtual waiting room for extreme spikes.
- Turn off non-essential features (recommendations, reviews).
- Make sure payment gateway rate limits are raised.

> [!real] Big Billion Days / Black Friday teams run "game days" weeks before.

#### Senior follow-up
**"Hot item skew?"** One popular product row becomes a lock hotspot. Shard the inventory counter or pre-allocate.

#### Practice task
2,000 visits/s, 5% checkout, 3 stock writes per checkout. Writes/s?

> [!check] 2,000 × 0.05 × 3 = 300 writes/s, before retries.

### A 1M-row CSV export times out. Design it. {mid, hot, id=10gj8a}
**Key terms**
- **Asynchronous job:** work done by a background worker while the client checks status later.
- **Consistent snapshot:** reading all rows as they were at one moment (a `REPEATABLE READ` transaction), even while others update them.
- **Signed URL:** a time-limited download link.

**Answer:** **Async job**: `POST /exports` → 202 + job ID → worker **streams** rows from a **consistent snapshot** to S3 → status `ready` → **signed download URL**.

> [!remember] Ordering a **custom cake**: you get a receipt, they bake it in the back, and **call you when it's ready**.

#### How it works
- Snapshot: `REPEATABLE READ` transaction or a read replica at a point in time, so "as of 9 am" is accurate.
- Stream with a cursor. Never load everything.
- Notify by email or in-app. The file expires after N days.

> [!real] Every serious admin panel (Shopify, Stripe Dashboard) does exports this way.

#### Senior follow-up
**"Same export requested twice?"** Dedupe by (user, filters, cutoff) and return the existing job.

#### Practice task
A row is updated at 9:05 before the exporter reaches it. Which value?

> [!check] The 9:00 version, from the snapshot.

### How does a notification feed catch up after reconnecting? {mid, id=39jm6c}
**Key terms**
- **Cursor:** a position marker ("after ID 10") used to fetch what comes next.
- **WebSocket / SSE:** persistent connections for server push. SSE (Server-Sent Events) is one-way and has built-in `Last-Event-ID` resume.
- **Deduplication:** discarding copies of an item already received.

**Answer:** Store notifications with an **ordered ID per user**. On reconnect the client sends its **last seen cursor** → fetch everything after it → **dedupe** against live pushes.

> [!remember] **Missed episodes**: tell the app "I last watched episode 10" and it plays 11–15. It doesn't skip to the live show.

#### How it works
- WebSocket/SSE = the "something new" signal. REST `GET /notifications?after=10` = the source of truth.
- SSE has `Last-Event-ID` built in.

> [!real] Slack, WhatsApp and every chat app sync like this after you go through a tunnel.

#### Senior follow-up
**"Offline for a week?"** Cap the catch-up and show "you have 500+ updates" with pagination.

#### Practice task
Last seen 10, fetch 11–15, then 15 arrives live. What shows?

> [!check] 11–15, each once.

### A dependency takes 10 s but checkout has a 2 s budget. What do you do? {senior, hot, id=1fbvx8}
**Key terms**
- **Timeout:** the maximum time to wait for a dependency.
- **Deadline propagation:** passing "time remaining" down to each call instead of giving every call a fixed timeout.
- **Circuit breaker:** after repeated failures, stop calling a dependency for a while and fail fast.
- **Fallback:** a predefined alternative response when a dependency is unavailable.

**Answer:** **Timeouts within the remaining budget**, a **fallback** (cached quote, flat rate, "shipping confirmed later"), a **circuit breaker**, and retry only if time remains.

> [!remember] Waiting for a slow friend before ordering dinner: **after 2 minutes, order anyway** and they join later.

#### How it works
- Deadline propagation: each call gets "time left", not a fixed 5 s.
- Circuit breaker: after N failures, stop calling for a while and use the fallback right away.
- Bulkhead: cap concurrent calls so one slow dependency can't use every worker.

> [!real] Shipping-rate, tax and fraud APIs are classic slow dependencies at checkout.

#### Senior follow-up
**"Retry storms?"** Exponential backoff + jitter + a retry budget (for example at most 10% extra traffic).

#### Practice task
1.6 s gone, a retry needs 700 ms, budget 2 s. Retry?

> [!check] No. Only 400 ms remain, so use the fallback.

## Security Scenarios

### An API key was pushed to a public GitHub repo. First move? {mid, hot, id=jcpbq4}
**Key terms**
- **Credential leak:** a secret (API key, password) exposed somewhere untrusted.
- **Revoke vs rotate:** disable the old credential vs replace it with a new one (rotation includes revoking the old).
- **Secret scanning:** tools that detect secrets in commits (GitHub push protection, gitleaks).

**Answer:** **Revoke/rotate it immediately**. Assume it's compromised (bots scan GitHub within minutes). Then deploy the new key, check audit logs for misuse, and clean the history.

> [!remember] You lost your house key. **Change the lock first.** Searching for the old key comes second.

#### How it works
1. Rotate → deploy the new key → revoke the old one.
2. Audit provider logs for the exposure window.
3. Remove from history (git filter-repo) and invalidate forks/caches. It's already copied, though.
4. Prevent: secret scanning (GitHub push protection, gitleaks pre-commit).

> [!real] Leaked AWS keys get used for crypto mining within minutes. Huge bills.

#### Senior follow-up
**"Postmortem action?"** Short-lived credentials (OIDC from CI to the cloud) instead of static keys.

#### Practice task
The new key is deployed, but the old key still works. What's left?

> [!check] Revoke the old key, confirm traffic on the new one, keep the evidence.

### Login failures spike from many IPs (credential stuffing). Respond? {mid, id=ox1qst}
**Key terms**
- **Credential stuffing:** attackers trying username/password pairs leaked from **other** sites, hoping users reused them.
- **Brute force:** guessing many passwords for one account.
- **MFA (Multi-Factor Authentication):** requiring a second proof (OTP, app, security key) beyond the password.

**Answer:** **Layered defence**: rate limit per account **and** per IP, adaptive challenges (CAPTCHA), MFA, breached-password checks, bot detection. Avoid hard lockouts, because attackers can lock real users out.

> [!remember] A **nightclub**: slow down people trying many names (per account), people trying many doors (per IP), and ask suspicious ones for **extra ID** (MFA/CAPTCHA).

#### How it works
- Watch login **success** rate too, so you don't block real users.
- Offices share one IP (NAT). IP-only limits hurt them.
- Notify users of suspicious logins.

> [!real] Credential stuffing uses leaked password lists from other sites. Very common against e-commerce and streaming.

#### Senior follow-up
**"Long-term?"** Passkeys/WebAuthn remove passwords from the equation.

#### Practice task
One account attacked from many IPs vs many employees on one office IP. What distinguishes them?

> [!check] Per-account failure patterns. IP-only limits would hurt the office.

## Team & Behavioural

### Tell me about a time your first diagnosis was wrong. {mid, hot, id=xc4nav}
**Key terms**
- **STAR method:** structure behavioural answers as **S**ituation, **T**ask, **A**ction, **R**esult.
- **Root-cause analysis:** finding the underlying reason for a failure, not just the first visible symptom.

**Answer:** Use **STAR**, focused on **evidence**: the symptom → your hypothesis → **the observation that proved it wrong** → the real cause → the fix you verified → what you changed afterwards.

> [!remember] A **detective story**: the interviewer wants the **clue that changed your mind**, not just the ending.

#### How it works
- Situation (1 line) → Task → Action (most detail: what you measured) → Result (a real number).
- Show humility + method: "I assumed X, the trace showed Y."
- Never invent metrics. "About" is fine if honest.

> [!real] "I blamed the DB for slow checkout; traces showed 800 ms in a shipping API. Added a timeout + cache, p95 went from 2.1 s → 400 ms. Since then I trace before guessing."

#### Senior follow-up
**"What would you do differently?"** Have a learning ready: added an alert, a runbook, or a test.

#### Practice task
Rehearse a one-minute answer. A friend interrupts: "What ruled that out?"

> [!check] You can name the concrete trace, log or experiment.

### Two engineers disagree on a technical approach. How do you resolve it? {basic, id=zevcl9}
**Key terms**
- **ADR (Architecture Decision Record):** a short document recording a decision: context, options considered, the decision and its consequences.
- **Disagree and commit:** voicing disagreement, then fully supporting the final decision.

**Answer:** Agree on the **requirements first** (freshness, latency, cost) → run a **small experiment** → decide with data → **write it down** (an ADR) with the condition that would make you revisit it.

> [!remember] Two cooks argue about salt. **Agree what the dish should taste like**, then **taste both versions**.

#### How it works
- ADR: context, options, decision, consequences.
- Disagree and commit once decided.
- Escalate only on deadlock, with both options written up fairly.

> [!real] Caching checkout totals saved 60 ms but sometimes charged old prices. Requirement "exact price" → no cache on the charge path.

#### Senior follow-up
**"If you're overruled?"** Commit fully, and record the risk and the metric to watch.

#### Practice task
A prototype saves 60 ms but sometimes charges an old price. Exact price is required. Decision?

> [!check] No cache on the charge path. Estimates can be cached if the final amount is confirmed.

### Deadline pressure: polish vs correctness. How do you negotiate scope? {basic, id=1iij91}
**Definitions**
- **Scope:** the set of features committed for a release.
- **Scope negotiation:** agreeing what to cut or defer to meet a deadline, based on customer impact and risk rather than effort alone.
- **Must-have invariant:** a behaviour that must never break, such as charging a customer once.

**Answer:** Keep correctness (duplicate-charge protection) and defer polish (a styled receipt). Explain the impact of each option, and give the deferred work an owner and a date.

> [!remember] Moving house in a hurry: **the fridge must work**. The curtains can come next week.

#### How it works
- Offer options with consequences, not just "no".
- Make the deferred work a ticket with an owner and a date.
- Define the acceptance test for the critical part.

> [!real] "We ship a plain receipt Friday; the styled one next sprint. Before launch we'll replay a timed-out checkout and show exactly one charge."

#### Senior follow-up
**"Tech debt?"** Track it visibly and tie it to risk or cost, not to taste.

#### Practice task
A two-sentence update for the PM with one trade-off and one acceptance test.

> [!check] For example: "Plain receipt now, styled next sprint. We'll demo a timed-out checkout producing one charge."
