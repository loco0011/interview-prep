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
