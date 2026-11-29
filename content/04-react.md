---
id: react
title: React
short: React
color: #0ea5c6
blurb: Keys, state, hooks, memoization, rendering strategies and race conditions — each with a picture.
---

## Cheatsheet
- **State lives at a position in the tree.** Same position + same type + same key = same state.
- **Keys are name tags, not seat numbers.** Use stable IDs, never the index for reorderable lists.
- **Render ≠ DOM update.** React may re-render without touching the DOM.
- **Effects = sync with the outside world.** Every subscribe needs a matching unsubscribe.
- **Derive, don't duplicate.** If it can be computed from state, don't store it.
- **Old response arriving late? Ignore it** (request ID or AbortController).

## Fundamentals

### How do you reset a component's state when a prop changes? {basic, hot, id=cexogu}
**Key terms**
- **Component state:** data owned by a component instance (`useState`), preserved between renders.
- **`key` prop:** an identity React uses to match elements between renders. A different key makes React create a new instance with fresh state.

**Answer:** Give it a **`key`** tied to that prop: `<Composer key={recipientId} />`. A new key makes React unmount the old instance and mount a fresh one. [React docs](https://react.dev/learn/preserving-and-resetting-state)

> [!remember] A key is a **name tag**. Change the name tag and React treats them as a **new person** with an empty notebook.

#### How it works
- React keeps state by **position + component type + key**.
- Same position and same type means the state survives, even if props change.
- Want drafts per recipient? Store `drafts[recipientId]` higher up instead.

> [!real] Chat apps: switching conversations should never show the previous person's half-typed message.

#### Senior follow-up
**"Why not `useEffect(() => setDraft(''), [id])`?"** It renders once with the stale draft, then resets. That's a flash plus an extra render. Use the key.

#### Practice task
Type to Ana, switch to Bo, go back to Ana. What happens with a key vs a draft store?

> [!check] Key: Ana's draft is gone. Store keyed by recipient: Ana's draft comes back.

### Why shouldn't you use array index as a key? {basic, hot, id=1dv91g}
**Key terms**
- **Reconciliation:** React's process of comparing the new element tree with the previous one to decide what to update.
- **`key`:** a stable identifier for list items that tells React which item is which across renders.

**Answer:** When items are **inserted, removed or sorted**, indexes shift, so state and inputs **stick to the wrong item**. Use a stable unique ID.

> [!remember] Index keys are **seat numbers**. If people swap seats, the coat on seat 2 now "belongs" to someone else. ID keys are **name tags** that move with the person.

#### How it works
- Index keys are fine only for static lists that never reorder and have no state.
- Don't use `Math.random()` keys. They remount every render.

> [!real] Sorting a cart moved the typed quantity from "Tea" to "Mug". Customers ordered the wrong items.

#### Senior follow-up
**"Same product twice?"** Key by **cart-line ID**, not product ID.

#### Practice task
Edit line B in `[A, B]`, then insert C at the start. With index keys, which item shows B's input?

> [!check] A (now at index 1). With ID keys, B keeps it.

### What's the difference between render and commit? Why re-render with no DOM change? {mid, hot, id=sp3hoo}
**Definitions**
- **Render phase:** React calls your components to compute what the UI *should* look like (a new virtual tree) and compares it with the previous one (reconciliation). Pure computation, no DOM changes.
- **Commit phase:** React applies only the **differences** to the real DOM and runs effects.
- **Key difference:** a component can render without causing any commit. Re-rendering costs CPU even when the DOM ends up identical.

> [!remember] Render is an **architect redrawing plans**. Commit is **builders changing the house**. Redrawing identical plans still takes the architect's time.

#### How it works
- Re-render triggers: state change, parent re-render, context change.
- Use **React DevTools Profiler** → "Why did this render?".
- Fix the expensive part (move state down, `memo`, `useMemo`), **after** measuring.

> [!real] A list formatting 5,000 prices with `Intl.NumberFormat` on every keystroke in an unrelated search box.

#### Senior follow-up
**"React Compiler?"** React 19's compiler auto-memoizes, reducing the need for manual `useMemo`/`useCallback`.

#### Practice task
What measurement shows wasted work with few DOM changes?

> [!check] A Profiler recording showing repeated expensive renders during unrelated input.

### Controlled vs uncontrolled inputs? {basic, id=sqrxyb}
**Definitions**
- **Controlled input:** its value is stored in **React state** and set with `value` + `onChange`. React is the single source of truth.
- **Uncontrolled input:** the **DOM** keeps the value. You read it when needed with a ref or `FormData`, and set the initial value with `defaultValue`.
- **Key difference:** controlled gives you the value on every keystroke (live validation, formatting). Uncontrolled is simpler and causes fewer re-renders.

> [!remember] Controlled is a **teacher watching every keystroke**. Uncontrolled is **marking the paper at the end**.

#### How it works
- Live validation, disabling Submit, formatting while typing → controlled.
- Simple forms → uncontrolled + `FormData` (React 19 form actions do this nicely).
- Libraries like React Hook Form are mostly uncontrolled for performance.

> [!real] A 40-field insurance form re-rendered on every keystroke. Switching to React Hook Form fixed the lag.

#### Senior follow-up
**"Warning: changing uncontrolled to controlled?"** `value` started as `undefined`. Initialise with `''`.

#### Practice task
Paste a valid email, then clear it. Field and button states?

> [!check] The field matches state. The button enables, then disables.

### Why should you derive values instead of storing them? {basic, id=wqlxc4}
**Key terms**
- **Single source of truth:** each piece of data is stored in one place only.
- **Derived state:** a value calculated from existing state or props during render (e.g. a count from an array) instead of being stored separately.

**Answer:** Storing the same fact twice means they **drift apart**. Keep one source of truth (the cart items) and **calculate** the badge count during render.

> [!remember] Two clocks in a house **never agree**. Have one clock and look at it from every room.

#### How it works
```js
const count = items.reduce((n, i) => n + i.qty, 0); // no useState, no useEffect
```
- If it's expensive, use `useMemo`. Still derived, not duplicated.
- Agree on what the badge means: lines or total quantity?

> [!real] A badge stored separately missed a "remove item" path and showed 3 while the cart showed 2.

#### Senior follow-up
**"Smell?"** `useEffect(() => setX(f(y)), [y])` almost always means "derive it instead".

#### Practice task
2 × tea + 1 mug. Remove one tea. Line count vs quantity?

> [!check] Lines stay at 2. Quantity goes 3 → 2.

## Hooks

### What does the `useEffect` cleanup do? Give a real bug it prevents. {mid, hot, id=1ijgvs}
**Definition:** The **cleanup function** is the function you return from `useEffect`. React runs it **before the effect runs again** (when dependencies change) and **when the component unmounts**. Its job is to undo the effect: unsubscribe, clear timers, abort requests.

**Answer:** Without cleanup, switching chat rooms leaves the old room's subscription active, so its messages keep arriving.

> [!remember] Leaving a hotel room: **check out** (cleanup) before checking into the next one, or you get charged for both.

#### How it works
```js
useEffect(() => {
  const sub = chat.subscribe(roomId, addMessage);
  return () => sub.unsubscribe();
}, [roomId]);
```
- In development, StrictMode runs setup → cleanup → setup to expose missing cleanups.

> [!real] Switching chat rooms showed messages from the previous room, because the old socket subscription was never removed.

#### Senior follow-up
**"Do you need an effect at all?"** Only to sync with something **outside React**. Data from props or state should be derived. Event logic goes in handlers.

#### Practice task
Trace setup and cleanup for room A → room B → unmount.

> [!check] Subscribe A → unsubscribe A → subscribe B → unsubscribe B.

### Why does `React.memo` still re-render? {mid, hot, id=axo2nr}
**Key terms**
- **`React.memo`:** wraps a component so it skips re-rendering when its props are **shallowly equal** to the previous props.
- **Referential equality:** two objects or functions are equal only if they are the **same instance** (`{}` !== `{}`).
- **`useMemo` / `useCallback`:** keep the same object or function instance between renders until their dependencies change.

**Answer:** `memo` compares props **by reference**. A new object, array or function created on each parent render (`options={{...}}`, `onClick={() => ...}`) is "different" every time.

> [!remember] Handing over a **photocopy** of the same letter. It *looks* identical, but it's not the *same piece of paper*, so memo says "changed".

#### How it works
- Stabilise with `useMemo` (objects) and `useCallback` (functions), or move constants outside the component.
- Only bother if Profiler shows the child is expensive.

> [!real] A data grid wrapped in `memo` still re-rendered on every keystroke because of `columns={[...]}` inline.

#### Senior follow-up
**"Is useCallback always good?"** No. It has a cost and adds noise. Use it when a memoized child or an effect dependency needs a stable reference.

#### Practice task
`rows` is stable, but `options` is a new object every render. What does memo see?

> [!check] `options` changed, so it re-renders every time.

### `useRef` vs `useState`? {basic, id=1juqdb}
**Definitions**
- **`useState`:** stores a value across renders. **Updating it schedules a re-render.**
- **`useRef`:** returns a mutable object `{ current }` that persists across renders. **Changing `.current` does not re-render.**
- **Key difference:** use state for values shown on screen, and refs for values the UI doesn't display (timer IDs, DOM nodes, previous values).

> [!remember] State is the **scoreboard**: change it and everyone sees it. A ref is **your pocket**: you can keep things there, nobody gets notified.

#### How it works
```js
const timer = useRef(null);
timer.current = setInterval(tick, 1000);
useEffect(() => () => clearInterval(timer.current), []);
```
- Don't read or write `ref.current` during render for UI values. Show those through state.

> [!real] Storing the interval ID in state caused an extra render and lost the handle on fast clicks.

#### Senior follow-up
**"forwardRef?"** In React 19, `ref` is a normal prop for function components.

#### Practice task
Start, stop, restart. What does the ref hold?

> [!check] Handle 1 → null → handle 2.

### When do you use `useReducer` instead of `useState`? {mid, id=qkjeer}
**Definitions**
- **`useState`:** holds one independent piece of state with a setter.
- **`useReducer`:** holds state that is updated by **dispatching actions** to a pure `reducer(state, action) → newState` function.
- **Key difference:** a reducer puts all transition rules in one place. Use it when several values change together or only certain transitions are allowed.

**Answer:** "Submitting" and "failed" shown at once means two booleans. Replace them with one `status` field managed by a reducer.

> [!remember] Booleans are **separate light switches**: you can turn on "submitting" and "failed" together. A reducer is a **traffic light**: only one colour at a time.

#### How it works
```js
// status: 'idle' | 'submitting' | 'failed' | 'success'
function reducer(s, a) {
  switch (a.type) {
    case 'submit': return { status: 'submitting', attempt: s.attempt + 1 };
    case 'fail':   return a.attempt === s.attempt ? { ...s, status: 'failed' } : s;
    default:       return s;
  }
}
```

> [!real] Checkout showed "Processing…" and "Payment failed" at the same time from two booleans.

#### Senior follow-up
**"Bigger flows?"** State machines (XState) for wizards and payment flows.

#### Practice task
idle → submitting → failed → retry. What's the status after retry, and which response counts?

> [!check] Submitting again (attempt 2). Only attempt 2's response decides.

### How do you write a reusable custom hook (e.g. `useWindowWidth`)? {mid, hot, id=z089yi}
**Key terms**
- **Custom hook:** a function whose name starts with `use` and that calls other hooks, used to reuse stateful logic.
- **`useSyncExternalStore`:** the React hook for subscribing to an external data source (browser APIs, stores) safely.

**Answer:** A function starting with `use` that calls other hooks. It shares **logic**, not state. Each component using it gets its **own** state. Always remove listeners in cleanup.

> [!remember] A custom hook is a **recipe**, not a **shared dish**. Everyone cooking it gets their own plate.

#### How it works
```js
function useWindowWidth() {
  const [w, setW] = useState(window.innerWidth);
  useEffect(() => {
    const on = () => setW(window.innerWidth);
    window.addEventListener('resize', on);
    return () => window.removeEventListener('resize', on);
  }, []);
  return w;
}
```
- For one shared subscription across many components → `useSyncExternalStore`.

> [!real] Hooks like `useDebounce`, `useMediaQuery`, `useOnlineStatus` are in every production codebase.

#### Senior follow-up
**"SSR?"** `window` doesn't exist on the server. Guard it, or use `useSyncExternalStore` with `getServerSnapshot`.

#### Practice task
Two components use it and one unmounts. How many listeners?

> [!check] 1. After both unmount: 0.

### What are the Rules of Hooks, and why do they exist? {basic, id=1gf5ni}
**Definition:** The **Rules of Hooks** are: (1) call hooks only at the **top level** of a component or custom hook, never inside conditions, loops or after an early `return`; (2) call them only from React function components or custom hooks. They exist because React identifies each hook **by its call order** on every render.

**Answer:** A "hooks order" error after login means a hook is skipped on one render, usually because of an early `return` placed above it.

> [!remember] React is a **coat-check counting tickets in order**: 1st, 2nd, 3rd. Skip one and everyone gets the wrong coat.

#### How it works
- Error: "Rendered more hooks than during the previous render".
- Fix: move the conditional **inside** the hook, or split into a child component that only mounts when needed.
- ESLint `react-hooks/rules-of-hooks` catches it.

> [!real] `if (!user) return <Spinner/>` placed **before** a `useEffect` crashed right after login.

#### Senior follow-up
**"`use()` in React 19?"** It's the one exception: `use(promise)` / `use(context)` can be called conditionally.

#### Practice task
Show a loading screen, then subscribe to messages, without breaking hook order.

> [!check] Render a `<Messages/>` child once the account loads. The child owns the subscription hook.

### What is a stale closure? Why does my interval always show 1? {senior, id=19vpzf}
**Definition:** A **stale closure** is a function that captured a variable's value from an **earlier render** and keeps using that old value after the state has changed.

**Answer:** The interval callback captured `count = 0` from the first render, so `setCount(count + 1)` always sets 1. Use the functional form `setCount(c => c + 1)`, which always receives the latest value.

> [!remember] A **photo** of the scoreboard at kick-off. Looking at the photo always shows 0–0. Ask for the **live score** instead (functional update).

#### How it works
```js
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```
- For reading the latest props in callbacks: a ref updated every render, or `useEffectEvent` (React 19.2+).

> [!real] Chat "typing…" indicators and polling timers using stale state are a top React bug.

#### Senior follow-up
**"Why not just add count to deps?"** That recreates the interval every second. It works, but the timing drifts.

#### Practice task
Starting at 0, compare 3 calls of `setCount(count + 1)` vs 3 functional updates.

> [!check] Stale: 1, 1, 1. Functional: 1, 2, 3.

## State Management

### How do you handle optimistic updates without overwriting someone else's changes? {senior, id=4myrjg}
**Key terms**
- **Optimistic update:** updating the UI immediately as if the server request will succeed, and rolling back if it fails.
- **Optimistic concurrency control:** saving with the version you read (`WHERE version = 7`). If someone else saved first, the write affects 0 rows and you have a **conflict**.
- **ETag / `If-Match`:** the HTTP mechanism for the same check. The server returns `412 Precondition Failed` on mismatch.

**Answer:** Send the **version you loaded** with the save. The server updates only `WHERE version = 7`. If 0 rows change, there's a **conflict**: keep the user's draft, show the latest data, let them merge.

> [!remember] Editing a shared Google Doc offline: when you reconnect, you don't **delete** your colleague's changes. You **compare and merge**.

#### How it works
- Optimistic UI: show "saved" immediately, **roll back** on failure.
- HTTP: `If-Match: "v7"` → `412 Precondition Failed` on conflict.
- TanStack Query: `onMutate` (optimistic) → `onError` (rollback) → `onSettled` (refetch).

> [!real] Support tools (Zendesk-style) where two agents edit the same ticket.

#### Senior follow-up
**"Real-time collaboration?"** CRDTs (Yjs) or operational transforms merge automatically.

#### Practice task
Ana and Bo open v7. Ana saves (v8). Bo's UI already says "Saved". What happens?

> [!check] Bo's update matches 0 rows. Keep v8, show Bo's draft next to the latest version, and let Bo save again.

### Server state vs client state — where should each live? {mid, hot, id=ngjfat}
**Definitions**
- **Server state:** data that lives on the server and is fetched (orders, users). It can be stale, needs caching, refetching and invalidation.
- **Client state:** data that exists only in the browser (theme, open modal, form draft).
- **Key difference:** server state is a *cached copy* of someone else's data, while client state is *owned* by the UI. Use a data-fetching library (TanStack Query, SWR) for the first, and component state or context for the second.

> [!remember] Server data is a **library book**: borrowed, can go stale, return and refresh it. Theme is **your house paint**. A draft is a **sticky note on your desk**.

#### How it works
- Putting API data in Redux means re-inventing caching, loading and invalidation by hand.
- Lift state only as high as the components that need it.

> [!real] Teams removed most of their Redux code after moving fetch logic to TanStack Query.

#### Senior follow-up
**"When Redux/Zustand?"** Complex client-only state shared widely (an editor, a multi-step builder).

#### Practice task
Leave the page and come back, then change the theme. What refreshes, persists, resets?

> [!check] Orders refetch if stale, the theme persists, the local draft resets (unless you chose to save it).

### Why can React Context cause performance problems? {senior, id=1eyad6}
**Key terms**
- **React Context:** a way to pass a value deep through the component tree without props (`createContext`, `Provider`, `useContext`).
- **Context consumer re-render:** every component that reads a context re-renders whenever the provider's `value` changes (compared by reference).

**Answer:** **Every consumer re-renders when the provider's value changes.** Putting fast-changing data (search text) next to slow data (theme) in one context re-renders all theme users on every keystroke.

> [!remember] A **group chat**: if you post every keystroke, everyone's phone buzzes. Make **separate groups** for separate topics.

#### How it works
- Split contexts by how often they change.
- Memoise the value: `useMemo(() => ({ theme, toggle }), [theme])`.
- High-frequency shared state → Zustand/Jotai with selectors.

> [!real] A global `AppContext` holding everything made the whole app re-render on each input.

#### Senior follow-up
**"Context is…"** a dependency-injection tool, not a state manager.

#### Practice task
After splitting the provider, which consumer stops re-rendering on keystrokes?

> [!check] The components that only read the theme.

## Performance

### A 2,000-row list freezes while filtering. What do you do first? {senior, hot, id=6o7qqq}
**Key terms**
- **Profiling:** measuring where time is actually spent (React DevTools Profiler, the browser Performance panel).
- **Virtualization (windowing):** rendering only the rows visible in the viewport.
- **Memoization:** caching a computed result so it isn't recalculated when inputs haven't changed.

**Answer:** **Profile first.** If **mounting rows** is slow → **virtualize** (render only visible rows). If **filtering** is slow → better algorithm, `useMemo`, or a Web Worker.

> [!remember] Don't buy a faster car if you're **stuck at a red light**. Find where the time goes.

#### How it works
- Virtualization: TanStack Virtual / react-window render ~30 rows instead of 2,000.
- Profiler shows render time per component.

> [!real] Profiling showed 8 ms filtering and 180 ms mounting. Virtualization fixed it, `useMemo` would have saved 8 ms.

#### Senior follow-up
**"Trade-offs of virtualization?"** Ctrl+F can't find off-screen rows, plus accessibility and variable-height complexity.

#### Practice task
8 ms filter, 180 ms mount. Which fix wins?

> [!check] Virtualization (it targets the 180 ms).

### What do `useTransition` and `useDeferredValue` do? {senior, id=13vstg}
**Key terms**
- **Concurrent rendering:** React 18+ can prepare a render in the background and interrupt it for more urgent updates.
- **`useTransition`:** marks a state update you trigger as **non-urgent** (a transition) and gives you an `isPending` flag.
- **`useDeferredValue`:** gives you a version of a value that **lags behind** during urgent updates, so expensive children render later.

**Answer:** They mark updates as **non-urgent**. Typing stays instant while the expensive results render "in the background" and can be interrupted.

> [!remember] A **restaurant**: take the customer's order immediately (urgent). Cooking can take a moment. Don't make them wait at the door while you cook.

#### How it works
```js
const [q, setQ] = useState('');
const deferredQ = useDeferredValue(q);
<input value={q} onChange={e => setQ(e.target.value)} />
<Results query={deferredQ} />   // memoized, renders with lag
```
- `startTransition(() => setResults(...))` when you own the state update.
- `isPending` lets you show a subtle "updating" state.

> [!real] Search-as-you-type in large catalogues and dashboards.

#### Senior follow-up
**"Debounce vs deferred?"** Debounce delays the **work** by a fixed time. Deferred renders as soon as the CPU allows and can interrupt. Use debounce for network calls.

#### Practice task
Type two letters fast. What must always be up to date?

> [!check] The input text. The results can briefly lag.

## Patterns & Ecosystem

### What are error boundaries, and what don't they catch? {mid, id=19j6kh}
**Definition:** An **error boundary** is a React component that catches JavaScript errors **thrown while rendering** its child components and shows a fallback UI instead of crashing the whole tree. It's implemented with `getDerivedStateFromError` / `componentDidCatch`, or the `react-error-boundary` package.

**It does not catch** errors in event handlers, asynchronous code (`fetch`, `setTimeout`), server-side rendering, or errors in the boundary itself.

> [!remember] **Circuit breakers per room**: a fault in the kitchen shouldn't black out the whole house.

#### How it works
- Wrap independent areas (each widget), not just the whole app.
- Use the `react-error-boundary` package (`onReset`, `resetKeys`) and log to Sentry.
- Fetch failures → error state in your data layer.

> [!real] One chart throwing on `undefined.map` blanked the entire admin dashboard.

#### Senior follow-up
**"Suspense?"** Suspense handles *loading*, error boundaries handle *failure*. They're usually paired.

#### Practice task
A chart throws during render vs its fetch returns 503. What handles each?

> [!check] Render throw → error boundary. 503 → fetch layer error state with retry.

### Custom hooks vs HOCs vs render props? {mid, id=1vob7j}
**Definitions**
- **Custom hook:** a function starting with `use` that reuses **stateful logic** between components (`useConnection()`).
- **HOC (Higher-Order Component):** a function that takes a component and **returns a new wrapped component** with extra props (`withAuth(Page)`).
- **Render prop:** a component that receives a **function as a prop** and calls it to decide what to render (`<Mouse render={pos => ...} />`).
- **Key difference:** all three share logic. Hooks do it without adding wrapper components and are the modern default.

> [!remember] A hook gives you **the ingredients**. A render prop gives you **ingredients plus a plate** you must use.

#### How it works
- Hook: `const status = useConnection()`. Each screen renders its own UI.
- Headless UI libraries (Radix, Headless UI, TanStack Table) follow this idea.

> [!real] Three screens copied the same WebSocket logic. One `useConnection()` replaced it.

#### Senior follow-up
**"Compound components?"** `<Tabs><Tabs.List/><Tabs.Panel/></Tabs>` share state via context. Great for design systems.

#### Practice task
What's the smallest return value a connection indicator needs?

> [!check] Just the status (`'online' | 'offline' | 'reconnecting'`).

### CSR vs SSR vs SSG vs ISR — which for a product page? {mid, hot, id=1hl4ir}
**Definitions**
- **CSR (Client-Side Rendering):** the server sends an almost empty HTML page, and JavaScript fetches data and builds the UI in the browser.
- **SSR (Server-Side Rendering):** the server builds full HTML **on every request**.
- **SSG (Static Site Generation):** HTML is built **once at build time** and served from a CDN.
- **ISR (Incremental Static Regeneration):** static pages that are **rebuilt in the background** after a set time or on demand.
- **Key difference:** they trade freshness against speed and server cost. CSR is the worst for SEO and first paint, SSG/ISR the fastest, and SSR the freshest.

> [!remember] A **printed menu** (static) plus a **"today's specials" chalkboard** (fresh). The **kitchen** still confirms they have it when you order.

#### How it works
- CSR: blank HTML, JS fetches. Bad SEO, slow first paint.
- SSR: fresh HTML each request. Costs server time.
- SSG/ISR: built ahead, revalidated every N seconds.
- Next.js App Router: Server Components + streaming + per-fetch caching.

> [!real] E-commerce pages: ISR for product content, client fetch for live stock, server check at "Add to cart" or checkout.

#### Senior follow-up
**"Hydration errors?"** The server HTML differs from the first client render (dates, `Math.random`, `window`).

#### Practice task
The page was built at 12:00 and the last unit sold at 12:01. Who decides availability?

> [!check] The checkout's server-side inventory check.

### Is hiding the Admin tab enough security? {mid, hot, id=1r8mbq}
**Key terms**
- **Client-side route guard:** code in the SPA that hides or redirects routes based on the user's role. It only affects the UI.
- **Server-side authorization:** the API checking permissions on every request. This is the actual security boundary.
- **401 vs 403:** not authenticated (log in again) vs authenticated but not allowed.

**Answer:** No. **The frontend is not a security boundary.** Anyone can call the API directly. The server must authorise every request. Route guards are just UX.

> [!remember] Hiding the "Staff only" sign doesn't **lock the door**.

#### How it works
- Server: check the role or permission on every endpoint.
- Client: hide UI, handle 401 (re-login) and 403 (no access).
- On logout or account switch: **clear the cache** (`queryClient.clear()`).

> [!real] A payroll API that checked only "is logged in" was found by a curious employee using DevTools.

#### Senior follow-up
**"Secrets in env vars?"** Anything in the bundle (`NEXT_PUBLIC_`, `VITE_`) is public.

#### Practice task
Switch from admin to a regular account in the same browser. Check the screen and the API.

> [!check] Cached payroll data is cleared and the API denies new requests.

### Build an autocomplete — how do you handle out-of-order responses? {mid, hot, id=45zc83}
**Key terms**
- **Race condition (out-of-order responses):** responses arriving in a different order than the requests were sent.
- **Debounce:** waiting until the user stops typing for N ms before sending a request.
- **`AbortController`:** an API to cancel an in-flight `fetch`.

**Answer:** **Debounce** input, **abort** the previous request, and **ignore responses that aren't for the latest query**. Otherwise "ca" results can overwrite "cat".

> [!remember] Asking two questions; the **first answer arrives last**. Match each answer to its question before you listen.

#### How it works
```js
useEffect(() => {
  const ctrl = new AbortController();
  const t = setTimeout(() =>
    fetch(`/search?q=${encodeURIComponent(q)}`, { signal: ctrl.signal })
      .then(r => r.json()).then(setResults).catch(() => {}), 250);
  return () => { clearTimeout(t); ctrl.abort(); };
}, [q]);
```
- Also: keyboard navigation (↑↓ Enter Esc), ARIA combobox roles, empty state.

> [!real] TanStack Query handles this automatically by keying on `['search', q]`.

#### Senior follow-up
**"Cache?"** Cache by query so backspacing is instant. Set a minimum query length.

#### Practice task
Type "ca" then "cat". "cat" resolves first, "ca" last. What shows?

> [!check] Input "cat" with "cat" results. The stale "ca" is ignored.
