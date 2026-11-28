---
id: scenarios
title: Scenario-Based
short: Scenarios
color: #ec4899
blurb: Work through incidents, data migrations and release decisions with concrete evidence.
---

## Cheatsheet
- During an incident, compare one affected request with a healthy one.
- At cutover, know which versions can read what has already been written.
- A retry can follow a successful side effect. Give the operation a durable identity.

## Production Incidents

### Checkout p99 jumps from 300 ms to 4 seconds while the median stays flat. What do you inspect first? {senior, hot, id=19az3h}
Identify affected routes, regions and customers, then inspect slow traces against healthy ones from the same interval. A stable median can hide one overloaded shard or dependency. Mitigate the affected path and measure tail recovery.

#### Practice task
Slow traces all wait on connections to shard B. Pick one confirming metric and one reversible mitigation.

> [!check] Check shard B's pool wait and active sessions. Pause competing batch work if it is consuming those connections, then watch p99.

### A container dies at its memory limit every afternoon. How would you distinguish a leak from a daily workload spike? {senior, hot, id=msz854}
Align memory with traffic, job starts and restarts. A spike that recedes after a report finishes points to peak working set. A rising baseline after equivalent completed work suggests retained objects. Inspect heap and native memory separately.

#### Practice task
Three exports peak at 900 MB and settle at 250 MB each time. Would you start with leak hunting or peak allocation?

> [!check] Start with the export's peak working set. Stream or limit concurrency, then verify the peak under the same load.

### A release breaks writes after a schema change. What makes a rollback safe? {mid, hot, id=11ocod}
Stop the rollout, identify which app and schema combinations can read and write current data, and contain the failing path. Roll back code when compatible. If old code cannot handle newly written rows, disable the feature or roll forward with a compatible fix.

#### Practice task
The new version writes a status the old reader rejects. What must you check before routing traffic back?

> [!check] Determine whether such rows already exist and whether the old reader will encounter them. Restore compatibility before reverting traffic.

### Users stay logged in on one replica but get signed out after the next request. What evidence do you collect? {mid, id=1mfw28}
Correlate a safe session reference and replica ID across requests. Check shared session storage, signing keys, expiry and cookie settings. Alternating failures by replica point toward configuration or state differences.

#### Practice task
A accepts a cookie and B rejects its signature. Both read the same session store. Where do you look next?

> [!check] Compare the signing or encryption key configuration and rollout history on A and B.

## Data & Concurrency

### Two shoppers both saw one concert ticket left. How do you guarantee a single reservation? {senior, hot, id=128wa3}
Let the database decide with a conditional write such as decrementing stock only when it is positive. Check the affected row count and save the winning reservation in the same transaction. Use a unique request key for retries.

#### Practice task
Run two attempts against quantity one. Specify affected rows, final quantity and reservation count.

> [!check] One update affects one row and the other zero. Final stock is zero and exactly one reservation commits.

### A nightly reminder runs twice after a worker restart. Why was a cron lock insufficient? {mid, hot, id=6eleaf}
A lock can prevent overlap yet still allow a retry after the first run sent its message. Persist one delivery identity per recipient and reminder period. Use the provider's idempotency support or reconcile ambiguous sends.

#### Practice task
The provider accepts the email and the worker crashes before marking sent. Which fact can prevent a duplicate on retry?

> [!check] A provider-recognized operation key or retrievable provider outcome can resolve the uncertainty. A local sent flag alone leaves a gap.

### How do you add a required field to 50 million rows while writes continue? {senior, id=1k982b}
Expand the schema compatibly, deploy writers for the new field and backfill in bounded, restartable batches. Monitor lock time and replica lag. Verify old writers are gone and nulls are cleared before tightening the constraint.

#### Practice task
A batch checkpoints ID 20,000 and crashes halfway through the next transaction. Where does it resume?

> [!check] Resume after the last committed checkpoint. Updating only rows still needing the field makes replay safe.

### You must migrate orders while customers can still edit them. How do you keep changes made during the copy? {senior, id=1vzi13}
Start from a consistent snapshot with a corresponding change-log position. Copy it, replay later changes in order per record and compare counts plus sampled values at a common watermark. Plan how writes and rollback work at cutover.

#### Practice task
Order 42 is edited after its snapshot row was copied. Point to the step that updates the destination.

> [!check] The change stream after the snapshot position carries the edit. Verify the destination version before cutover.

## Scaling & Design

### A sale starts Friday and traffic could rise tenfold. Which capacity question would you answer first? {senior, hot, id=1wdmxq}
Translate traffic into checkout attempts, inventory writes and downstream calls per second. Load-test the critical path with realistic hot items. Set admission limits around the slowest scarce resource and shed optional work first.

#### Practice task
Expect 2,000 visits per second, 5% checkout and three stock writes per checkout. Estimate write demand.

> [!check] About 300 stock writes per second before retries. Test skew toward the most popular item too.

### A million-row CSV keeps timing out, and users expect the report as of 9 a.m. What would you build? {mid, hot, id=10gj8a}
Accept an asynchronous export job, capture a consistent snapshot or equivalent versioned cutoff and stream rows into a temporary object. Publish the completed file atomically and authorize the download. A timestamp filter alone misses later edits to older rows.

#### Practice task
A row is updated at 9:05 before the exporter reaches it. Which value belongs in the report?

> [!check] The version visible at 9 a.m. A consistent snapshot or historical version source must supply it.

### A user reconnects after missing five notifications. How does a live feed catch up? {mid, id=39jm6c}
Persist notifications with a stable per-user ordering key. A live channel announces updates, and reconnect requests resume after the last processed cursor. Deduplicate overlap between catch-up and live delivery.

#### Practice task
A client last saw 10, fetches 11–15 and receives 15 again live. What should appear?

> [!check] Five new items, 11 through 15, each once.

### The shipping-rate provider takes ten seconds, but checkout has a two-second deadline. What can checkout promise? {senior, hot, id=1fbvx8}
Set a dependency timeout within the remaining request budget and cap concurrent calls. Use a documented fallback, such as a still-valid quote or pending shipping confirmation. Retry only safe operations within budget.

#### Practice task
At 1.6 seconds elapsed, a retry needs at least 700 ms. Should the handler start it under a two-second deadline?

> [!check] Only 400 ms remain. Take the defined fallback or pending path and release resources.

## Security Scenarios

### A production API credential appeared in a public repository. What is the first operational decision? {mid, hot, id=jcpbq4}
Treat the exposed credential as compromised. Revoke or rotate it promptly, migrate legitimate consumers and inspect provider audit logs for use during exposure. Removing repository history alone leaves an active credential usable.

#### Practice task
A new key is deployed, but the old key still authenticates. What remains before containment is complete?

> [!check] Revoke the exposed key and confirm legitimate traffic works on the replacement. Preserve relevant evidence for investigation.

### Login failures surge from many networks. How do you protect accounts while keeping legitimate users moving? {mid, id=ox1qst}
Inspect per-account and aggregate failure patterns. Combine bounded throttling, adaptive challenges and MFA with monitoring of legitimate sign-in success. Hard account lockouts can let third parties deny access to users.

#### Practice task
Compare failures against one account from many IPs with many valid employees signing in from one office. Which signal distinguishes them?

> [!check] Account-focused failures reveal pressure on the first account. An IP-only limit risks penalizing the office's shared network.

## Team & Behavioural

### Tell me about a bug where your first diagnosis was wrong. What changed your mind? {mid, hot, id=xc4nav}
Use a real incident. Name the user-visible symptom, your first hypothesis, the observation that contradicted it and the fix you personally verified. Give an actual outcome or explain what evidence was available.

#### Practice task
Rehearse a one-minute answer. Have a partner interrupt with “Which observation ruled that out?”

> [!check] A strong answer names a concrete trace, measurement or reproduction and connects it to the next decision. Keep invented metrics out of the story.

### Two engineers disagree about caching checkout totals. How would you decide and document the trade-off? {basic, id=zevcl9}
Agree on freshness and latency requirements first. Compare proposals with a small experiment that includes a price update during checkout. Record the decision, evidence and condition that would make the team revisit it.

#### Practice task
A prototype saves 60 ms but occasionally charges an outdated price. State your decision under an exact-price requirement.

> [!check] Keep authoritative pricing on the charge path. The cache may still serve estimates if the buyer confirms the final amount.

### A deadline forces a choice between polished receipts and duplicate-charge protection. How do you negotiate scope? {basic, id=1iij91}
Explain the customer consequence of each omission, protect the money-moving invariant and offer a smaller releasable feature. Assign ownership for deferred work and agree on a release check the team can demonstrate.

#### Practice task
Give a two-sentence update to a product manager with one delivery trade-off and one acceptance test.

> [!check] For example, ship a plain receipt this week and schedule the visual update. Before launch, replay a timed-out checkout and demonstrate one charge.
