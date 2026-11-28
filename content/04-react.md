---
id: react
title: React
short: React
color: #0ea5c6
blurb: Keep drafts attached to the right row, handle late responses and find what slows an interaction.
---

## Cheatsheet
- A stable key keeps a draft attached to the same item as rows move.
- Pair each subscription with cleanup for that exact subscription.
- Keep typing immediate even when updating the results is expensive.

## Fundamentals

### Switching recipients leaves the previous person's draft in a chat box. How do you reset it? {basic, hot, id=cexogu}
React associates local state with a component's position, type and key. Give the composer a recipient key to start a fresh draft on change. If the product should restore old drafts, store them by recipient. [React guide to preserving and resetting state](https://react.dev/learn/preserving-and-resetting-state)

#### Practice task
Type a draft for Ana, switch to Bo, then return to Ana. Predict the result under each design.

> [!check] Changing the key discards the unmounted draft. A recipient-indexed draft store can restore Ana's text.

### After sorting a cart, an edited quantity moves to another item. Which key would you inspect? {basic, hot, id=1dv91g}
A row keyed by array index keeps its local state at that position when items move. Use a stable cart-line ID so the quantity input follows the line, including when two lines share a product.

#### Practice task
Edit line B in [A, B], then insert C at the start. Which item inherits B's input with index keys?

> [!check] Index 1 now belongs to A. A line-ID key keeps B's input with B.

### A parent re-renders but the DOM looks identical. Where was the time spent? {mid, hot, id=sp3hoo}
Rendering computes the next UI, and committing applies changes to the DOM. Parent updates can rerun children even if the resulting markup stays the same. Profile the slow interaction before adding memoization.

#### Practice task
A list formats 5,000 prices on every keystroke. Which measurement would show wasted work even with few DOM changes?

> [!check] A render profile showing repeated formatting or expensive row renders during unrelated input updates.

### A form must disable Submit as the user types. Who should own its email value? {basic, id=sqrxyb}
Use a controlled input when other UI depends immediately on the value. Store the email once and derive button eligibility from it. For a simple submit-only form, reading FormData on submit can be sufficient.

#### Practice task
Paste a valid address, then clear it. List the field and button states after each event.

> [!check] The stored value matches the field. Submit follows the validation rule after both changes.

### The cart badge says three items while the cart lists two. Where should that count live? {basic, id=wqlxc4}
Keep one authoritative cart state and derive the badge from it. Decide whether the badge means distinct lines or total quantity. Share that definition across the list and header.

#### Practice task
A cart has two units of tea and one mug. Remove one tea and compute both possible counts.

> [!check] Two distinct lines remain. Total quantity falls from three to two.

## Hooks

### Changing chat rooms leaves messages from the old room appearing. What belongs in the effect cleanup? {mid, hot, id=1ijgvs}
An effect synchronizes the selected room with an external subscription. Include the room ID as a dependency and unsubscribe that exact subscription during cleanup. Handle already-in-flight callbacks if the transport can deliver them late.

#### Practice task
Trace setup and cleanup for room A, room B, then unmount.

> [!check] Subscribe A, unsubscribe A, subscribe B, unsubscribe B. No live subscription remains.

### A memoized table still renders on every keystroke. Which prop would you inspect first? {mid, hot, id=axo2nr}
Compare the props by identity. A freshly allocated filters object or callback can invalidate `React.memo` on each parent render. Stabilize the measured expensive path if the saved work justifies the bookkeeping.

#### Practice task
The rows reference stays stable but the parent passes a new options object each time. Predict what the memo comparison sees.

> [!check] The options prop differs by reference on every render even when its fields match.

### A timer handle must survive renders without redrawing the screen. Where should it go? {basic, id=1juqdb}
Store the handle in a ref. Changing `ref.current` retains the handle without triggering a render. Keep the displayed countdown in state and clear the timer when the component unmounts.

#### Practice task
Start, stop and restart the timer. What should the ref point to after each step?

> [!check] The active handle, then an empty value after cleanup, then the newly created handle.

### A checkout screen says both "submitting" and "failed". How would you model its state? {mid, id=qkjeer}
Use one status with explicit transitions. A reducer can map submit, success, failure and retry events to allowed states. Associate responses with the active attempt if old requests can finish later.

#### Practice task
Sketch idle → submitting → failed → retry. What status follows retry, and which response may complete it?

> [!check] Retry starts a new submitting attempt. Only its matching response should determine the outcome.

### Two widgets need window width. What should a reusable hook clean up? {mid, hot, id=z089yi}
A custom hook can subscribe to resize, update the width and remove the same listener on cleanup. Each use owns its own hook state. If many components need one shared subscription, use a shared external store.

#### Practice task
Mount two users of the simple hook and unmount one. How many resize listeners should remain?

> [!check] One listener remains for the mounted widget. Unmounting both should leave zero.

### A component crashes only after login with a hooks-order error. Where do you look? {basic, id=1gf5ni}
An early return or branch may skip a state or effect hook on one render. Keep those hooks at the top level, guard the effect's work inside it, or mount a separate authenticated component.

#### Practice task
Sketch a loading screen that later subscribes to messages without changing one component's hook order.

> [!check] Render a child when the account loads. The child's subscription hook runs consistently for its whole mounted lifetime.

### A counter's interval keeps showing 1. Which value did the callback capture? {senior, id=19vpzf}
The interval may close over the initial count. If the next count depends only on the previous one, use the functional setter `setCount(c => c + 1)` and clean up the interval on unmount.

#### Practice task
Start from zero and compare three calls using the captured zero with three functional increments.

> [!check] Reusing zero sets 1 repeatedly. Functional increments produce 1, 2 and 3.

## State Management

### Two agents edit one ticket. How do you keep an optimistic save from erasing a colleague's work? {senior}
Send the version the editor originally loaded with the update. The server applies the change only if that version still matches. On conflict, keep the user's draft, fetch the current ticket and let the agent reconcile the edits.

#### Practice task
Ana and Bo both open ticket version 7. Ana saves first, producing version 8. Bo's optimistic UI already says “Saved.” Sketch the server check and the state Bo should see.

> [!check] Update only where the stored version is 7. Bo's write affects zero rows. Keep version 8 intact, show Bo's unsaved draft alongside the latest ticket and offer a new save after review.

### A dashboard stores remote orders, a theme and an unsaved filter draft. Should all three share a store? {mid, hot, id=ngjfat}
Remote orders need caching, invalidation and refetching. Theme can live in context. Keep the filter draft local unless other screens need it. Choose ownership from lifetime and synchronization needs.

#### Practice task
Leave the page, return, then change the theme. Which values should refresh, persist or reset under your design?

> [!check] A typical contract keeps theme, refreshes stale orders and resets a page-local unsaved draft. Make the chosen behavior explicit.

### Typing into a search box re-renders every theme consumer. How can context cause that? {senior, id=1eyad6}
Consumers update when the provider value changes. Bundling rapidly changing search text with theme creates updates for both. Split the contexts by responsibility or keep the input state local.

#### Practice task
Profile one keystroke before and after splitting the provider. Which consumer should drop out?

> [!check] A component that only consumes theme should stop receiving search-driven context updates, assuming its other props and parent path are stable.

## Performance

### A 2,000-row React grid freezes while filtering. Which fix would you test first? {senior, hot, id=6o7qqq}
Record one interaction and distinguish filter computation from mounting rows and layout. If mounting dominates, virtualize the list. If filtering dominates, improve the algorithm or move the computation off the interaction path.

#### Practice task
The profiler shows 8 ms filtering and 180 ms mounting rows. Predict the larger gain.

> [!check] Rendering only the visible window targets the 180 ms cost. Caching the filter can save at most its measured 8 ms in this sample.

### The search field lags behind typing while results update. Which update can be deferred? {senior, id=13vstg}
Keep the controlled input update urgent. Use `useDeferredValue` for the term consumed by an expensive results subtree, or a transition for a separate results-state update. This can show older results while the new render finishes.

#### Practice task
Type two letters quickly. Which visible part must always reflect the latest keystroke?

> [!check] The input should show both letters immediately. Results may briefly reflect the earlier term.

## Patterns & Ecosystem

### One broken analytics widget blanks the whole dashboard. Where should you put an error boundary? {mid, id=19j6kh}
Wrap independently recoverable regions in an error boundary and log the render failure with component context. Render a local fallback. Handle event-handler and ordinary asynchronous request failures in their own paths.

#### Practice task
Compare a chart throwing during render with a chart fetch returning HTTP 503. Which recovery path handles each?

> [!check] The boundary handles the render exception. The fetch layer checks the response and sets a retryable error state.

### Three screens duplicate a subscription but render different UIs. Which React pattern would you choose? {mid, id=1vob7j}
Extract subscription state and cleanup into a custom hook. Keep the view in each screen. A render prop fits when a wrapper must control placement and expose state to the caller's rendering function.

#### Practice task
Name the smallest return value a connection indicator needs from the shared hook.

> [!check] A connection status can be sufficient. Leave layout, colors and labels in the consuming component.

### A public product page needs search visibility, but inventory changes every minute. What should be rendered when? {mid, hot, id=1hl4ir}
Pre-render stable description and images for fast first paint. Give stock a separate freshness policy, and revalidate availability on the server at checkout. Choose per-request rendering when the initial HTML itself must reflect current data.

#### Practice task
The page was built at noon and the last unit sold at 12:01. Who can make the final availability decision?

> [!check] Checkout must check authoritative inventory at reservation time even if the page initially displays an older count.

### A React route hides the Admin tab. What still has to happen when it loads payroll data? {mid, hot, id=1r8mbq}
The server must authenticate the request and authorize the payroll operation. The SPA can use route guards for navigation and handle expired sessions or denied access. Clear user-scoped cached data on account changes.

#### Practice task
Switch from an admin account to a regular one in the same browser. Check the screen and the API.

> [!check] Cached payroll rows disappear and the server denies fresh payroll requests from the regular account.

### Build an autocomplete where an older response arrives last. Which result should the user see? {mid, hot, id=45zc83}
Keep input, active request and result states distinct. Debounce starts, cancel superseded work when possible and check the response's request identity before committing it. Cover keyboard selection and empty results.

#### Practice task
Type ca, then cat. Resolve cat first and ca last. State the final input and suggestion list.

> [!check] The input remains cat and the suggestions belong to cat. The stale ca response cannot overwrite them.
