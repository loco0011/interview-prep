---
id: typescript
title: TypeScript
short: TypeScript
color: #3178c6
blurb: Types vanish at runtime, unions model real states, generics keep information — with pictures that stick.
---

## Cheatsheet
- **Types are a blueprint, not a guard.** They disappear at runtime, so validate JSON (Zod) at the door.
- **`unknown` = "check before use". `any` = "turn off the alarm".**
- **Discriminated union = one shape per state.** Impossible states can't be built.
- **Generics = a labelled box.** `Box<Order>` still knows it holds orders.
- **`T[K]` = "the type of column K".**
- **`satisfies` checks without forgetting.**

## Basics

### Why can TypeScript code compile but still get a string where you typed `number`? {basic, hot, id=igc2qm}
**Key terms**
- **Type erasure:** TypeScript types are removed when compiling to JavaScript, so they don't exist at runtime.
- **Type assertion (`as`):** telling the compiler "trust me, this is type X". No check is performed.
- **Runtime validation (Zod, Valibot):** code that actually checks the data's shape at runtime and produces a typed value.

**Answer:** TypeScript types are **erased at runtime**. `res.json() as Order` is a **promise to the compiler**, not a check. Validate external data at the boundary (Zod, Valibot, io-ts).

> [!remember] A type annotation is a **label on a box**. Writing "eggs" on a box doesn't stop someone putting rocks in it. **Open it and check** at the door.

#### How it works
```ts
const Order = z.object({ id: z.string(), totalCents: z.number().int() });
type Order = z.infer<typeof Order>;
const order = Order.parse(await res.json()); // throws if wrong
```
- After parsing, the rest of the app can trust the type.

> [!real] An API started sending `"1200"` instead of `1200`. `total + tax` became `"120050"` on invoices.

#### Senior follow-up
**"`as` vs validation?"** `as` is a type assertion: "trust me". Use it rarely and never for network data.

#### Practice task
Integer cents required. Classify `1200`, `"1200"`, `12.5`.

> [!check] Only `1200` passes. The string fails on type, `12.5` fails on integer.

### `interface` vs `type` — when do you use each? {basic, hot, id=hrkty9}
**Definitions**
- **`interface`:** declares the shape of an object. It can be **extended** and **merged** (declaring it twice combines the declarations).
- **`type` alias:** gives a name to **any type**: object shapes, unions, tuples, primitives, mapped and conditional types. It cannot be merged.
- **Key difference:** use interfaces for extendable object contracts, and type aliases for unions and type transformations.

> [!remember] An interface is a **form with an "add more fields" section**: others can extend it. A type alias is a **fixed menu of options** (A or B or C).

#### How it works
```ts
interface Plugins { text: TextPlugin }        // others can merge: interface Plugins { image: ImagePlugin }
type JobResult = { s: 'ok'; data: Data } | { s: 'failed'; code: string } | { s: 'pending' };
```

> [!real] Libraries like Express and Vue let you augment their interfaces (`Request`, `ComponentCustomProperties`) via declaration merging.

#### Senior follow-up
**"Performance?"** Interfaces with `extends` are cached better by the compiler than big intersections (`&`).

#### Practice task
Add an image plugin and a failed result with an error code. Which goes where?

> [!check] The plugin merges into the interface. Failed is a union member.

### `any` vs `unknown` vs `never`? {mid, hot, id=18lj0y}
**Definitions**
- **`any`:** turns off type checking for that value. Anything is allowed.
- **`unknown`:** the type-safe "could be anything". You must **narrow** it (with a check) before using it.
- **`never`:** a type with **no possible values**. Used for code that can't be reached and for exhaustive checks.
- **Key difference:** `any` trusts everything, `unknown` trusts nothing until checked, and `never` means "this should be impossible".

> [!remember] `any` = **turning off the smoke alarm**. `unknown` = **a sealed parcel you must inspect**. `never` = **a door that should be bricked up**. If code reaches it, something's wrong.

#### How it works
```ts
function handle(msg: unknown) {
  const m = Message.parse(msg);   // now typed
  switch (m.type) {
    case 'cancel': return cancel(m);
    case 'ship':   return ship(m);
    default: { const _x: never = m; return _x; } // compile error if a case is missing
  }
}
```

> [!real] Queue messages from other teams come in as `unknown`. Invalid ones go to a dead-letter queue.

#### Senior follow-up
**"Ban any?"** Turn on `noImplicitAny`, lint `@typescript-eslint/no-explicit-any`, and allow `unknown` + narrowing.

#### Practice task
`null`, `{}`, and a valid cancel message. Which reaches the cancel handler?

> [!check] Only the valid message.

### Why does `mode: "batch"` become `string`, and how does `as const` fix it? {basic, id=j5w9xh}
**Key terms**
- **Literal type:** a type that is one exact value, e.g. `"batch"` or `42`.
- **Type widening:** TypeScript inferring a general type (`string`) instead of the literal (`"batch"`) for mutable locations such as object properties.
- **`as const` (const assertion):** makes the value deeply `readonly` and keeps literal types.

**Answer:** Object properties are mutable, so TS **widens** `"batch"` to `string`. `as const` makes it `readonly` and keeps the literal `"batch"`.

> [!remember] Writing in **pencil** (could change, so "some string") vs **pen** (`as const`: it's exactly "batch").

#### How it works
```ts
const a = { mode: 'batch' };            // { mode: string }
const b = { mode: 'batch' } as const;   // { readonly mode: "batch" }
const ROLES = ['admin', 'user'] as const;
type Role = typeof ROLES[number];       // 'admin' | 'user'
```

> [!real] Passing a config to a function typed `mode: 'batch' | 'stream'` fails until you add `as const` or a type annotation.

#### Senior follow-up
**"Enums vs const objects?"** Many teams prefer `as const` objects. No runtime enum quirks, and they tree-shake better.

#### Practice task
Inferred type of `mode` with and without `as const`?

> [!check] `string` vs `readonly "batch"`.

## Advanced Types

### What are generics? Give a real example. {mid, hot, id=65gbmy}
**Definition:** **Generics** are type parameters (`<T>`) that let one function, class or type work with **many types** while keeping the specific type information. `Array<string>` and `Page<Order>` are generic types filled in with a concrete type.

**Answer:** `type Page<T> = { rows: T[]; next: string | null }`, so a `Page<Order>` still knows its rows are `Order`.

> [!remember] A **labelled storage box**: the box design is the same, but the label says what's inside, so you know what you'll get when you open it.

#### How it works
```ts
type Page<T> = { rows: T[]; next: string | null };
function mapPage<T, U>(p: Page<T>, f: (t: T) => U): Page<U> {
  return { ...p, rows: p.rows.map(f) };
}
const ids = mapPage(orders, o => o.id); // Page<string>
```
- Add constraints: `<T extends { id: string }>`.

> [!real] `fetchJson<T>()`, `useQuery<T>()`, `Repository<User>`. Every API client uses generics.

#### Senior follow-up
**"Over-using generics?"** If a type parameter is used once, you probably don't need it.

#### Practice task
Map `Page<Order>` to IDs. Output type and cursor?

> [!check] `Page<string>`, same `next` cursor.

### What is type narrowing? {mid, hot, id=1uz4mc}
**Definition:** **Type narrowing** is TypeScript refining a broad type (a union) into a **more specific type** inside a code branch, based on a runtime check: `typeof`, `instanceof`, `in`, an equality check on a tag field, or a user-defined type guard (`x is T`).

> [!remember] A **sorting hat**: once it says "this is a shipped event", you can safely reach for the tracking number.

#### How it works
```ts
type Ev = { kind: 'shipped'; tracking: string } | { kind: 'cancelled'; reason: string };
if (ev.kind === 'shipped') ev.tracking; // ok
function isShipped(e: Ev): e is Extract<Ev, { kind: 'shipped' }> { return e.kind === 'shipped'; }
```

> [!real] Webhook handlers branch on `event.type` (Stripe: `payment_intent.succeeded`, …).

#### Senior follow-up
**"Lying guard?"** A custom guard `x is T` is trusted blindly. If it only checks the tag, bad data gets through. Validate the payload too.

#### Practice task
An object says `shipped` but has no tracking. Accept it?

> [!check] No. A tag alone doesn't prove the fields exist.

### What are discriminated unions, and how do they "make illegal states unrepresentable"? {senior, hot, id=dnhrmx}
**Definition:** A **discriminated (tagged) union** is a union of object types that all share one **literal "tag" property** (e.g. `status: 'paid' | 'failed'`). Checking the tag tells TypeScript exactly which shape you have.

**Answer:** Give each state its own shape: `{ status: 'paid'; receiptUrl: string }` makes the receipt required, so a paid object without one won't compile.

> [!remember] **Different forms for different jobs**: a "paid" form has a mandatory receipt box. One giant form with every box optional lets people submit nonsense.

#### How it works
```ts
type Payment =
  | { status: 'pending'; attemptId: string }
  | { status: 'paid'; receiptUrl: string }
  | { status: 'failed'; reason: string };
// Bad: { status: string; receiptUrl?: string; reason?: string }
```

> [!real] Async UI state: `{ state: 'loading' } | { state: 'error', error } | { state: 'success', data }`. No more `data && !error && !loading`.

#### Senior follow-up
**"Adding `refunded`?"** Every exhaustive `switch` with `never` fails to compile until it's handled. That's the point.

#### Practice task
Add `refunded`. What does the compiler do?

> [!check] Errors in every exhaustive switch until `refunded` is handled.

### Utility types: why is `Partial<User>` wrong for a PATCH body? {mid, hot, id=1yf291}
**Key terms**
- **Utility types:** built-in generic types that transform other types: `Partial<T>` (all optional), `Required<T>`, `Pick<T, K>` (keep only keys K), `Omit<T, K>` (remove keys K), `Readonly<T>`, `Record<K, V>`.

**Answer:** `Partial<User>` makes **every** field optional, including `id` and `role`. Pick the editable fields first: `Partial<Pick<User, 'name' | 'avatar'>>`.

> [!remember] Handing a customer the **whole admin form** with everything optional vs handing them **just the two boxes** they're allowed to fill.

#### How it works
- `Pick`, `Omit`, `Partial`, `Required`, `Readonly`, `Record<K, V>`, `ReturnType`, `Awaited`.
- Types don't block extra JSON fields at runtime. **Allowlist on the server** too.

> [!real] `Partial<User>` let a frontend dev accidentally send `role` in a profile update. The server needed its own allowlist.

#### Senior follow-up
**"Omit vs Pick?"** Prefer `Pick` (allowlist) for security-sensitive shapes. `Omit` leaks new fields automatically.

#### Practice task
User has id, name, avatar, role. Type the update for name and avatar.

> [!check] `Partial<Pick<User, 'name' | 'avatar'>>`, plus a server-side allowlist.

### What are mapped types? {senior, id=1cpgzx}
**Definition:** A **mapped type** creates a new type by **looping over the keys** of an existing type: `{ [K in keyof T]: ... }`. Built-ins like `Partial<T>`, `Readonly<T>` and `Record<K, V>` are mapped types.

**Answer:** `type Errors<T> = { [K in keyof T]?: string }` keeps the error keys in sync with the form fields automatically.

> [!remember] A **photocopier with a filter**: same layout as the original, but every box becomes "optional error message".

#### How it works
```ts
type Errors<T> = { [K in keyof T]?: string };
type Form = { email: string; postalCode: string };
const e: Errors<Form> = { email: 'Required' };
```
- Modifiers: `-?` (remove optional), `readonly`, and key remapping `as`.
- Built-ins like `Partial` and `Readonly` are mapped types.

> [!real] Form libraries (React Hook Form, Formik) type their `errors` this way.

#### Senior follow-up
**"Conditional types?"** `T extends string ? A : B` and `infer`, used when the value type should change the result.

#### Practice task
Add `postalCode`, remove `nickname`. What do the errors allow?

> [!check] `postalCode` is allowed and `nickname` is an error. Everything stays optional.

### What are `keyof` and indexed access types (`T[K]`)? {mid, id=x8wgu9}
**Definitions**
- **`keyof T`:** a union of the property names of `T`. For `{ sku: string; stock: number }` it is `'sku' | 'stock'`.
- **Indexed access type `T[K]`:** the type of property `K` in `T`. `Row['stock']` is `number`.
- **Together:** `function get<T, K extends keyof T>(row: T, key: K): T[K]` returns the exact type of the column you asked for.

> [!remember] A **spreadsheet**: pick a column header (`K`) and you know whether the cells are numbers or text (`T[K]`).

#### How it works
```ts
function get<T, K extends keyof T>(row: T, key: K): T[K] { return row[key]; }
get({ sku: 'A1', stock: 5 }, 'stock'); // number
get({ sku: 'A1', stock: 5 }, 'price'); // ❌ error
```

> [!real] Table and sort components: `sortBy<K extends keyof Row>(key: K)`.

#### Senior follow-up
**"`typeof obj[keyof typeof obj]`?"** Gets a union of an object's values, often used with `as const` maps.

#### Practice task
Row `{ sku: string, stock: number }`. Types for 'sku', 'stock', 'x'?

> [!check] `string`, `number`, and a compile error.

### What does `satisfies` do? {senior, id=z7882p}
**Definition:** The **`satisfies` operator** (TS 4.9+) checks that an expression matches a type **without changing the expression's inferred type**.

**Key difference from an annotation** (`const x: Type = ...`): an annotation *replaces* the inferred type with the wider declared type. `satisfies` validates but keeps the precise literal types.

> [!remember] A **spell-checker** that underlines mistakes but **doesn't rewrite your sentence**. A type annotation rewrites it into the generic form.

#### How it works
```ts
const routes = { home: '/', cart: '/cart' } as const satisfies Record<'home' | 'cart', string>;
routes.home; // type '/' (with `: Record<...>` it would be string)
```

> [!real] Config objects, route maps, theme tokens and i18n keys.

#### Senior follow-up
**"vs `as`?"** `as` can lie. `satisfies` can't, because it errors on mismatches.

#### Practice task
Misspell `cart` as `carts`. What happens?

> [!check] Compile error (missing `cart`, extra `carts`).

## In Practice

### How do you make React props mutually exclusive (href OR onClick)? {mid, hot, id=14guss}
**Key terms**
- **Union type (`A | B`):** a value that is one of several types.
- **`?: never`:** an optional property that can never actually be set, used to forbid a property in one branch of a union.

**Answer:** A **union of prop shapes**, each forbidding the other's fields with `?: never`.

> [!remember] A **fork in the road**: you take the link path **or** the button path. You can't walk both.

#### How it works
```ts
type Props =
  | { as: 'link'; href: string; onClick?: never }
  | { as: 'button'; onClick: () => void; href?: never };
```

> [!real] Design-system `<Button>` components that render either `<a>` or `<button>`.

#### Senior follow-up
**"Without a tag?"** The `?: never` trick alone can work, but a tag gives clearer errors and narrowing.

#### Practice task
Which fails: link-only, button-only, or both together?

> [!check] Both together.

### How do you keep frontend types in sync with the backend? {senior, id=1egzr8}
**Key terms**
- **API schema (OpenAPI, GraphQL SDL):** a machine-readable description of endpoints and their request and response shapes.
- **Code generation:** producing TypeScript types or clients automatically from that schema.
- **Contract testing:** verifying that the real server's responses match the agreed schema (e.g. Pact).

**Answer:** **Generate** types from one schema (OpenAPI → `openapi-typescript`, GraphQL codegen, tRPC, or shared Zod). Add **contract tests**, because the server can drift from its own schema.

> [!remember] Both teams build from **one blueprint**. Then an **inspector** (contract test) checks the building actually matches it.

#### How it works
- CI: regenerate the types → frontend `tsc` fails on a renamed field.
- Contract tests (Pact, schema validation of real responses) catch a server lying about its schema.

> [!real] Renaming `totalCents` → `amountCents` silently broke totals until codegen was added.

#### Senior follow-up
**"Breaking changes?"** Version the API, add new fields first, deprecate, then remove.

#### Practice task
Rename `totalCents` → `amountCents`. What catches old client code, and what catches a wrong schema?

> [!check] `tsc` after regeneration catches the client. A response contract test catches the schema.

### What does `noUncheckedIndexedAccess` do? {mid, id=1f5d78}
**Definition:** **`noUncheckedIndexedAccess`** is a compiler option that adds `| undefined` to the result of indexing into an **index signature or array** (`obj[key]`, `arr[i]`), because the key might not exist.

**Answer:** With it on, `byId[id].total` won't compile until you handle the missing case (`byId[id]?.total`).

> [!remember] A **phone book lookup**: the name might not be there. This flag makes TS remind you every time.

#### How it works
```ts
const byId: Record<string, Order> = {};
byId['x'].total;   // without the flag: compiles, then crashes
byId['x']?.total;  // with the flag: you must handle undefined
```
- Combine it with `strict: true`. Use a `Map` + `.get()`, which is already `T | undefined`.

> [!real] "Cannot read properties of undefined" is the #1 JS runtime error. This flag prevents a big class of it.

#### Senior follow-up
**"Other strict flags?"** `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`.

#### Practice task
An empty dictionary lookup vs a required property. Which needs a missing-value path?

> [!check] The dictionary lookup.

### What does a `.d.ts` file guarantee? {mid, id=b15yqp}
**Definition:** A **declaration file (`.d.ts`)** contains **only type information**, no runtime code. It describes the API of JavaScript code (usually a library) so TypeScript can type-check calls to it. `@types/*` packages are declaration files.

**Answer:** It guarantees nothing at runtime. The compiler trusts it, so if it's wrong, your types are wrong.

> [!remember] A **map drawn by someone else**. Useful, but if they drew a bridge that isn't there, you still fall in the river.

#### How it works
- `declare module 'legacy-lib' { export function parse(s: string): Result; }`
- DefinitelyTyped (`@types/x`) can lag behind the library version.

> [!real] Types said `Date`, but the library returned an ISO string. `.getTime()` crashed in production.

#### Senior follow-up
**"Typing internals?"** Type only what you use. Smaller surface, fewer lies.

#### Practice task
The declaration says `Date`, but you get a string. Which test catches it?

> [!check] An integration test calling the real library and checking the value.

### A partner sends a new status you don't know. How should typed code handle it? {mid, id=1exx5o}
**Key terms**
- **Tolerant reader:** a client designed to accept unknown fields and values without breaking.
- **Exhaustive union:** a union type listing every allowed value. It only covers values known when the client was built.

**Answer:** Don't assume a union covers everything from the network. Parse into `known | { kind: 'unknown'; raw: string }` and take a **safe default** path.

> [!remember] A vending machine gets a **foreign coin**. It shouldn't jam or dispense. It should **return the coin and log it**.

#### How it works
```ts
type Status = 'pending' | 'paid' | { unknown: string };
const parse = (s: string): Status => (s === 'pending' || s === 'paid') ? s : { unknown: s };
```
- Never grant or remove access on an unknown status.

> [!real] Payment providers add statuses (`requires_capture`, `partially_refunded`) without notice.

#### Senior follow-up
**"Tolerant reader?"** Ignore unknown fields and handle unknown enum values explicitly.

#### Practice task
The client knows pending and paid and receives refunded.

> [!check] It takes the unknown path, logs it, and changes no entitlements.
