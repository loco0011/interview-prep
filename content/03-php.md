---
id: php
title: PHP
short: PHP
color: #7b7fc4
blurb: Comparisons, PHP-FPM, OOP, PHP 8 features, security and Composer — short answers you can say aloud.
---

## Cheatsheet
- **`==` guesses, `===` checks.** IDs like "0012" stay strings and are compared with `===`.
- **PHP-FPM worker = a phone line.** Waiting on an API still keeps the line busy.
- **Objects are passed as a handle.** Changing a property changes the original. Reassigning doesn't.
- **`new static` = "whoever called me". `new self` = "where I'm written".**
- **Bind values in PDO; whitelist column names.**
- **Commit `composer.lock`; deploy with `composer install`.**

## Core PHP

### `==` vs `===` — why does `"0012" == "12"` matter? {basic, hot, id=11r9xy}
**Short answer:** `==` converts types first. Two numeric strings are compared **as numbers**, so `"0012" == "12"` is `true`. `===` compares type **and** value, so it's `false`.

> [!remember] `==` is a **lazy bouncer** who says "close enough". `===` is a **strict one** checking the exact ID card.

#### How it works
- `"1e3" == "1000"` → true. `null == false` → true. `"abc" == 0` → **false in PHP 8** (it was true in PHP 7).
- Keep codes, phone numbers and postcodes as **strings** end to end.
- `in_array($x, $list, true)` and `array_search(..., true)` use strict mode.

> [!real] Product imports merged SKU "0012" with "12" and overwrote stock for the wrong item.

#### Senior follow-up
**"Security angle?"** Loose comparison of hashes (`"0e123" == "0e456"` is true) caused real auth bypasses. Use `hash_equals()` for secrets.

#### Practice task
Predict `"0012" == "12"` and `"0012" === "12"`.

> [!check] `true` and `false`.

### `include` vs `require` vs `require_once` — what should a missing config do? {basic, id=1g3smi}
**Short answer:** `include` only **warns** and keeps running. `require` **stops** (fatal error). Required bootstrap and config should fail fast with `require_once`. Classes should come from Composer autoloading.

> [!remember] `include` = "the recipe page is missing, I'll guess". `require` = "**no recipe, no cooking**."

#### How it works
- `_once` prevents a file being loaded twice (no "function already declared" errors).
- PSR-4 autoloading loads classes on first use. No manual includes needed.

> [!real] A worker with a missing `.env` started, used default DB credentials, and failed every job silently. Fail at boot instead.

#### Senior follow-up
**"How do you fail fast on config?"** Validate required env vars at startup and throw if any are missing.

#### Practice task
The bootstrap file is missing. What should happen before the first job?

> [!check] Startup fails with a clear error. No jobs are consumed.

### How do PHP sessions work, and why does the cart vanish across servers? {basic, hot, id=1qusxv}
**Short answer:** The cookie holds only a **session ID**. The data lives on the server, by default in **local files**. Another server doesn't have that file, so the cart is empty. Store sessions in **Redis or the DB**.

> [!remember] A **coat-check ticket**. The ticket works only at the cloakroom that has your coat. Use **one shared cloakroom** for all servers.

#### How it works
- `session.save_handler = redis`, or Laravel's `SESSION_DRIVER=redis`.
- Sticky sessions hide the problem until that server dies.
- Cookie flags: `HttpOnly`, `Secure`, `SameSite=Lax`.

> [!real] Carts emptied at random after adding a second server behind a load balancer.

#### Senior follow-up
**"Session locking?"** File sessions lock per request, so parallel AJAX calls queue. Redis handlers often don't lock. Know which one you use.

#### Practice task
Add an item on server A, then send the same cookie to server B. What proves the fix?

> [!check] Both return the same cart, even after A is removed.

### `$_GET`, `$_POST`, `$_REQUEST`, JSON body — which do you read? {basic, id=1iyn1y}
**Short answer:** Read from the **one source your API contract defines**. Query string → `$_GET`, form body → `$_POST`, JSON → `json_decode(file_get_contents('php://input'), true)`. Avoid `$_REQUEST`, because it mixes them.

> [!remember] Take the package from the **front door** you told the courier, not whichever door has something.

#### How it works
- `$_POST` is empty for JSON requests. That's the most common "why is my data empty" bug.
- Validate the type and shape after reading.

> [!real] `$_REQUEST['page']` picked the body value over the query on POST, causing a pagination bug.

#### Senior follow-up
**"Framework?"** `$request->query()` vs `$request->input()` vs `$request->json()` make the source explicit.

#### Practice task
Query has `page=2`, body has `page=5`. What does a query-only endpoint use?

> [!check] Page 2.

### How does PHP-FPM work, and why can it be "full" with low CPU? {mid, hot, id=1koi9v}
**Short answer:** FPM has a fixed number of workers (`pm.max_children`). Each handles **one request at a time**, including while it **waits** for the DB or an API. Slow dependencies fill all workers while CPU stays idle.

> [!remember] A call centre with 20 phones. If every agent is **on hold with a supplier**, no new calls get answered, yet nobody is "working hard".

#### How it works
- Max throughput ≈ workers ÷ request time. 20 workers × 1 s = 20 req/s.
- OPcache removes compile time, not wait time.
- Check the FPM status page (`active processes`, `listen queue`), then trace slow dependencies.
- Sizing: `max_children ≈ available RAM ÷ average worker memory`.

> [!real] A slow shipping API (1 s) took down an entire storefront. Nginx returned 502/504 while CPU sat at 10%.

#### Senior follow-up
**"Fix?"** Add timeouts on external calls, cache the quote, move slow work to queues, then tune the worker count.

#### Practice task
20 workers each wait 1 s for a quote. What's the max rate?

> [!check] About 20 req/s. Adding workers costs RAM and pushes more load onto the provider.

### Are PHP objects passed by reference? {basic, id=1wgu57}
**Short answer:** Not exactly. The **object handle is copied**. Changing a property affects the original. **Reassigning** the parameter doesn't affect the caller (unless you use `&`).

> [!remember] You give someone a **copy of your house key**. They can rearrange your furniture (properties). Throwing away their key (reassigning) doesn't change your house.

#### How it works
```php
function ship(Order $o) { $o->status = 'shipped'; $o = new Order(); }
// caller's order: status 'shipped', same object
```
- Use `clone` when you need an independent copy. It's shallow, so implement `__clone` for nested objects.
- Arrays are copied (copy-on-write), unlike objects.

> [!real] A "preview total" helper mutated the real order and saved wrong totals. Value objects or `clone` fixed it.

#### Senior follow-up
**"How do you avoid this?"** Immutable value objects (`readonly` properties, `with...()` methods return new instances).

#### Practice task
Change the status, then assign a new object to the parameter. What does the caller see?

> [!check] The status change, and still its original object.

## OOP

### Interface vs abstract class? {mid, hot, id=shdtyu}
**Short answer:** **Interface** = a contract ("can quote shipping"), with no implementation. You can implement many. **Abstract class** = a partial implementation with shared code. You can extend only one. Prefer interfaces plus composition.

> [!remember] An interface is a **job description**. An abstract class is a **half-built house**: you must finish it, and you can only live in one.

#### How it works
```php
interface Carrier { public function quote(Parcel $p): Quote; }
final class DhlCarrier implements Carrier { /* OAuth */ }
final class FedexCarrier implements Carrier { /* API key */ }
```
- Checkout depends only on `Carrier`, so you can add carriers without touching checkout.

> [!real] Payment gateways, SMS providers and storage drivers: interface + one adapter each.

#### Senior follow-up
**"Traits?"** For reusing small helpers horizontally. Don't use them to share state or as a substitute for design.

#### Practice task
Describe a fake carrier usable in checkout tests.

> [!check] It implements `Carrier`, returns a fixed `Quote` or error, and needs no credentials.

### What is encapsulation? Give a real example. {basic, hot, id=19b15y}
**Short answer:** Keep data private and expose **only operations that keep the rules true**. Nobody can set `balance = -500`. They can only `applyCredit()`, which validates.

> [!remember] An **ATM**: you can't open the vault, only use the buttons. The buttons enforce the rules.

#### How it works
```php
final class Invoice {
    private int $balance;
    public function applyCredit(int $cents): void {
        if ($cents <= 0 || $cents > $this->balance) throw new DomainException();
        $this->balance -= $cents;
    }
}
```

> [!real] Support scripts writing directly to `invoices.balance` created negative balances. Domain methods stopped it.

#### Senior follow-up
**"Anemic model?"** Classes with only getters and setters, with the rules scattered in services. Encapsulation puts the rules next to the data.

#### Practice task
Balance 500. Apply credits of 200, then 400.

> [!check] The first succeeds (300 left). The second fails and the balance stays 300.

### Explain SOLID with one example. {mid, hot, id=wei1fc}
**Short answer:** Each letter keeps change local. Example: adding SMS receipts shouldn't touch the price calculator. **S**ingle responsibility (calculate ≠ deliver), **D**ependency inversion (depend on a `ReceiptSender` interface).

> [!remember] A **phone charger** with a standard plug: you don't rewire the wall (calculator) to charge a new phone (SMS). You use the **socket** (interface).

#### How it works
- **S**ingle responsibility: one reason to change.
- **O**pen/closed: add new classes, don't edit old ones.
- **L**iskov: subclasses must behave like the parent.
- **I**nterface segregation: small, focused interfaces.
- **D**ependency inversion: depend on abstractions.

> [!real] `EmailReceiptSender` and `SmsReceiptSender` implement `ReceiptSender`. Adding WhatsApp is one new class.

#### Senior follow-up
**"Over-engineering?"** Introduce an interface when a second implementation or a test fake actually needs it.

#### Practice task
Test tax rounding. What do you instantiate?

> [!check] Only the calculator and its inputs. No sender or fakes needed.

### `new static` vs `new self` (late static binding)? {mid, id=ktms9k}
**Short answer:** `new self` creates the class **where the code is written**. `new static` creates the class **that was called**. Use `static` in inherited factory methods.

> [!remember] `self` = "**my** name, as written on my birth certificate". `static` = "**whoever's asking**".

#### How it works
```php
class Shipment { public static function make(): static { return new static(); } }
class Express extends Shipment {}
Express::make(); // Express (with new self it would be Shipment)
```

> [!real] Eloquent uses late static binding: `User::query()` knows it's a User.

#### Senior follow-up
**"Risk?"** Subclasses must accept the same constructor arguments, or `new static` breaks.

#### Practice task
`Express::make()` with `new static` vs `new self`?

> [!check] `Express` vs `Shipment`.

### Magic methods: why can `__get` hide bugs? {mid, id=1o4fbp}
**Short answer:** A catch-all `__get` returns `null` for **any** name, including typos (`$order->totl`). Prefer declared or typed properties. If it must be dynamic, throw on unknown keys.

> [!remember] A receptionist who answers "not here" for **every** name, even names that never existed. Better to say "**no such person**".

#### How it works
- PHP 8.2 deprecates creating dynamic properties (unless the class uses `#[AllowDynamicProperties]`).
- Static analysis (PHPStan/Psalm) catches typos on declared properties.

> [!real] `$user->emial` returned null, so welcome emails silently went nowhere.

#### Senior follow-up
**"Other magic methods?"** `__call` (proxies), `__invoke` (callable objects), `__toString`, `__serialize`.

#### Practice task
Read a known nullable field and a misspelled one. How does a strict accessor differ?

> [!check] Known field → null is allowed. Unknown → an exception.

## Modern PHP (8.x)

### What are enums (PHP 8.1) and why use them for status? {mid, hot, id=1by19y}
**Short answer:** An enum is a **fixed set of allowed values**. Backed enums map to strings or ints. Convert at the boundary with `tryFrom()`, then the rest of the code can only see valid statuses.

> [!remember] A **drop-down menu** instead of a free text box. Nobody can type "paidd".

#### How it works
```php
enum Status: string { case Paid = 'paid'; case Refunded = 'refunded'; }
$s = Status::tryFrom($input) ?? throw new ValidationException('bad status');
```
- `from()` throws on unknown values. `tryFrom()` returns null.
- Enums can have methods: `$s->label()`, `$s->canRefund()`.

> [!real] Laravel casts columns to enums: `'status' => Status::class`.

#### Senior follow-up
**"Adding a new case?"** Update the `match` statements. Static analysis or a `default => throw` catches the ones you missed.

#### Practice task
Map "paid" and "paidd" with `tryFrom`.

> [!check] `Status::Paid` and `null`, which becomes a validation error.

### `match` vs `switch`? {basic, id=lk5dql}
**Short answer:** `match` uses **strict** (`===`) comparison, **returns a value**, has no fall-through, and **throws** `UnhandledMatchError` if nothing matches and there's no default.

> [!remember] `switch` is a **lazy sorter** with loose matching that can fall into the next bin. `match` is **exact and must find a bin**.

#### How it works
```php
$label = match ($code) { 1 => 'active', 2 => 'blocked', default => 'unknown' };
match ("1") { 1 => 'x' }; // UnhandledMatchError: "1" !== 1
```

> [!real] An integration sent `"1"` as a string. `match` exposed it instead of silently treating it as 1.

#### Senior follow-up
**"`match(true)`?"** A clean replacement for if/elseif chains on ranges.

#### Practice task
There's only an int arm for `1` plus a default, and you pass `"1"`.

> [!check] The default arm.

### What are generators, and does `yield` alone save memory? {mid, id=s3ablg}
**Short answer:** A generator yields **one item at a time** (lazy). It only saves memory if the **source** (DB cursor, file stream) and the **consumer** (writes and forgets) stream too.

> [!remember] A **conveyor belt**. Useless if someone first piles every box at the start (`fetchAll`), or stacks them all at the end.

#### How it works
```php
function rows(PDO $db): Generator {
    $stmt = $db->query('SELECT * FROM orders'); // unbuffered or paged
    while ($r = $stmt->fetch()) yield $r;
}
foreach (rows($db) as $r) fputcsv($out, $r);
```
- MySQL PDO buffers by default. Use `MYSQL_ATTR_USE_BUFFERED_QUERY=false` or page by ID.

> [!real] Laravel's `lazy()` / `cursor()` use generators for million-row exports.

#### Senior follow-up
**"Generator gotcha?"** It can only be iterated once.

#### Practice task
Pipeline: fetchAll → yield → write CSV. Which step is wrong?

> [!check] `fetchAll` loads everything. Replace it with paged queries or an unbuffered cursor.

### How should a queue worker handle a `TypeError`? {mid, id=l68alz}
**Short answer:** Catch `Throwable` at the worker boundary, log context, and release resources in `finally`. **Don't retry bugs forever**: send them to failed jobs or a dead-letter queue. Retry only transient errors (timeouts).

> [!remember] A sorting office: a parcel with a **wrong address format** (bug) goes to "returns" (dead letter). It doesn't loop on the belt forever.

#### How it works
- `Exception` and `Error` (TypeError) both implement `Throwable`.
- Ack only after the side effects are saved.
- Set max attempts + backoff.

> [!real] One malformed job retried every second for a day, filled the logs and blocked the queue.

#### Senior follow-up
**"Poison message?"** A message that fails on every attempt. Detect it by attempt count and park it with its payload for debugging.

#### Practice task
A job fails the same way 3 times. Where does it go, and with what?

> [!check] Failed jobs or DLQ, with the job ID, exception type and safe diagnostic context.

## Security

### How do prepared statements stop SQL injection, and what can't they protect? {basic, hot, id=e7yuqg}
**Short answer:** Placeholders send **data separately from SQL**, so input can't change the query. They **can't** bind column names or `ASC/DESC`. Whitelist those.

> [!remember] Placeholders are **sealed envelopes** of data. Column names are part of the **letter itself**, so you choose them from a fixed list.

#### How it works
```php
$sort = ['newest' => 'created_at DESC', 'total' => 'total DESC'][$_GET['sort']] ?? 'created_at DESC';
$stmt = $pdo->prepare("SELECT * FROM orders WHERE customer_id = ? ORDER BY $sort");
$stmt->execute([$customerId]);
```
- Set `PDO::ATTR_EMULATE_PREPARES => false` for real server-side prepares.

> [!real] `ORDER BY $_GET['sort']` is a common injection point even in code that binds everything else.

#### Senior follow-up
**"`LIKE` search?"** Bind `%term%` as a value, and escape `%` and `_` if users shouldn't use wildcards.

#### Practice task
Design the sort map. Unknown choice?

> [!check] Pre-written clauses for newest and total. Unknown → reject or use the default.

### XSS vs CSRF — what's the difference? {mid, hot, id=12p0g5}
**Short answer:** **XSS** = the attacker's script runs **in your page** (fix: escape output). **CSRF** = another site makes the user's browser **send a request** to you (fix: CSRF token / SameSite cookies).

> [!remember] XSS is **graffiti on your wall**: they write on your page. CSRF is **forging your signature**: they send letters in your name.

#### How it works
- Escape on output: `htmlspecialchars($bio, ENT_QUOTES, 'UTF-8')`.
- CSRF token in each form, checked on POST. `SameSite=Lax` cookies block most CSRF.

> [!real] A stored-XSS bio on a profile page stole session cookies of every viewer (Samy worm, MySpace 2005).

#### Senior follow-up
**"Escape on input or output?"** On output, for the context (HTML, attribute, JS, URL). Store the raw text.

#### Practice task
A bio POST with no CSRF token, then render a bio containing `<b>`.

> [!check] The POST is rejected. The bio renders literal `<b>` text.

### How do you store passwords, and upgrade hashing without resets? {basic, hot, id=1gtdo1}
**Short answer:** `password_hash()` (bcrypt/argon2id) + `password_verify()`. On successful login, if `password_needs_rehash()` returns true, re-hash the **plain password you just verified** and save it.

> [!remember] Changing the locks **as each tenant comes home with their key**. You can't re-key a door without the real key.

#### How it works
```php
if (password_verify($plain, $hash)) {
    if (password_needs_rehash($hash, PASSWORD_ARGON2ID)) {
        $user->update(['password' => password_hash($plain, PASSWORD_ARGON2ID)]);
    }
}
```
- Never use MD5/SHA1 or encryption for passwords. The salt is built in.

> [!real] Migrating from bcrypt cost 10 to 12 gradually as users log in.

#### Senior follow-up
**"Legacy MD5 users?"** Wrap them: `password_hash(md5_hash)`, then upgrade on next login.

#### Practice task
One successful login with an old hash, and one failed login. Which upgrades?

> [!check] Only the successful one.

### How do you handle file uploads safely? {mid, id=g14eg1}
**Short answer:** Treat the filename and MIME type as **claims**. Check size and real content (`finfo`), store under a **random key outside the web root** (or S3), and authorise every download.

> [!remember] A parcel labelled "books" might be anything. **X-ray it**, give it your own tracking number, and store it in the back, not the shop window.

#### How it works
- Random name (UUID). Keep the original name only for display.
- Never store in a folder where PHP can execute (`shell.php` disguised as `invoice.pdf`).
- Serve via signed URLs or a controller that checks ownership.

> [!real] Upload folders served by PHP have led to remote code execution on many CMS sites.

#### Senior follow-up
**"Images?"** Re-encode them (strips metadata and payloads). Scan with ClamAV if users share files.

#### Practice task
Two customers upload `invoice.pdf`. Storage keys and access?

> [!check] Different random keys. Each can only download their own.

## Composer & Standards

### `composer install` vs `composer update`? {basic, hot, id=1ovp1v}
**Short answer:** `install` uses **exact versions from `composer.lock`**. `update` resolves **new versions** and rewrites the lock. Commit the lock and use `install` in CI and production.

> [!remember] `composer.lock` is a **photo of the shopping cart**. `install` buys exactly that. `update` goes shopping again.

#### How it works
- Production: `composer install --no-dev --optimize-autoloader`.
- Version constraints: `^2.3` = >=2.3 <3.0. `~2.3` = >=2.3 <3.0 too. `~2.3.1` = >=2.3.1 <2.4.

> [!real] "Works on my machine": CI ran `update`, pulled a new minor version with a bug, and broke the build.

#### Senior follow-up
**"Security?"** `composer audit` in CI. Dependabot/Renovate for controlled updates.

#### Practice task
Two clean builds of the same commit. What pins the versions?

> [!check] The committed `composer.lock`.

### What are PSRs? How do two libraries share your logger? {mid, id=uv8aal}
**Short answer:** PSRs are shared PHP interfaces (PSR-3 logging, PSR-4 autoloading, PSR-7/15/18 HTTP). If both libraries accept a **PSR-3 `LoggerInterface`**, you inject your one logger (for example Monolog) into both.

> [!remember] PSRs are **standard plug sockets**. Any appliance (library) fits any wall (framework).

#### How it works
- `new VendorClient(logger: $logger)`, where `$logger` is a Monolog instance implementing PSR-3.
- Log structured context: `$logger->error('sync failed', ['order_id' => $id])`. Never secrets.

> [!real] Guzzle (PSR-18 client), Monolog (PSR-3) and Laravel's container (PSR-11) all plug together.

#### Senior follow-up
**"PSR-12?"** Coding style. Enforce it with PHP-CS-Fixer or Pint in CI.

#### Practice task
A test logger for a failed order sync. What do you assert?

> [!check] Error severity and an order or correlation ID in the context.
