---
id: javascript
title: JavaScript Core
short: JavaScript
color: #c9970a
blurb: Promises, races, closures, JSON and dates, copying, and browser debugging — real bugs with a picture each.
---

## Cheatsheet
- **`forEach` doesn't wait.** Use `map` + `Promise.all`/`allSettled`.
- **Latest request wins.** Tag each request and ignore older replies.
- **Share the pending promise, not the result.** Delete it when it settles.
- **`await` is a pause button:** state can change while you're paused.
- **JSON drops `undefined`, rounds big numbers, and has no dates.**
- **Spread copies one level.** Nested objects are still shared.
- **`preventDefault()` before the first `await`.**

## Async code review

### Why does `await ids.forEach(async ...)` not wait? {mid, id=bulk-write-outcomes}
**Key terms**
- **`Array.prototype.forEach`:** calls a function for each element and **ignores its return value**, including returned promises.
- **`Promise.allSettled`:** waits for all promises and returns each one's outcome (fulfilled or rejected).

**Answer:** `forEach` **ignores** the promises your callback returns. It returns `undefined`, so `await` waits for nothing. Use `map` to collect promises, then `Promise.allSettled` (or `all`).

> [!remember] `forEach` is a **manager who sends three couriers out and immediately says "all delivered!"** without waiting for any of them to come back.

#### How it works
```js
// ❌ broken
await ids.forEach(async id => saveInvoice(id));
// ✅ wait for all, report each
const results = await Promise.allSettled(ids.map(id => saveInvoice(id)));
showResults(results.map((r, i) => ({ id: ids[i], ...r })));
```
- Sequential is needed? Use `for (const id of ids) await save(id);`

> [!real] A bulk editor showed "Saved" while 2 of 3 invoices were still in flight. One later failed and nobody knew.

#### Senior follow-up
**"1,000 items?"** Don't fire them all at once. Limit concurrency (`p-limit`) and batch.

#### Practice task
Hold B pending, resolve A, reject C (validation). What does the user see before and after B finishes?

> [!check] Still "saving" while B is pending. After: A and B saved, C shows its error. Resubmitting sends only C.

### How do you stop an old response from overwriting new data (account switch race)? {mid, id=account-switch-race}
**Key terms**
- **Race condition:** the outcome depends on which async operation finishes first.
- **Stale response:** a response for an earlier request that arrives after a newer one.
- **`AbortController`:** cancels an in-flight `fetch`. A request ID (sequence number) lets you ignore stale results that still arrive.

**Answer:** Give each load a **request ID** (or AbortController). When a response arrives, **apply it only if it's still the latest**. Clear the old value on switch so it never flashes.

> [!remember] You ask "what's in account A?" then "what's in B?". A's answer arrives **last**. Check **which question it answers** before you read it out.

#### How it works
```js
let latest = 0;
async function load(account) {
  const id = ++latest;
  show({ loading: true, balance: null });
  try {
    const b = await fetchBalance(account);
    if (id === latest) show({ loading: false, balance: b });
  } catch (e) { if (id === latest) show({ loading: false, error: e }); }
}
```

> [!real] Banking apps briefly showing another account's balance is a serious trust issue, even if it's "just for a second".

#### Senior follow-up
**"How do you test races?"** Use **controlled promises** (deferreds) you resolve in the order you choose, and assert on **every render**, not just the last one.

#### Practice task
Switch A → B. Resolve B (20), then A (900). What must never appear?

> [!check] 900 and A's error. B shows loading → 20.

### How do you de-duplicate identical in-flight requests? {senior, id=inflight-promise}
**Key terms**
- **Request deduplication (coalescing):** concurrent requests for the same data share **one** underlying call.
- **In-flight promise:** a promise that has started but not yet settled.

**Answer:** Store the **pending promise** in a Map by key. Concurrent callers share it. **Delete it on settle**, so failures aren't cached forever and the next call retries.

> [!remember] Three people ask the same question; **one person goes to find out** and everyone waits for that answer. If the answer is "office closed", you don't put a sign up forever.

#### How it works
```js
function makeQuoteReader(fetchQuote) {
  const pending = new Map();
  return pair => {
    if (!pending.has(pair)) {
      pending.set(pair, Promise.resolve().then(() => fetchQuote(pair))
        .finally(() => pending.delete(pair)));
    }
    return pending.get(pair);
  };
}
```

> [!real] This is how DataLoader, TanStack Query and SWR dedupe requests.

#### Senior follow-up
**"Per-user data?"** Scope the Map per account, or include the user in the key, or users see each other's prices.

#### Practice task
Two calls start together and fail. A third call comes after. How many provider calls?

> [!check] 2: one shared, plus a fresh retry.

### Why does `array.filter(async x => ...)` keep everything? {mid, id=async-filter}
**Key terms**
- **Async function:** a function declared with `async`. It **always returns a Promise**.
- **Truthy:** a value that counts as `true` in a boolean context. Every object, including any Promise, is truthy.

**Answer:** An async callback returns a **Promise**, and every Promise is **truthy**. `filter` doesn't wait. Resolve the checks first, then filter by the results.

> [!remember] Asking "is this coupon valid?" and getting back an **envelope**. An envelope is always "something", so filter keeps it without opening it.

#### How it works
```js
const valid = await Promise.all(codes.map(c => isValid(c)));
const kept = codes.filter((_, i) => valid[i]);
```
- Same trap: `some`, `every`, `find`, `reduce` with async callbacks.

> [!real] Expired coupons were accepted after an eligibility check became an API call.

#### Senior follow-up
**"Lint?"** `@typescript-eslint/no-misused-promises` catches this.

#### Practice task
`["SAVE","OLD"].filter(async c => c === "SAVE")`?

> [!check] Both survive. Use the `Promise.all` version.

### What is a closure? Why did one editor's autosave cancel another's? {mid, hot, id=fz4yuk}
**Definition:** A **closure** is a function together with the **variables from the scope where it was created**. The function keeps access to those variables even after the outer function has returned.

**Answer:** Both editors shared one module-level `timer` variable. Creating the timer inside a factory function gives each editor its own closure and its own timer.

> [!remember] A closure is a **backpack** a function carries. Two hikers sharing **one** backpack keep taking each other's water.

#### How it works
```js
function makeAutosave(save, delay = 300) {
  let timer, draft;              // private per editor
  return {
    edit(d) { draft = d; clearTimeout(timer); timer = setTimeout(() => save(draft), delay); },
    flush() { clearTimeout(timer); timer = null; return save(draft); },
  };
}
```

> [!real] Debounce, throttle, memoize, private counters, React hooks — all closures.

#### Senior follow-up
**"Classic `var` loop bug?"** `for (var i...) setTimeout(() => log(i))` logs the last value. `let` creates a new binding per iteration.

#### Practice task
300 ms delay: edit A at 0, B at 100, close B at 150. Which saves happen?

> [!check] B saves at 150 (flush), A saves at 300, and there's no second B save at 400.

### JavaScript is single-threaded — so how can two requests both book the last seat? {mid, id=reservation-await}
**Key terms**
- **Single-threaded:** only one piece of JavaScript runs at a time.
- **Interleaving:** at every `await`, the function pauses and other requests' code can run before it resumes.
- **Atomic operation:** an operation that completes as one indivisible step, with no other operation seeing it half-done.

**Answer:** Every `await` is a **pause where other requests run**. Both read "1 left" before either writes. Make check-and-decrement **one atomic DB operation**.

> [!remember] Two people check the fridge, both see **one cake**, both go to get a plate, both come back and grab it. Checking and taking must be **one move**.

#### How it works
```sql
UPDATE shows SET remaining = remaining - 1
WHERE id = $1 AND remaining > 0;   -- check rowCount === 1, insert ticket in same transaction
```

> [!real] Flash sales and ticketing oversell exactly like this under load.

#### Senior follow-up
**"How do you test it?"** A barrier in the test double so both reads finish before either write. Assert **exactly one** booking and **one** ticket.

#### Practice task
Which two assertions catch the bug?

> [!check] Exactly one "booked" response and exactly one stored ticket.

## Client and API contracts

### How do you paginate an API correctly (GitHub `Link` header)? {mid, id=github-page-links}
**Key terms**
- **Pagination:** splitting large results into pages.
- **`Link` header:** an HTTP response header containing URLs for related pages (`rel="next"`, `rel="last"`), used by GitHub.
- **Upsert:** insert a row, or update it if it already exists (by unique key).

**Answer:** Follow the `rel="next"` URL until it disappears. **Don't stop because a page looked short.** Save a checkpoint after each page is written, and upsert by ID so replays are safe. [GitHub docs](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)

> [!remember] Reading a book: keep turning pages until there's **no "next page"**, and keep a **bookmark** so a nap doesn't make you start over.

#### How it works
- Default page size is often 30. "Import done with only 30 rows" means you never followed `next`.
- Upsert by ID, so re-reading a page doesn't duplicate.

> [!real] Imports of issues, Stripe lists, Shopify products — all cursor/link pagination.

#### Senior follow-up
**"Crash mid-import?"** Resume from the last committed `nextUrl`. Mark the run complete only after the last page.

#### Practice task
Page A (1, 2) → B (2, 3, no next). Crash after writing B, before its checkpoint. What happens on restart?

> [!check] Re-fetch B. Upserts leave 1, 2, 3 exactly once.

### How should a client handle `429 Too Many Requests`? {senior, id=slack-workspace-retry}
**Key terms**
- **429 Too Many Requests:** HTTP status meaning the client exceeded a rate limit.
- **`Retry-After`:** a response header telling the client how many seconds to wait (or until which date) before retrying.
- **Exponential backoff with jitter:** retry delays that double each time plus a random amount, so clients don't retry in sync.

**Answer:** Read `Retry-After` and pause **only that key** (that workspace + method), not the whole worker. Share the cooldown if several workers use one quota. [Slack docs](https://docs.slack.dev/apis/web-api/rate-limits/)

> [!remember] One shop says "come back in 4 minutes". **That doesn't close every shop in town.**

#### How it works
- Schedule `nextAllowedAt[key] = now + retryAfter * 1000`.
- No `Retry-After`? Use exponential backoff with **jitter** (random spread so clients don't retry together).

> [!real] A global `sleep()` on 429 stalled sync for every customer because of one noisy workspace.

#### Senior follow-up
**"Test it?"** A fake clock: assert still queued at 3,999 ms, eligible at 4,000 ms.

#### Practice task
A's `users.list` gets `Retry-After: 4`. What else can run?

> [!check] Other methods and workspace B run. A's `users.list` waits 4 s.

### How do you handle fetch errors properly? {basic, id=fetch-status}
**Key terms**
- **`fetch()` rejection:** the promise rejects **only on network failure** (no connection, DNS failure, CORS block, abort).
- **`response.ok`:** `true` only for status 200–299. HTTP errors (404, 500) still resolve the promise normally.

**Answer:** `fetch` **only rejects on network failure**. A 404 or 500 **resolves** normally. Check `response.ok`/`status` **before** `response.json()`. [Fetch spec](https://fetch.spec.whatwg.org/#dom-response-ok)

> [!remember] The post office **delivered a letter** saying "address not found". The delivery worked (resolved); the **content** is bad news (404).

#### How it works
```js
let res;
try { res = await fetch(url); } catch { return showOffline(); }   // network
if (res.status === 404) return showNotFound();
if (!res.ok) return showServerError(res.status);
const data = await res.json(); // can still throw on bad JSON
```

> [!real] An app said "Retry" for deleted orders and "Not found" when offline, both backwards.

#### Senior follow-up
**"Timeouts?"** `fetch(url, { signal: AbortSignal.timeout(8000) })`.

#### Practice task
An HTML 404, a 200 with bad JSON, and a rejected fetch. Which state for each?

> [!check] Not found, invalid response, and offline with retry.

### Why does sending `undefined` in a PATCH not clear a field? {basic, id=json-patch-fields}
**Key terms**
- **`JSON.stringify`:** converts a JS value to JSON. Properties with value `undefined`, functions and Symbols are **omitted**.
- **JSON Merge Patch (RFC 7396):** a PATCH format where a missing key means "leave unchanged" and `null` means "remove/clear".

**Answer:** `JSON.stringify` **drops** keys whose value is `undefined`. To clear a field, send `null`. Absent = "leave it", null = "clear it".

> [!remember] `undefined` is **not filling in the box** on a form. `null` is **writing "none"** in it.

#### How it works
```js
JSON.stringify({ nickname: undefined, phone: null, alerts: false });
// '{"phone":null,"alerts":false}'
```
- Also lost: functions, Symbols. `NaN`/`Infinity` become `null`. Dates become strings.

> [!real] Users couldn't remove their nickname because the form sent `undefined`.

#### Senior follow-up
**"Standard?"** JSON Merge Patch (RFC 7396) defines exactly this: null = delete.

#### Practice task
Serialize `{ nickname: undefined, phone: null, alerts: false }`.

> [!check] `{"phone":null,"alerts":false}`. Phone cleared, nickname untouched, alerts off.

### Why do two big IDs become equal after `JSON.parse`? {mid, id=large-json-ids}
**Key terms**
- **IEEE 754 double:** the 64-bit floating-point format JavaScript uses for all `number` values.
- **`Number.MAX_SAFE_INTEGER`:** 2⁵³ − 1 = 9,007,199,254,740,991, the largest integer that can be represented exactly.
- **`BigInt`:** a JS type for arbitrarily large integers (`123n`).

**Answer:** JS numbers are 64-bit floats. Integers above **2⁵³−1** (`Number.MAX_SAFE_INTEGER`) lose precision. **Send IDs as strings.**

> [!remember] A ruler marked only every 2 mm: two things 1 mm apart **get the same reading**.

#### How it works
```js
JSON.parse('[9007199254740992,9007199254740993]'); // both 9007199254740992
```
- Use `BigInt` for maths. Use strings for identifiers.

> [!real] Twitter/X API returns `id_str` alongside `id` for exactly this reason.

#### Senior follow-up
**"Can you fix it after parsing?"** No. The digits are gone. Fix the API contract.

#### Practice task
Compare the two parsed numbers, then the quoted versions.

> [!check] Numbers are equal (wrong). Strings differ (correct).

### Why does a June 1 birthday show as May 31? {mid, id=calendar-date}
**Key terms**
- **Instant (timestamp):** one exact moment in time, the same worldwide (e.g. `2025-06-01T00:00:00Z`).
- **Calendar date (plain date):** a day on the calendar with no time or time zone (a birthday, a due date).
- **UTC:** Coordinated Universal Time, the reference time zone. `Z` in an ISO string means UTC.

**Answer:** `new Date("2025-06-01")` is **midnight UTC**. In Los Angeles (UTC−7) that's May 31, 5 pm. A birthday is a **calendar date**, not a moment in time. Don't turn it into a `Date`.

> [!remember] A birthday is like **"Christmas Day"**: the same date everywhere. A concert start is **"the moment the band plays"**: different clock times around the world.

#### How it works
- Store and display date-only values as `"YYYY-MM-DD"` strings (or `Temporal.PlainDate`).
- Store instants in UTC ISO format with `Z`, and display in the user's time zone.

> [!real] Insurance policies, birthdays and due dates "off by one day" for US users.

#### Senior follow-up
**"Gotcha?"** `"2025-06-01"` parses as UTC, but `"2025-06-01T00:00"` (no Z) parses as **local** time.

#### Practice task
Birthday `"2025-06-01"` and concert `"2025-06-01T00:00:00Z"` in LA?

> [!check] Birthday: June 1. Concert: May 31, 5 pm.

### Why does an empty quantity field become 0? {basic, id=numeric-form-input}
**Key terms**
- **Type coercion:** JavaScript automatically converting a value to another type. `Number("")` and `Number(" ")` coerce to `0`.
- **`Number()` vs `parseInt()`:** `Number` requires the whole string to be numeric (`"3x"` → `NaN`). `parseInt` reads leading digits (`"3x"` → 3).

**Answer:** `Number("")` and `Number(" ")` are **0**. Check for blank first, then validate the format.

> [!remember] An **empty glass** isn't "zero millilitres ordered". It's **"didn't order"**.

#### How it works
```js
const s = input.trim();
const ok = /^\d+$/.test(s) && Number.isSafeInteger(Number(s));
```
- `parseInt("3x")` → 3 (too lenient). `Number("3x")` → NaN. `Number("")` → 0.

> [!real] Blank quantity fields created zero-item orders that crashed fulfilment.

#### Senior follow-up
**"`isNaN` vs `Number.isNaN`?"** The global `isNaN("abc")` coerces first (true). `Number.isNaN` doesn't.

#### Practice task
Classify `" "`, `"0"`, `"2.5"`, `"3x"`.

> [!check] Only `"0"` passes.

## Working with application data

### How do you join two big lists efficiently in JS? {mid, id=join-orders-by-id}
**Key terms**
- **Hash map (`Map`):** a key → value structure with average O(1) lookup.
- **Hash join:** joining two lists by building a map from one and looking up each item of the other: O(n + m) instead of O(n × m) nested loops.

**Answer:** Build a **Map** from one list (O(n)), then look up each item of the other (O(1) each). Total is O(n + m), instead of O(n × m) with `find` inside `map`.

> [!remember] Don't search the whole phone book for every name. **Build an index once**, then jump straight to the page.

#### How it works
```js
const names = new Map(customers.map(c => [c.id, c.name]));
return orders.map(o => ({ ...o, customerName: names.get(o.customerId) ?? 'Unknown customer' }));
```

> [!real] 10,000 orders × 10,000 customers with `.find` = 100M comparisons, so the tab froze. With a Map: about 20k operations.

#### Senior follow-up
**"Object vs Map?"** Map keeps key types, has no prototype keys (`"constructor"`), and is faster for frequent add/delete.

#### Practice task
Orders 8, 9, 10 → customers B, X, B. Only B (Bea) exists.

> [!check] Bea, Unknown customer, Bea, in the original order.

### How do you merge live updates with paginated data without reverting edits? {mid, id=set-record-identity}
**Key terms**
- **Entity identity:** a stable ID that identifies a record regardless of which object or response it came from.
- **Revision / version number:** a counter that increases with each change, used to tell which copy is newer.
- **Idempotent merge:** applying the same update twice gives the same result.

**Answer:** Key records by **stable ID** and keep the one with the **higher revision** (version or updated_at). Order of arrival stops mattering.

> [!remember] Two copies of the same document arrive. **Keep the one with the later version number**, whichever arrived first.

#### How it works
```js
function upsert(map, row) {
  const cur = map.get(row.id);
  if (!cur || cur.rev < row.rev) map.set(row.id, row);
}
```
- Idempotent: duplicate deliveries are harmless.

> [!real] WebSocket updates racing with REST pagination in CRMs and chat apps.

#### Senior follow-up
**"Test?"** Apply the same events in reverse order and assert the same final state.

#### Practice task
A/4, then live A/6, page A/5 + B/1, duplicate A/6. Final?

> [!check] A/6 and B/1.

### Shallow vs deep copy — why did "Cancel" still change the saved cart? {basic, hot, id=5i5s2k}
**Definitions**
- **Shallow copy:** a new top-level object whose properties are **copied by reference**. Nested objects and arrays are still shared (`{ ...obj }`, `Object.assign`, `arr.slice()`).
- **Deep copy:** a fully independent copy of **every nested level** (`structuredClone(obj)`).
- **Key difference:** changing a nested value in a shallow copy also changes the original.

**Answer:** `{ ...cart }` still shared `cart.lines`, so editing a line in the draft changed the saved cart.

> [!remember] Photocopying a folder's **cover page** but keeping the **same papers inside**. Write on a paper and it's changed in both folders.

#### How it works
```js
const changeQuantity = (cart, lineId, quantity) => ({
  ...cart,
  lines: cart.lines.map(l => l.id === lineId ? { ...l, quantity } : l),
});
```
- `structuredClone(obj)` makes a full deep copy (no functions).

> [!real] Redux and React rely on immutable updates. Mutation breaks undo, memo and change detection.

#### Senior follow-up
**"Immer?"** Lets you write "mutating" code that produces immutable copies.

#### Practice task
Edit B from 2 → 5 in the draft. Saved B? Is A shared?

> [!check] Saved B stays 2, draft B is 5, and A can stay the same object.

### How do you make an event reducer safe against replays? {mid, id=z63q5w}
**Key terms**
- **Reducer:** a function `(state, event) → newState` that builds a result by applying events in order.
- **Event replay / redelivery:** the same event being processed again (after a retry or a reprocessing run).
- **Deduplication key:** a unique ID per event used to ignore repeats.

**Answer:** **Deduplicate by event ID** (not order ID), then apply each event's effect once. Persist the processed IDs alongside the totals.

> [!remember] A **ticket stub**: once torn, the same ticket can't get in again. But **two different tickets** for the same family both count.

#### How it works
```js
const seen = new Set();
for (const e of events) {
  if (seen.has(e.id)) continue; seen.add(e.id);
  total += e.type === 'capture' ? e.cents : -e.cents;
}
```

> [!real] Kafka/webhook redelivery doubled daily sales reports.

#### Senior follow-up
**"Incremental?"** Save the event ID and its contribution in the **same transaction** as the total update.

#### Practice task
C1 +1000, R1 −300, R1 replay, R2 −200.

> [!check] Keys C1, R1, R2. Total = 500 cents.

### Why did my CSV download skip the first three rows? {senior, id=iterator-consumption}
**Key terms**
- **Iterator:** an object with a `next()` method that returns `{ value, done }`, one item at a time.
- **Generator:** a function (`function*`) that produces an iterator using `yield`.
- **Single-pass (one-shot):** once consumed, an iterator can't be restarted. Arrays are re-iterable, but generators and streams are not.

**Answer:** Generators and iterators are **one-pass cursors**. The preview called `next()` three times, so the download continued from row 4. Buffer the preview rows or create a new iterator.

> [!remember] A **tape measure** reeled out to 3 m: the next person starts at 3 m unless you **rewind** (a new iterator) or **write down** what you read (a buffer).

#### How it works
- Arrays are re-iterable. Generators, streams and `response.body` are not.
- Replay pattern: `yield* preview; yield* rest`.

> [!real] Node streams and `fetch` bodies can only be read once. "body used already" errors.

#### Senior follow-up
**"Clone a fetch response?"** `res.clone()` before reading, if two consumers need it.

#### Practice task
A one-time iterator gives A, B, C. The preview read 2. How does the download get all three?

> [!check] Write the buffered A, B, then continue the iterator for C.

## Debugging in the browser

### Debounce vs throttle — and how do you find what delays a tap? {mid, hot, id=1239jy}
**Definitions**
- **Debounce:** run the function only **after the events stop** for a set time (e.g. 300 ms after the last keystroke).
- **Throttle:** run the function **at most once per interval** while events keep coming (e.g. every 100 ms during scroll).
- **Key difference:** debounce waits for quiet, throttle runs steadily during activity.

**Answer:** Record a Performance trace and look at what blocked the main thread before the tap's handler started (input delay, measured as INP).

> [!remember] Debounce = a lift waiting **until people stop entering** before closing. Throttle = a **bus every 10 minutes** however many people arrive.

#### How it works
- Search box → debounce. Scroll progress or resize → throttle (or `requestAnimationFrame`).
- INP (Interaction to Next Paint) = input delay + processing + presentation.

> [!real] redBus found scroll handlers delaying date taps and improved INP by reducing that work.

#### Senior follow-up
**"Passive listeners?"** `{ passive: true }` on scroll/touch lets the browser scroll without waiting for JS.

#### Practice task
A tap waits 160 ms behind scroll work and the handler is 4 ms. Which fix?

> [!check] Throttle the scroll work. Measure input delay before and after. Optimizing the 4 ms handler won't help.

### Microtasks vs macrotasks — why didn't my spinner appear? {mid, hot, id=c6fv0g}
**Definitions**
- **Macrotask (task):** a unit of work from the task queue: `setTimeout`, `setInterval`, I/O, UI events. The browser can **render between tasks**.
- **Microtask:** a short job queued by promises (`.then`, `await`) or `queueMicrotask`. **All microtasks run immediately after the current task**, before any rendering.
- **Key difference:** the browser never paints in the middle of draining microtasks.

**Answer:** Awaiting resolved promises only queues microtasks, so the spinner couldn't paint. Yield a macrotask (`setTimeout(0)`, `scheduler.yield()`) or use a Web Worker.

> [!remember] Microtasks are **"one more thing before you go"** requests. The browser won't leave (paint) until **all** of them are done. A macrotask is **"come back tomorrow"**, so it can leave in between.

#### How it works
- Order: sync code → all microtasks (promises, `queueMicrotask`) → render → next macrotask.
- `console.log(1); setTimeout(()=>log(2)); Promise.resolve().then(()=>log(3)); log(4)` → **1 4 3 2**.

> [!real] Ten 12 ms validation batches with `await` between them still froze the page for 120 ms.

#### Senior follow-up
**"Best tool?"** `scheduler.yield()` (Chromium) keeps your priority, while `setTimeout` goes to the back of the queue.

#### Practice task
What do you look for in the trace after switching to `setTimeout` yields?

> [!check] Paints and input handlers appear between chunks.

### How do you find and fix a memory/listener leak? {mid, hot, id=1m9x2w}
**Key terms**
- **Memory leak:** objects that are no longer needed but are still referenced, so they can't be garbage-collected.
- **Event listener leak:** listeners added repeatedly to a long-lived object (`window`, `document`) and never removed. Each one keeps its closure alive.
- **Detached DOM node:** an element removed from the page but still referenced from JavaScript.

**Answer:** Listeners on long-lived objects (`window`, `document`) keep handlers and their closures alive. `removeEventListener` must get the **exact same function**. `.bind()` creates a new one each time. [Chrome DevTools](https://developer.chrome.com/docs/devtools/memory-problems)

> [!remember] Giving a key to every guest and **never collecting them back**. Each one can still open the door (Escape fires 10 times).

#### How it works
```js
function listenForEscape(target, close) {
  const onKey = e => { if (e.key === 'Escape') close(); };
  target.addEventListener('keydown', onKey);
  return () => target.removeEventListener('keydown', onKey);
}
```
- Or use an `AbortController`: `addEventListener(type, fn, { signal })`, then `abort()` removes them all.
- Heap snapshots → "Detached" DOM nodes → retainers.

> [!real] SPAs that open and close modals all day grow to gigabytes of memory.

#### Senior follow-up
**"Other leak sources?"** Intervals never cleared, global caches, closures holding big data, observers never disconnected.

#### Practice task
Open and close 10 times, open once more, press Escape. Then close and press again.

> [!check] 1 call while open, 0 after closing.

### Why does a lazy-loaded route break in an old tab after deploy? {senior, id=missing-route-chunk}
**Key terms**
- **Code splitting:** dividing the JS bundle into chunks loaded on demand with dynamic `import()`.
- **Content-hashed filenames:** build output named by its content hash (`editor.71.js`), so each release has new filenames and browsers can cache files forever.
- **Version skew:** an old client (open tab) running against a newly deployed server.

**Answer:** The old tab requests `editor.71.js`, but the deploy **deleted old hashed chunks**, so you get 404 ("Failed to fetch dynamically imported module"). Keep old assets for a while and recover with a reload. [Vite docs](https://vite.dev/guide/build.html#load-error-handling)

> [!remember] An old **menu** in a customer's hand lists a dish the kitchen **stopped making this morning**. Keep cooking it for a day, or hand them the new menu politely.

#### How it works
- Keep previous builds' assets (S3/CDN) for days.
- Catch `vite:preloadError` → save drafts → reload once (avoid loops).
- Serve `index.html` with `Cache-Control: no-cache`.

> [!real] A common error-tracker spike right after every deploy.

#### Senior follow-up
**"Prevent reload loops?"** Store a "reloaded at" flag in sessionStorage and don't reload twice within a minute.

#### Practice task
An old tab with an unsaved draft requests a deleted chunk. Recovery path?

> [!check] Keep the old assets. Otherwise save the draft, reload once into the new build, restore the draft.

### Why does `preventDefault()` after `await` not stop the form submit? {mid, id=form-submit-default}
**Key terms**
- **Default action:** what the browser does after an event unless it's cancelled. For a form `submit`, that's navigating to the form's action.
- **`event.preventDefault()`:** cancels the default action. It only works **during the synchronous dispatch** of the event.

**Answer:** Event dispatch is **synchronous**. By the time your `await` resumes, the browser has **already navigated**. Call `preventDefault()` **first**, then do async work.

> [!remember] Shouting "stop the train!" **after** it's left the station.

#### How it works
```js
form.addEventListener('submit', async e => {
  e.preventDefault();               // first line
  if (!(await checkCoupon())) return showError();
  form.submit();                     // or fetch()
});
```
- Listen to `submit`, not button `click`, so the Enter key is covered too.

> [!real] Checkout reloaded and lost the cart whenever a coupon check was slow.

#### Senior follow-up
**"Double submits?"** Disable the button while pending, plus an idempotency key on the server.

#### Practice task
Move one line. What does the user see with an invalid coupon?

> [!check] They stay on the page and see the coupon error. The cart is kept.

### What is event delegation? {mid, id=6djrjv}
**Definition:** **Event delegation** means attaching **one event listener to a common parent** instead of one per child. It works because most events **bubble up** the DOM, and `event.target` tells you which child was actually clicked.

**Answer:** It covers rows added later, because the listener lives on the table, not on the rows.

> [!remember] One **receptionist at the building entrance** instead of a guard at every new office door.

#### How it works
```js
table.addEventListener('click', e => {
  const btn = e.target.closest('[data-action="delete"]');
  if (!btn || !table.contains(btn)) return;
  remove(btn.closest('tr').dataset.id);
});
```
- Relies on bubbling. `focus`/`blur` don't bubble, so use `focusin`/`focusout`.

> [!real] React attaches one listener at the root, which is delegation under the hood.

#### Senior follow-up
**"Capture vs bubble?"** Capture goes top-down first, then bubbling goes bottom-up. `stopPropagation` can break delegated handlers.

#### Practice task
Click an icon inside the Delete button, then a plain cell.

> [!check] The icon → Delete for that row. The plain cell → nothing.
