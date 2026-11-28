---
id: typescript
title: TypeScript
short: TypeScript
color: #3178c6
blurb: Model valid checkout states, validate incoming JSON and catch broken contracts before release.
---

## Cheatsheet
- Validate JSON once at the boundary before relying on its TypeScript type.
- Give each workflow state its own required fields.
- Let a selected key determine the return type with indexed access.

## Basics

### A TypeScript checkout compiles, but a price from JSON is a string. Where should the check happen? {basic, hot, id=igc2qm}
Type annotations disappear at runtime. Validate the response at the network boundary, then pass the parsed model to pricing code. That gives the rest of the application a trustworthy numeric amount.

#### Practice task
Your contract requires an integer in cents. Classify 1200, "1200" and 12.5 without coercion.

> [!check] Accept only 1200. Reject the string for its type and the fraction for violating the minor-unit contract.

### A plugin must extend a registry, while a job result has three exclusive states. Which type fits each? {basic, hot, id=hrkty9}
An exported interface can support declaration merging for an extensible registry. Use a discriminated union type alias for the finite result alternatives. Choose based on how consumers are allowed to extend the contract.

#### Practice task
Add an image plugin and a failed result carrying an error code. Which change belongs in which declaration?

> [!check] The plugin augments the registry interface. A failure is a tagged member of the result union.

### A queue handler receives JSON from another team. What should its type be before validation? {mid, hot, id=18lj0y}
Start with `unknown` so the handler must check the shape before field access. Narrow it to a supported message. Use `never` for unreachable cases after handling every validated variant.

#### Practice task
Feed null, an empty object and a valid cancellation message to your guard. Which can reach the cancellation handler?

> [!check] Only the validated cancellation message. The others follow a defined invalid-message path.

### A config object's mode widens to string. How can you keep "batch" as a literal? {basic, id=j5w9xh}
A mutable object property can widen even when the variable is const. Use a contextual type or `as const` when the configuration is intentionally fixed. Keep runtime validation for values loaded from outside the program.

#### Practice task
Compare the inferred mode of an ordinary object literal with the same literal followed by `as const`.

> [!check] The ordinary mutable property generally widens to string. The const assertion preserves the readonly literal type.

## Advanced Types

### How would you type a page helper so an order page still knows its rows are orders? {mid, hot, id=65gbmy}
Parameterize the row type, for example `type Page<T> = { rows: T[], next: string | null }`. A typed mapping helper can transform rows while retaining pagination metadata.

#### Practice task
Map a Page of orders to a page of order IDs. What should the output type and cursor be?

> [!check] With string IDs, the result is Page<string> and retains the original next cursor.

### An event can carry either a tracking number or a cancellation reason. How do you access each safely? {mid, hot, id=1uz4mc}
Give the variants a literal kind and branch on that kind. TypeScript narrows the fields in each branch. At an untrusted boundary, validate both the tag and the corresponding payload before making that claim.

#### Practice task
An incoming object says shipped but lacks tracking. Should your runtime guard accept it?

> [!check] Reject it. A recognized tag alone does not establish the required fields.

### How would you make a "paid" response without a receipt impossible to construct? {senior, hot, id=dnhrmx}
Use a discriminated union. A paid variant requires a receipt, a pending variant carries an attempt ID, and a failed variant carries a reason. One object with several optional fields allows invalid combinations.

#### Practice task
Add a refunded variant to an exhaustive switch with a never check. What feedback should the compiler give?

> [!check] Every unhandled exhaustive switch should fail type checking until the refunded case has defined behavior.

### A profile PATCH accepts two fields. Why is `Partial<User>` too permissive? {mid, hot, id=1yf291}
Partial makes every property optional, including server-owned fields. Select the editable keys first with `Pick` and then apply `Partial`. Independently allowlist the incoming payload at runtime.

#### Practice task
From id, name, avatar and role, write the update type for name and avatar only.

> [!check] Use `Partial<Pick<User, 'name' | 'avatar'>>` and reject or discard unrecognized input fields on the server.

### A form needs an optional validation error for each field. How would you keep the keys synchronized? {senior, id=1cpgzx}
A mapped type can derive the error map from the form shape, such as `type Errors<T> = { [K in keyof T]?: string }`. Add a conditional type only when the value type genuinely changes the result.

#### Practice task
Add postalCode to the form and remove nickname. Which error properties should type checking now allow?

> [!check] postalCode becomes valid, nickname becomes unknown and every remaining error is still optional.

### How do you write a table accessor that returns the precise type of the chosen column? {mid, id=x8wgu9}
Constrain the key to `K extends keyof T` and return `T[K]`. The key determines the value type even when several columns have different types.

#### Practice task
For a row with string sku and numeric stock, predict the type for each literal key and try an unknown key.

> [!check] sku returns string, stock returns number and a literal key outside the row shape is rejected.

### A route map needs exhaustive keys and precise literal values. What does `satisfies` buy you? {senior, id=z7882p}
Check the object against a route-map contract with `satisfies`. Pair it with `as const` when you also need literal paths. This checks the declared shape while preserving the useful inferred type of the expression.

#### Practice task
Require home and cart routes, then misspell cart as carts in the literal. What should happen?

> [!check] The map fails the contract at compile time. A valid const map retains the literal path for home.

## In Practice

### A React prop lets a caller supply both a link URL and a submit handler. How would you rule that out? {mid, hot, id=14guss}
Model link and submit modes as separate tagged prop types. Require href in link mode and an action in submit mode. Mark forbidden properties optional never when mixed objects must also be rejected.

#### Practice task
Write one valid example per mode and one mixed object. Which call should fail type checking?

> [!check] The mixed object fails. Each valid example supplies the required property for its tag.

### A backend renames a response field and the frontend still builds. How would you catch that before release? {senior, id=1egzr8}
Publish a versioned API schema, generate client types from it and run consumer builds against the proposed schema. Add contract tests against actual server responses because a server can drift from its schema.

#### Practice task
Rename totalCents to amountCents. Which check catches outdated client code and which catches an inaccurate schema?

> [!check] Type checking catches old client property access after regeneration. A response contract test catches the server sending data inconsistent with the published schema.

### A lookup by order ID compiles and then crashes when the key is absent. Which compiler check helps? {mid, id=1f5d78}
For a string-indexed dictionary, `noUncheckedIndexedAccess` includes undefined in indexed reads. With strict null checking, the caller must handle the missing row before accessing its fields.

#### Practice task
Compare an empty dictionary lookup with an explicit required property read. Which one needs a missing-value path?

> [!check] A lookup through the index signature can miss. An explicitly required property on a validated object retains its declared type.

### An untyped library gains a declaration file. What does that file actually guarantee? {mid, id=b15yqp}
A declaration describes the contract the compiler assumes. It has no runtime effect. Write the smallest accurate surface and exercise the real library in an integration test for important return shapes.

#### Practice task
A declaration promises a Date, but the library returns an ISO string. Which test exposes the mismatch?

> [!check] Call the real library and verify the returned value or use a Date method. A compile-only test trusts the declaration.

### A partner adds a new status string. How should a typed client handle it? {mid, id=1exx5o}
A literal union is convenient for known wire values, but a remote service can send more. Parse the raw string into a known status or an explicit unknown state and retain the original value for diagnostics.

#### Practice task
The client knows pending and paid. Predict its behavior on refunded before the client is upgraded.

> [!check] It takes the unknown-status path and avoids granting or removing entitlements based on an unrecognized value.
