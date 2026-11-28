---
id: javascript
title: JavaScript Core
short: JavaScript
color: #c9970a
blurb: Predict what callbacks capture, trace promise timing and find the shared object behind a bug.
---

## Cheatsheet
- Each closure captures a binding. Decide which calls should share it.
- A spread copy can still share nested objects with the original.
- Use a nullish fallback when zero is a meaningful response.

## Scope & Closures

### A feature flag is read before its declaration. Why did changing var to let expose a bug? {basic, hot, id=bdzqnv}
A var binding starts as undefined before its assignment. A let or const binding exists in its scope but cannot be read before initialization. Move initialization before the first read so behavior follows execution order.

#### Practice task
Predict a read immediately before `var ready = true` and before `let ready = true` in separate functions.

> [!check] The var read yields undefined. The let read throws a ReferenceError.

### Two checkout widgets share a retry counter by accident. How could a closure isolate them? {basic, hot, id=fz4yuk}
Put the counter inside a factory and return a function that updates it. Each factory call creates a distinct captured binding. Putting the counter at module scope shares it across both widgets.

#### Practice task
Create counters A and B starting at zero. Call A, A, B with an increment-before-return rule.

> [!check] The results should be 1, 2, 1. A shared counter would produce 1, 2, 3.

### Every delayed upload logs the last file index. Which loop binding did its callback capture? {mid, hot, id=1yr0fa}
A var loop shares one binding across iterations. By the time the callbacks run, the loop has finished. A let loop gives each iteration its own binding, or you can pass the index explicitly.

#### Practice task
Schedule callbacks at indices 0, 1 and 2, then run them after the loop. Predict both versions.

> [!check] With a usual ascending var loop all three read 3. The let version reads 0, 1 and 2.

## this, Prototypes & Classes

### A method works as `cart.total()` but fails as a bare callback. What changed? {mid, hot, id=1kto3a}
A normal method's receiver comes from how it is called. Passing the function alone loses the cart receiver. Wrap the call in a closure or bind the method once where it is registered.

#### Practice task
Register a callback to read cart.items, then replace it with `() => cart.total()`. Which receiver reaches total?

> [!check] The wrapper calls the method on cart, so total reads that cart's items.

### A bound event handler never gets removed. Why can two identical-looking bind calls fail? {basic, hot, id=1m9x2w}
Each `bind` call returns a different function object. Store the bound handler and reuse it for removal. `call` and `apply` invoke immediately with a receiver and do not create a reusable handler.

#### Practice task
Register `view.render.bind(view)`, then try to remove a fresh binding. How many listeners remain after adding it once?

> [!check] One listener remains. Remove the exact function reference originally registered.

### Two users seem to share an empty preferences array. Where might prototype lookup be involved? {mid, id=zakyy4}
Instances can inherit the same mutable object from their prototype. Mutating the array changes what both instances see. Initialize per-user arrays on each instance and keep reusable methods on the prototype.

#### Practice task
Push tea through user A's inherited favorites. Predict B's favorites before and after fixing initialization.

> [!check] With the shared prototype array B sees tea. With a new array per instance B stays empty.

## Async JavaScript

### A spinner never paints while a batch chains resolved promises. What is the browser waiting for? {mid, hot, id=c6fv0g}
The browser drains microtasks after the current task before it gets a rendering opportunity. A self-refilling promise chain can delay paint. Break up work across tasks or move heavy computation to a worker.

#### Practice task
From one click handler log sync, schedule a resolved promise and schedule a zero-delay timer. Predict log order.

> [!check] Sync first, promise microtask second, timer in a later task. The exact paint moment depends on the browser.

### You are implementing a combined loader. How should a Promise.all-style helper preserve input order? {senior, hot, id=1q9frs}
Assign an index to each input, wrap it with `Promise.resolve`, and store each fulfillment at its original index. Resolve after all complete, handle an empty input immediately, and reject on the first rejection.

#### Practice task
A starts first, B finishes first. Predict the success array, the empty-input result and what happens if A rejects.

> [!check] Success is [A result, B result]. Empty input fulfills with []. A rejection rejects the group while other work may continue.

### A search field and a scroll meter both fire rapidly. Which one should debounce and which should throttle? {mid, hot, id=1239jy}
Debounce search until typing pauses. Throttle the scroll meter when it needs periodic progress during movement. Specify leading and trailing behavior because it determines whether the last value is shown.

#### Practice task
With a 200 ms trailing debounce, type at 0, 80 and 130 ms. When is the earliest final search?

> [!check] Around 330 ms. Each input restarts the delay, and scheduler load can make it later.

## Objects & Data

### Editing an order draft also changes the saved copy. Why did object spread fail? {mid, hot, id=5i5s2k}
Spread copies one level. A nested line item can still be the same object in both orders. Copy each changed path or use an appropriate deep clone for data-only snapshots.

#### Practice task
Change quantity on line zero while preserving untouched lines. Which references should differ from the saved order?

> [!check] The draft order, its lines array and the edited line differ. Untouched immutable lines can be shared.

### A sales report needs paid orders, their totals and a grand total. Which array operations express that? {basic, id=z63q5w}
Filter selects the eligible orders, map projects their totals, and reduce accumulates them with an initial zero. Use forEach for deliberate side effects. For a large stream, a single pass can avoid intermediate arrays.

#### Practice task
Given paid 30, failed 40 and paid 0, predict the projected array and total.

> [!check] The array is [30, 0] and the sum is 30. A zero-valued paid order still belongs in the report.

### Free delivery shows the default fee when the API returns zero. Which fallback caused it? {basic, hot, id=z6uk4s}
Logical OR treats zero as falsy. Use nullish coalescing when only null or undefined means missing. Validate other invalid values at the boundary according to the contract.

#### Practice task
Compute `fee ?? 50` for 0, null and undefined.

> [!check] The results are 0, 50 and 50. A legitimate free delivery stays free.

### A page attaches metadata to DOM elements that can disappear. Which collection suits that lifetime? {mid, id=py115k}
Use a WeakMap keyed by the element if metadata is useful only while the element exists. Use a Map when you must enumerate entries, and a Set for unique membership such as selected invoice IDs.

#### Practice task
The requirements change to exporting every recorded element ID. Can the same WeakMap provide that list?

> [!check] WeakMap entries cannot be enumerated. Keep an explicit collection of exportable IDs with a cleanup policy.

### New rows lack click handlers after a table refresh. How can one listener cover them? {mid, id=6djrjv}
Delegate clicks from a stable ancestor. Use the event target's closest matching action element and verify it belongs to the table. The bubbled event works for new rows too.

#### Practice task
Click an icon nested inside a row's Delete button, then click a plain cell. Which clicks dispatch an action?

> [!check] The nested icon resolves to its button and acts on that row. The plain cell has no matching action and is ignored.

## Promises in production

### An expired coupon passes a filter after its eligibility check becomes async. Why? {mid, id=async-filter}
`filter` decides immediately whether to keep each item. An async callback returns a promise object, which is truthy even when it will fulfill with false. For a small batch, await the eligibility results first, then filter using those booleans. [ECMAScript array filtering](https://tc39.es/ecma262/multipage/indexed-collections.html#sec-array.prototype.filter)

#### Practice task
Predict the contents of `["SAVE", "OLD"].filter(async code => code === "SAVE")`. Rewrite it for an asynchronous `isValid(code)` check.

> [!check] Both codes survive the original filter. For an array named `codes`, use `const valid = await Promise.all(codes.map(code => isValid(code)))`, then `codes.filter((_, i) => valid[i])`. Only SAVE remains when OLD fails eligibility.

### A receipt loader has a try/catch. Why does a rejected promise bypass its fallback? {mid, id=return-await}
In an async function, `return load()` hands the promise back to the caller and leaves the try block. With `return await load()`, a rejection throws while the local catch can still handle it. Use the latter when this function owns recovery.

#### Practice task
Assume `load()` returns a rejected promise. What does the caller receive before and after inserting `await`?

```js
async function receipt() {
  try {
    return load();
  } catch {
    return "unavailable";
  }
}
```

> [!check] Originally, awaiting receipt throws the rejection. After changing the line to `return await load()`, awaiting receipt yields the string "unavailable".

### Three widgets request the same exchange rate before the first response arrives. How can they share the work? {senior, id=inflight-promise}
Cache the in-flight promise as soon as the first call starts. Key it by every input that changes the quote. Concurrent callers can await that promise, and removing it on settlement lets a later caller retry or fetch a fresh rate.

#### Practice task
Two USD-to-INR callers arrive before their shared request fails. A third arrives after cleanup. How many provider calls should a test observe, and which callers see the first failure?

> [!check] Two provider calls in total. The first two callers share one rejection. The third starts a new request. Caching only the final value would let both initial calls reach the provider.

### An upload fails, but its caller sees success after the spinner closes. What can finally override? {mid, id=finally-return}
A return inside `finally` overrides an earlier return or throw. Use the block for cleanup. Let the result or error continue to the code that owns the upload outcome.

#### Practice task
Predict the result of this function, then change one line so the caller can display the storage error.

```js
function save() {
  try {
    throw new Error("Storage full");
  } finally {
    closeSpinner();
    return "done";
  }
}
```

> [!check] Assuming closeSpinner succeeds, save returns "done". Remove `return "done"` and the spinner still closes, but the caller receives the original error.

## Data crossing an API

### Two different shipment IDs become equal after JSON parsing. Where did their last digit go? {mid, id=large-json-ids}
JavaScript numbers cannot represent every integer above `Number.MAX_SAFE_INTEGER` exactly. Send opaque IDs as strings and keep them as strings through parsing and lookup. Once digits have rounded away, converting the number back to text cannot recover them.

#### Practice task
Parse `[9007199254740992,9007199254740993]` with JSON.parse and compare the two elements. Repeat with each ID quoted in the JSON.

> [!check] The numeric values compare equal because the second rounds to the first. The quoted strings compare unequal and preserve both shipment identities.

### A profile PATCH should clear a nickname. Why does sending undefined leave it unchanged? {basic, id=json-patch-fields}
JSON.stringify omits object properties whose values are undefined. If the API defines an absent field as “leave it alone” and null as “clear it,” the client must encode those two intentions differently.

#### Practice task
Serialize `{ nickname: undefined, phone: null, alerts: false }`. Under that API contract, which field is cleared, which is untouched and which is switched off?

> [!check] The payload is `{"phone":null,"alerts":false}`. Phone clears, nickname stays as it was, and alerts switches off.

### A birthday saved as June 1 displays as May 31 in Los Angeles. Where did the day change? {mid, id=calendar-date}
An ISO date-only string such as "2025-06-01" parses as midnight UTC when passed to Date. Formatting that instant in a time zone west of UTC can show the previous day. Keep a birthday as a calendar date throughout storage and display.

#### Practice task
An API sends a birthday of "2025-06-01" and a concert start of "2025-06-01T00:00:00Z". What should a Los Angeles calendar show for each?

> [!check] The birthday belongs on June 1. The concert begins at 5 p.m. on May 31 in Los Angeles. Only the concert identifies a specific instant shared across time zones.

### A blank quantity field becomes a valid order for zero items. Which conversion did that? {basic, id=numeric-form-input}
`Number("")` and `Number(" ")` both produce zero. Check for blank input before conversion, then enforce the field's numeric rules. For a quantity that permits zero, an explicit "0" must still pass.

#### Practice task
Write a check for a form string that must contain ASCII digits and fit in a safe integer. Classify " ", "0", "2.5" and "3x".

> [!check] Trim the string into `s`, then use `/^\d+$/.test(s) && Number.isSafeInteger(Number(s))`. Only "0" passes these four cases.

## Collections and iteration

### Renaming the first seat in a row renames all three. How did the seats get linked? {basic, id=array-fill-reference}
`Array(3).fill({ label: "open" })` stores the same object in all three slots. Create each object in a separate factory call when each seat needs its own mutable state.

#### Practice task
Set the first label to "reserved". Predict all three labels, then write an initializer that changes only the first seat on the same edit.

> [!check] With fill, all three read "reserved". With `Array.from({ length: 3 }, () => ({ label: "open" }))`, the labels after the edit are "reserved", "open", "open".

### The same customer arrives in two API pages. Why does a Set still count them twice? {basic, id=set-record-identity}
A Set compares objects by reference. Separately parsed records have different references even when their customer IDs match. Decide which record wins and deduplicate by the stable customer ID.

#### Practice task
Read `{ id: "A", version: 3 }`, then a separately created `{ id: "A", version: 2 }`. Design the merge so an older page cannot replace a newer profile.

> [!check] Use a Map keyed by ID. Insert if the ID is missing, or replace only when the incoming version is greater. The final map has one entry for A at version 3.

### Sorting the leaderboard changes the original signup list. Which line caused the edit? {basic, id=sort-mutation}
`sort()` reorders the original array. Make a sorted copy for the leaderboard, and use a numeric comparator for scores. A shallow array copy is enough when the operation only changes row order.

#### Practice task
With `const scores = [9, 80, 12]`, produce descending numeric order while keeping signup order available. What are the two arrays afterward?

> [!check] Use `const ranked = [...scores].sort((a, b) => b - a)`. Ranked contains [80, 12, 9] and scores still contains [9, 80, 12].

### A CSV preview shows the first three rows, then the download starts at row four. Why? {senior, id=iterator-consumption}
A generator object carries a cursor. Calling `next()` moves that same cursor for every consumer holding it. For a repeatable source, create a fresh iterator for each pass. For a one-time stream, buffer the preview rows and replay them before the remainder.

#### Practice task
A one-time iterator yields A, B and C. The preview calls next twice. How can the download produce all three records without reopening the source?

> [!check] Store A and B as the preview reads them. Write A and B once into the download, then continue the existing iterator to get C. Reading the remainder alone yields only C.

## Browser requests and events

### An order lookup returns HTTP 404, but fetch skips your catch block. Which check is missing? {basic, id=fetch-status}
An HTTP error response still fulfills the fetch promise with a Response. Inspect `response.ok` or a specific status before treating the body as order data. A network failure can reject before any Response exists. [Fetch Standard](https://fetch.spec.whatwg.org/#dom-response-ok)

#### Practice task
Choose a UI state for each outcome. One lookup returns 200 with valid order JSON, another returns 404, and a third fails offline with no cached response.

> [!check] Show the order for 200, “Order not found” for 404 and a retryable connection error for the network rejection. Handle 404 before parsing an expected success payload.

### Logging a fetch response makes the next JSON read fail. Who consumed the body? {mid, id=response-body}
Response bodies are streams. Reading one with `text()` consumes it, so a later `json()` on the same response fails. For a normal JSON endpoint, parse once, log selected fields and pass the parsed value onward.

#### Practice task
A response contains `{"count":2}`. A developer calls `await response.text()` for diagnostics and then `await response.json()`. Predict the second result and rewrite the two reads as one.

> [!check] The second read rejects with a TypeError. Use `const data = await response.json()`, log data.count, then return data.

### Checkout reloads before an async coupon check finishes. When should the form cancel navigation? {mid, id=form-submit-default}
Handle the form's submit event so keyboard and button submissions take the same path. Call `event.preventDefault()` before the first await. The browser dispatches the event synchronously and does not wait for an async listener to cancel navigation.

#### Practice task
A submit listener first awaits a coupon check and then calls preventDefault. Move one line and describe what the user sees when the coupon is invalid.

> [!check] Call preventDefault first, then await the check. The user stays on the checkout page, sees the coupon error and can correct it without losing the cart.

### A theme change updates the other tab, but the tab that saved it stays light. Why? {mid, id=storage-events}
When localStorage changes, other documents sharing that storage area can receive a storage event. The document that wrote the value gets no such event. Apply the theme locally when saving, then use the event to synchronize other tabs. [HTML web storage](https://html.spec.whatwg.org/multipage/webstorage.html#the-storage-event)

#### Practice task
Two same-origin tabs share localStorage and start in light mode. Tab A changes the stored value to dark. Name the update path that should repaint each tab.

> [!check] A's settings handler applies dark mode immediately. B's storage listener sees the changed theme key and applies dark mode there. Both can call the same rendering function.
