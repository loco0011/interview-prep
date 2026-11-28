---
id: performance
title: Performance
short: Performance
color: #14b8a6
blurb: Use traces, query plans and browser timings to decide which change will help customers.
---

## Cheatsheet
- Measure the slow step on the customer's critical path.
- Concurrent resource use is approximately arrival rate times holding time in steady state.
- Measure arrivals and completions separately when queues can grow.

## Backend

### The team has one day to speed up checkout. How do you choose the first change? {mid, hot, id=14i8is}
Define a user-visible latency target, capture representative slow traces and find the longest work on the critical path. Change one thing and rerun the same workload. Compare errors and throughput as well as latency.

#### Practice task
Checkout takes 800 ms, including 600 ms waiting on shipping. What is the most you can save by perfecting everything else?

> [!check] At most 200 ms if the steps are sequential. Shipping alone already exceeds a 500 ms target.

### Which catalog fields would you cache on a product page, and for how long? {mid, hot, id=m7f5d8}
Set freshness budgets separately. Descriptions can often tolerate stale reads, while stock and payable price require stronger checks at reservation and checkout. Scope cache keys to all inputs that change the response.

#### Practice task
Two regions display different prices for the same SKU. What must the cache key and checkout include?

> [!check] Include the relevant pricing region or price-list version in the cache identity. Recalculate or verify the approved quote when charging.

### A bestseller's cache entry expires and 2,000 requests hit the database. How do you stop the spike? {senior, id=1awxor}
Coalesce concurrent refreshes for the same key. When the freshness contract allows it, serve the previous value while one caller refreshes. Spread expiries across unrelated keys with jitter.

#### Practice task
All requests target exactly one expired key. Which change directly reduces duplicate refreshes, jitter or coalescing?

> [!check] Coalescing limits the identical refresh work. Jitter helps when many different keys expire together.

### Pool wait is high, but increasing connections makes SQL slower. How would you size the pool? {mid, id=wofq1o}
Measure how long each request holds a connection and how many queries the database can run efficiently. Limit total connections across replicas and shorten transactions. Bound waiting time to prevent an unbounded request queue.

#### Practice task
At 200 requests per second and 50 ms holding one connection per request, estimate average concurrent use.

> [!check] About ten connections on average. Bursts, variance and database headroom determine a reasonable tested cap.

### A mobile endpoint returns 2 MB of orders to display ten rows. Where would you cut latency? {mid, hot, id=1h8w1d}
Page the data at the query boundary and project only fields the screen uses. This reduces database work, serialization, transfer and parsing. Measure the endpoint and client on a representative network.

#### Practice task
The client slices ten rows from 1,000 after downloading them. Which costs disappear if you only change the client slice?

> [!check] The database read, serialization and transfer have already happened. Apply the limit before those steps.

## Database

### A query returns 20 invoices but reads a million rows. What would convince you an index helps? {mid, hot, id=tw4lhl}
Inspect the actual plan on representative data in a safe environment. Compare estimated and actual rows, filter selectivity, sort costs and buffers. Match the index to the query and measure its write overhead.

#### Practice task
The query filters by account and orders by creation time. Sketch a candidate index and the plan change you expect.

> [!check] Start with account ID followed by creation time, with a tie-breaker if needed. Look for an ordered range scan that stops near the requested limit.

### Page 8,000 is slow and sometimes repeats rows. How would a cursor improve the contract? {senior, hot, id=1fa7b2}
Offset pagination may scan past many rows and shifts under inserts. Use a stable total order such as descending (created_at, id), plus an index and a cursor containing both values. State whether the feed is live or snapshot-based.

#### Practice task
Two posts share a timestamp and the page ends at ID 42. For descending IDs, which tied rows come next?

> [!check] Tied rows with IDs below 42, followed by older timestamps. A timestamp-only cursor can skip tied rows.

## Frontend

### A mobile product page feels slow to appear, sluggish to tap and jumpy. Which signals separate those problems? {mid, hot, id=1lzf3m}
Largest Contentful Paint measures when the largest eligible content appears. Interaction to Next Paint reflects responsiveness, and Cumulative Layout Shift reflects unexpected movement. Inspect real-user data by device, then reproduce the weakest signal in a trace.

#### Practice task
The hero arrives late, a click waits behind a long task and an ad expands above the button. Match each symptom to a metric.

> [!check] Hero to LCP, delayed interaction to INP, unexpected movement to CLS.

### The checkout bundle includes a report editor used only by staff. How would you remove its startup cost? {mid, hot, id=zm4i4v}
Inspect bundle composition and split the editor at its route or feature boundary with a dynamic import. Verify the initial checkout network trace and guard against moving a long waterfall onto the editor's first interaction.

#### Practice task
Which two network traces would verify both the saving and the trade-off?

> [!check] A cold checkout load should omit the editor chunk. Opening the editor should fetch it with acceptable delay.

### A tiny thumbnail downloads the original 4,000-pixel photo. What should the browser receive? {basic, id=72ppuq}
Offer responsive image candidates and accurate sizes for the layout. Choose sensible formats and reserve dimensions to avoid shifts. Prioritize an above-the-fold hero and lazy-load genuinely offscreen images.

#### Practice task
A slot is 300 CSS pixels wide on a device with pixel ratio two. Which nearby source width would you offer?

> [!check] About 600 physical pixels, alongside other candidates for different displays.

### A table with 10,000 rows scrolls poorly even after the query is fast. What does virtualization save? {mid, hot, id=d3w3yh}
Render only the visible rows plus a small overscan. Keep selection and edits keyed by row ID outside recycled row components. Account for keyboard focus and accessible navigation when rows unmount.

#### Practice task
A 600-pixel viewport shows 30-pixel rows. Add five overscan rows above and below. Roughly how many rows mount?

> [!check] Around 30 rows in the middle of the list, including 20 visible rows. The full dataset can remain loaded separately.

### A grid reads widths after each style change. Why does the browser perform repeated layout? {senior, id=e90ekh}
Reading geometry after a layout-affecting write can force the browser to calculate layout immediately. Collect measurements together, compute changes and batch writes. Verify the reduction in forced layouts in a performance trace.

#### Practice task
Reorder read A, write A, read B, write B when both reads need the original sizes.

> [!check] Read A and B first, then write A and B. Both measurements see the intended original layout.

## Load Testing

### Your load test reports great latency while production queues grow. What workload might the test be missing? {senior, id=1s1584}
A fixed set of clients waiting for replies sends fewer requests as the service slows. To model independent arrivals, drive the intended arrival rate and record offered load, completions, errors and queue growth. Use realistic data skew.

#### Practice task
Send 500 requests per second while completing 450 per second for one minute with no rejections. Estimate the backlog increase.

> [!check] About 3,000 outstanding requests. Reporting latency only for completed work hides the accumulating queue.

### Average latency stays at 100 ms while some buyers wait seconds. Which measurement would you take to the interview? {mid, id=132zu7}
Report a latency distribution tied to a route, window and load. Compare p50 with p95 or p99 alongside completed throughput and failures. Keep enough samples for tail measurements to be meaningful.

#### Practice task
In 1,000 requests, 980 take 50 ms and 20 take two seconds. Estimate the median and nearest-rank p99.

> [!check] Median is 50 ms. The 990th sorted observation is two seconds, so p99 exposes the slow group.
