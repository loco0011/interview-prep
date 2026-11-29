---
id: performance
title: Performance
short: Performance
color: #14b8a6
blurb: Measure first, then fix the biggest wait — backend, database, frontend and load testing.
---

## Cheatsheet
- **Measure → fix the biggest slice → measure again.** Never guess.
- **Little's Law:** things in the system = arrival rate × time each spends. 200 req/s × 50 ms = 10 busy connections.
- **Cache = a photocopy.** Decide how old a copy may be, per field.
- **Stampede:** one expired key, a thousand requests. Fix it by letting **one** refresh.
- **Core Web Vitals:** LCP = appears, INP = responds, CLS = stays still.
- **Report p95/p99, not averages.**

## Backend

### You have one day to make checkout faster. How do you pick what to fix? {mid, hot, id=14i8is}
**Key terms**
- **Critical path:** the sequence of steps that determines total request time. Speeding up anything else doesn't help.
- **Amdahl's law:** the speed-up from optimising one part is limited by how much of the total time that part takes.

**Answer:** **Trace real slow requests** → find the **longest step on the critical path** → fix that one → re-run the **same workload** and compare p95, errors and throughput.

> [!remember] A road trip is slow. Don't polish the car; find the **traffic jam**. Fixing a 1-minute stop can't save 1 hour.

#### How it works
- Amdahl's law: speeding up a 10% slice can save at most 10%.
- Tools: APM (Datadog, New Relic), OpenTelemetry traces, flame graphs.
- Parallelise independent calls. Cache stable data. Move non-critical work (emails, analytics) to queues.

> [!real] Checkout took 800 ms and 600 ms was the shipping API. Caching quotes for 5 min beat any code tuning.

#### Senior follow-up
**"How do you prove it helped?"** A before/after benchmark on the same data, then watch production p95 after the deploy.

#### Practice task
800 ms total, 600 ms shipping. Max saving by perfecting everything else?

> [!check] 200 ms.

### What would you cache on a product page, and for how long? {mid, hot, id=m7f5d8}
**Key terms**
- **TTL (time to live):** how long a cached item is valid.
- **Cache key:** the identifier for a cached value. It must include every input that changes the result.
- **Staleness:** how out-of-date a cached copy is allowed to be.

**Answer:** **Different TTLs per field.** Description and images: long (hours, CDN). Price: short, **keyed by region/price list**. Stock: very short or live. **Checkout always re-checks** price and stock from the source.

> [!remember] A **shop window display** can be a day old. The **price tag at the till** must be today's.

#### How it works
- Cache key = every input that changes the output: `product:{id}:{region}:{currency}:{priceListVersion}`.
- Patterns: cache-aside (most common), write-through, CDN with `stale-while-revalidate`.

> [!real] Two regions saw the same cached price because the key lacked the region. Customers in one region were charged differently.

#### Senior follow-up
**"Invalidation?"** Event-driven purge on update, plus a TTL as a safety net. Versioned keys avoid purge races.

#### Practice task
Two regions see different prices for one SKU. What must the key and checkout include?

> [!check] Region or price-list version in the key. Checkout re-verifies the quote.

### What is a cache stampede, and how do you prevent it? {senior, id=1awxor}
**Definition:** A **cache stampede** (also called *thundering herd* or *dog-piling*) happens when a popular cache entry expires and **many concurrent requests miss at the same time**, all recomputing the value and overloading the database.

**Answer:** Let only one request refresh the key (a lock or request coalescing) while others wait or receive the stale value (stale-while-revalidate). Add random jitter to TTLs so many keys don't expire together.

> [!remember] The **coffee machine runs out**: one person refills it while the rest wait. You don't want **2,000 people refilling** at once.

#### How it works
- Lock: `SET lock:key NX EX 5`. The winner rebuilds, the rest serve stale or wait briefly.
- Early refresh: refresh in the background before expiry (probabilistic early expiration).
- Jitter: TTL = 300 ± 30 s, so keys don't expire together.

> [!real] A bestseller's cache expired during a sale and the DB CPU hit 100% in seconds.

#### Senior follow-up
**"Which fix for one hot key?"** Coalescing. Jitter only helps when **many different** keys expire together.

#### Practice task
All requests hit one expired key. Jitter or coalescing?

> [!check] Coalescing.

### How do you size a DB connection pool? {mid, id=wofq1o}
**Key terms**
- **Connection pool:** a set of reusable open DB connections.
- **Little's Law:** L = λ × W. The average number of items in a system = arrival rate × average time each spends.
- **Pool wait (acquire time):** how long a request waits to get a free connection.

**Answer:** Use **Little's Law**: connections needed ≈ requests/s × seconds each holds a connection. Add burst headroom, and cap the **total across all replicas** below what the DB handles well. Bigger isn't faster.

> [!remember] A **car wash with 10 bays**: adding 50 more queue lanes doesn't wash cars faster. It only jams the exit.

#### How it works
- 200 req/s × 0.05 s = 10 connections on average.
- A good starting point for Postgres: about `cores × 2` active connections, then test.
- Shorten transactions (no HTTP calls inside them). Set a pool **acquire timeout**.

> [!real] Raising the pool from 20 to 100 made SQL slower due to lock and CPU contention. Fixing a slow query reduced the hold time instead.

#### Senior follow-up
**"Serverless?"** Use a proxy (RDS Proxy, PgBouncer), because each function instance opens its own connections.

#### Practice task
200 req/s, 50 ms hold. Average connections?

> [!check] About 10.

### An API returns 2 MB to show 10 rows. What do you fix? {mid, hot, id=1h8w1d}
**Key terms**
- **Over-fetching:** returning more data than the client uses.
- **Pagination:** returning results in pages (`LIMIT` + cursor).
- **Projection:** selecting only specific columns instead of `SELECT *`.

**Answer:** **Paginate and select only the needed fields on the server.** Slicing on the client doesn't save the DB, serialization or network costs, which have already happened.

> [!remember] Ordering the **whole menu** to eat one dish, then throwing the rest away.

#### How it works
- `LIMIT 10` + cursor. `SELECT id, total, status` instead of `SELECT *`.
- Compression (gzip/brotli), but less data is better than compressed data.
- GraphQL or sparse fieldsets (`?fields=id,total`) for flexible clients.

> [!real] A mobile order list on 3G went from 6 s to 400 ms after server-side pagination.

#### Senior follow-up
**"Over-fetching in GraphQL?"** Query cost limits, and DataLoader for N+1 problems in resolvers.

#### Practice task
The client slices 10 of 1,000. What did you not save?

> [!check] DB read, serialization and transfer. All of it.

## Database

### How do you prove an index will help a slow query? {mid, hot, id=tw4lhl}
**Key terms**
- **Query plan:** the database's chosen strategy for running a query (which indexes, join methods, sort).
- **`EXPLAIN ANALYZE`:** runs the query and shows the actual plan with real row counts and timings.
- **Selectivity:** the fraction of rows a condition matches. Low fractions benefit most from an index.

**Answer:** **`EXPLAIN ANALYZE`** on realistic data. Look at **rows read vs rows returned**, seq scans and sorts. Add an index matching **filter columns then sort column**, then compare the plans. Remember: every index slows writes.

> [!remember] Reading every page of a book to find "invoice" vs **using the index at the back**.

#### How it works
```sql
EXPLAIN ANALYZE SELECT * FROM invoices
WHERE account_id = 7 ORDER BY created_at DESC LIMIT 20;
CREATE INDEX ON invoices (account_id, created_at DESC);
```
- Good plan: Index Scan, about 20 rows read, no Sort node.

> [!real] Reading 1M rows for 20 results → after the composite index, 20 rows and 2 ms.

#### Senior follow-up
**"Covering index?"** Add the selected columns (`INCLUDE (...)` in Postgres) so it's an index-only scan.

#### Practice task
Filter by account and order by creation time. Index and expected plan?

> [!check] `(account_id, created_at)`. An ordered index range scan that stops near the limit.

### Offset vs cursor (keyset) pagination? {senior, hot, id=1fa7b2}
**Definitions**
- **Offset pagination:** `LIMIT 20 OFFSET 8000`. The database still reads and discards the first 8,000 rows, and inserted or deleted rows shift the pages.
- **Cursor (keyset) pagination:** `WHERE (created_at, id) < (:last_ts, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`. It continues **after the last row seen** using an index.
- **Key difference:** offset is simple and allows jumping to page N, but gets slow and unstable on big or changing data. A cursor is fast and stable, but only supports next and previous pages.

> [!remember] Offset = "**skip the first 80,000 people** in the queue" (you still count them). Cursor = "**start after the person in the red hat**".

#### How it works
- Needs a unique tie-breaker (`id`) and a matching index.
- The cursor is opaque base64 of `(created_at, id)`.
- Trade-off: no "jump to page 500".

> [!real] Infinite feeds (Twitter, Instagram) and Stripe/Slack APIs all use cursors.

#### Senior follow-up
**"Why the tie-breaker?"** Rows with the same timestamp would be skipped or repeated.

#### Practice task
Two posts share a timestamp and the page ends at ID 42 (desc). What comes next?

> [!check] Tied rows with ID < 42, then older timestamps.

## Frontend

### What are Core Web Vitals? {mid, hot, id=1lzf3m}
**Definition:** **Core Web Vitals** are Google's three user-experience metrics, measured on real users:
- **LCP (Largest Contentful Paint):** when the largest visible element (hero image, heading) has rendered. Good ≤ 2.5 s.
- **INP (Interaction to Next Paint):** how long the page takes to visually respond to user interactions. Good ≤ 200 ms.
- **CLS (Cumulative Layout Shift):** how much visible content moves unexpectedly. Good ≤ 0.1.

> [!remember] A restaurant: **LCP** = how fast the food arrives. **INP** = how fast the waiter responds when you wave. **CLS** = whether the **table moves** while you're eating.

#### How it works
- LCP: optimise the hero image (preload, `fetchpriority="high"`), TTFB, render-blocking CSS.
- INP: break up long tasks, less JS, yield to the main thread.
- CLS: set `width`/`height` on images, reserve space for ads and embeds, `font-display`.
- Use **field data** (CrUX, RUM) over lab-only Lighthouse.

> [!real] Google uses CWV as a ranking signal. E-commerce sites tie them to conversion.

#### Senior follow-up
**"Why INP over FID?"** FID measured only the first input's delay. INP covers all interactions, start to paint.

#### Practice task
Late hero, a click stuck behind a long task, an ad pushing the button. Map each to a metric.

> [!check] LCP, INP, CLS.

### How do you remove heavy code from the initial bundle? {mid, hot, id=zm4i4v}
**Key terms**
- **Bundle:** the JavaScript files produced by a build tool (Vite, webpack) for the browser.
- **Code splitting:** splitting the bundle into chunks loaded on demand with dynamic `import()`.
- **Tree shaking:** removing unused exports from the bundle at build time.

**Answer:** **Code-split** with dynamic `import()` at route or feature boundaries (`React.lazy`). Analyse with a bundle visualiser first. Preload on hover or intent so the first click isn't slow.

> [!remember] Don't carry **the whole toolbox** to every job. Bring the screwdriver, and **fetch the drill** when needed.

#### How it works
```js
const ReportEditor = lazy(() => import('./ReportEditor'));
```
- Tree-shaking: import only what you use (`lodash-es`, named imports).
- Check that checkout's network trace no longer includes the editor chunk.

> [!real] Removing a 400 KB staff-only editor from the customer bundle improved mobile LCP by about 1 s.

#### Senior follow-up
**"Budgets?"** Set a CI bundle-size budget (size-limit) so regressions fail the build.

#### Practice task
Which two traces verify the change?

> [!check] Cold checkout without the editor chunk, and opening the editor loads it with an acceptable delay.

### How do you serve images efficiently? {basic, id=72ppuq}
**Key terms**
- **Responsive images (`srcset`, `sizes`):** offering several image widths so the browser downloads the one that fits the layout and screen density.
- **Device pixel ratio (DPR):** physical pixels per CSS pixel (2 on most phones).
- **Lazy loading (`loading="lazy"`):** deferring off-screen images until the user scrolls near them.

**Answer:** **Responsive images** (`srcset` + `sizes`), modern formats (AVIF/WebP), correct dimensions (no CLS), **lazy-load** below the fold, **prioritise** the hero, served from a CDN.

> [!remember] Don't send a **billboard poster** to display a **postage stamp**.

#### How it works
```html
<img src="p-600.webp" srcset="p-300.webp 300w, p-600.webp 600w, p-1200.webp 1200w"
     sizes="300px" width="300" height="300" loading="lazy" alt="Mug">
```
- Hero: `fetchpriority="high"`, no `loading="lazy"`.

> [!real] Thumbnails downloading 4,000 px originals: 5 MB per page on mobile.

#### Senior follow-up
**"Image CDN?"** Cloudinary/imgix/Cloudflare Images resize on the fly via URL parameters.

#### Practice task
A 300 CSS px slot at 2× DPR. Which source width?

> [!check] About 600 px.

### What is list virtualization? {mid, hot, id=d3w3yh}
**Definition:** **List virtualization** (also called *windowing*) means rendering **only the rows currently visible** in the scroll area (plus a few extra) and reusing them while scrolling, instead of creating DOM nodes for every row.

**Answer:** It saves DOM creation, layout and memory: about 30 rows mounted instead of 10,000.

> [!remember] A **train window**: you only see a few fields at a time, yet the whole countryside exists.

#### How it works
- Libraries: TanStack Virtual, react-window, AG Grid.
- Keep selection and edits **keyed by row ID** in state, not in row components (they unmount).
- Handle focus, screen readers (`aria-rowcount`) and Ctrl+F limitations.

> [!real] Admin tables and log viewers go from janky to smooth at 60 fps.

#### Senior follow-up
**"Variable row heights?"** Measure dynamically, or estimate and correct.

#### Practice task
600 px viewport, 30 px rows, 5 overscan each side. Rows mounted?

> [!check] About 30 (20 visible + 10 overscan).

### What is layout thrashing? {senior, id=e90ekh}
**Definition:** **Layout thrashing** (forced synchronous layout) happens when JavaScript **alternates between writing styles and reading layout properties** (`offsetWidth`, `getBoundingClientRect`). Each read forces the browser to recalculate layout immediately.

**Answer:** Do all the reads first, then all the writes (or schedule writes in `requestAnimationFrame`).

> [!remember] Asking a tailor to **re-measure you after every single stitch**. Measure once, then sew.

#### How it works
```js
// ❌ read, write, read, write
// ✅
const a = elA.offsetWidth, b = elB.offsetWidth;  // reads
elA.style.width = a + 10 + 'px'; elB.style.width = b + 10 + 'px'; // writes
```
- Use `requestAnimationFrame` for writes. Animate `transform`/`opacity`, not width or top.
- DevTools shows "Forced reflow" warnings.

> [!real] A grid resizing 200 columns one by one took 900 ms. Batching took it to 15 ms.

#### Senior follow-up
**"ResizeObserver?"** Better than polling sizes, because it batches notifications.

#### Practice task
Reorder: read A, write A, read B, write B.

> [!check] Read A, read B, write A, write B.

## Load Testing

### Load test looks great, production melts. Why? {senior, id=1s1584}
**Key terms**
- **Closed workload model:** a fixed number of virtual users, each waiting for a response before sending the next request.
- **Open workload model:** requests arrive at a fixed rate regardless of how fast the system responds, like real users.
- **Coordinated omission:** a measurement error where slow responses reduce the load generated, hiding real latency.

**Answer:** **Closed model** (N virtual users waiting for replies) **sends less traffic as the system slows**, hiding the problem. Real users arrive independently: use an **open model** (a fixed arrival rate) and track queue growth.

> [!remember] Testing a shop with **10 customers who wait politely**. In real life, **new customers keep walking in** regardless of the queue.

#### How it works
- k6: `constant-arrival-rate` executor. Gatling: `constantUsersPerSec`.
- Use realistic data: hot products, real payload sizes, cache-cold scenarios.
- Watch offered vs completed requests, error rate, queue depth.

> [!real] 500 req/s arriving and 450/s completing → +3,000 backlog per minute, while the test reported "great latency".

#### Senior follow-up
**"Coordinated omission?"** Measuring only completed requests ignores the waiting time of those stuck. Latency looks better than reality.

#### Practice task
500 in, 450 done per second, for 1 minute. Backlog growth?

> [!check] About 3,000 requests.

### Why use percentiles instead of averages? {mid, id=132zu7}
**Key terms**
- **Mean (average):** the sum divided by the count. It's sensitive to outliers and hides the distribution.
- **Percentile:** p95 = 95% of requests were faster than this value.
- **Tail latency:** the slowest requests (p99, p99.9).

**Answer:** Averages **hide the slow tail**. p50 = a typical user, **p95/p99** = your unhappiest users (often the biggest customers, with the most data). Report them with throughput and errors.

> [!remember] Bill Gates walks into a café: the **average** wealth is now billions, but nobody else got richer. The average lies.

#### How it works
- 980 × 50 ms + 20 × 2 s → average ≈ 89 ms ("fine"), p99 = 2 s (bad).
- Percentiles can't be averaged across servers. Use histograms (Prometheus, HDR).

> [!real] SLOs are written as "p99 < 500 ms for 99.9% of minutes", never as averages.

#### Senior follow-up
**"Tail at scale?"** A page calling 50 services hits *someone's* p99 on most loads. The tail matters more as fan-out grows.

#### Practice task
980 × 50 ms, 20 × 2 s. Median and p99?

> [!check] 50 ms and 2 s.
