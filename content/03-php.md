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
**Definitions**
- **`==` (loose equality):** compares values **after type juggling** (converting types). Numeric strings are compared as numbers.
- **`===` (strict equality):** returns true only if **type and value** are both identical. No conversion.
- **Key difference:** `"0012" == "12"` is `true` because both are numeric strings compared as 12. `"0012" === "12"` is `false` because the strings differ.

**Answer:** Identifiers with leading zeros must stay strings and be compared with `===`.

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
**Definitions**
- **`include`:** loads and runs a file. If the file is missing, PHP emits a **warning** and continues.
- **`require`:** same, but a missing file is a **fatal error** and execution stops.
- **`include_once` / `require_once`:** same as above, but skip the file if it was already loaded in this request.
- **Key difference:** `include` is for optional files, `require` for files the program cannot run without.

**Answer:** A required bootstrap or config file should use `require_once` so the process fails at startup instead of running half-configured.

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
**Key terms**
- **Session:** server-side storage of data for one user across requests.
- **Session ID:** a random identifier stored in a cookie that points to the server-side session data.
- **Session handler:** where session data is stored: files (default), Redis, database, Memcached.
- **Sticky sessions:** a load balancer always sending the same user to the same server.

**Answer:** The cookie holds only a **session ID**. The data lives on the server, by default in **local files**. Another server doesn't have that file, so the cart is empty. Store sessions in **Redis or the DB**.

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
**Key terms**
- **Query string:** parameters in the URL after `?`, available in `$_GET`.
- **Form body:** `application/x-www-form-urlencoded` or `multipart/form-data` fields, available in `$_POST`.
- **JSON body:** raw request body read from `php://input`. It's **not** put into `$_POST`.
- **`$_REQUEST`:** a merge of GET, POST and cookies, so the source is ambiguous.

**Answer:** Read from the **one source your API contract defines**. Query string → `$_GET`, form body → `$_POST`, JSON → `json_decode(file_get_contents('php://input'), true)`. Avoid `$_REQUEST`, because it mixes them.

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
**Key terms**
- **PHP-FPM (FastCGI Process Manager):** runs a pool of PHP worker processes that the web server (Nginx) forwards requests to. **Each worker handles one request at a time.**
- **`pm.max_children`:** the maximum number of worker processes.
- **OPcache:** caches compiled PHP bytecode in memory so scripts aren't recompiled on every request.

**Answer:** FPM has a fixed number of workers (`pm.max_children`). Each handles **one request at a time**, including while it **waits** for the DB or an API. Slow dependencies fill all workers while CPU stays idle.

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
**Key terms**
- **Pass by value:** the function receives a **copy** of the variable.
- **Pass by reference (`&$x`):** the function receives an alias to the caller's variable itself.
- **Object handle:** in PHP, an object variable holds a handle (identifier) to the object. Passing it copies the handle, not the object.

**Answer:** Not exactly. The **object handle is copied**. Changing a property affects the original. **Reassigning** the parameter doesn't affect the caller (unless you use `&`).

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
**Definitions**
- **Interface:** a contract that lists method signatures with **no implementation**. A class can implement **many** interfaces.
- **Abstract class:** a class that **cannot be instantiated**. It can contain both implemented methods and abstract (unimplemented) ones, plus properties. A class can extend **only one**.
- **Key difference:** an interface defines *what* a class can do. An abstract class shares *how* part of it is done.

**Answer:** Two carriers with the same quote API but different auth → one `Carrier` interface with a separate class per carrier.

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
**Definition:** **Encapsulation** is the OOP principle of keeping an object's internal data **private** and allowing changes only through **public methods that enforce its rules**. Outside code cannot put the object into an invalid state.

**Answer:** Make `$balance` private and expose `applyCredit(int $cents)`, which rejects negative or excessive amounts.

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
**Definition:** **SOLID** is five object-oriented design principles that keep code easy to change:
- **S – Single Responsibility:** a class should have one reason to change.
- **O – Open/Closed:** open for extension, closed for modification.
- **L – Liskov Substitution:** a subclass must be usable anywhere its parent is.
- **I – Interface Segregation:** prefer small, specific interfaces over one large one.
- **D – Dependency Inversion:** depend on abstractions (interfaces), not concrete classes.

**Answer:** If adding SMS receipts forces edits to the invoice calculator, S and D are broken. Split calculating from sending, and make the workflow depend on a `ReceiptSender` interface.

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
**Definitions**
- **`self`:** refers to the class **where the method is written**.
- **`static` (late static binding):** refers to the class **that was actually called** at runtime.
- **Key difference:** in an inherited factory, `new self()` always builds the parent class, while `new static()` builds the subclass you called it on.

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
**Key terms**
- **Magic methods:** special methods PHP calls automatically: `__get`/`__set` (inaccessible properties), `__call` (unknown methods), `__toString`, `__invoke`, `__construct`.
- **Dynamic properties:** properties created on an object without being declared. Deprecated in PHP 8.2.

**Answer:** A catch-all `__get` returns `null` for **any** name, including typos (`$order->totl`). Prefer declared or typed properties. If it must be dynamic, throw on unknown keys.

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
**Definition:** An **enum** (PHP 8.1+) is a type with a **fixed, named set of possible values**. A **backed enum** maps each case to a string or int (`case Paid = 'paid'`), so it can be stored in a DB and converted with `from()` / `tryFrom()`.

**Answer:** Represent order status as an enum. Convert the incoming string once at the boundary, and the rest of the code can only ever see valid statuses.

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
**Definitions**
- **`switch`:** a statement that compares with **loose** equality (`==`), falls through to the next case unless you `break`, and returns nothing.
- **`match`** (PHP 8): an **expression** that compares with **strict** equality (`===`), has no fall-through, **returns a value**, and throws `UnhandledMatchError` if no arm matches.
- **Key difference:** `match` is strict, shorter and safer. `switch("1")` matches `case 1`, but `match("1")` doesn't.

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
**Definition:** A **generator** is a function that uses `yield` to return values **one at a time, on demand**, instead of building the whole array first. It returns a `Generator` object you iterate with `foreach`. Execution pauses at each `yield` and resumes on the next iteration.

**Answer:** `yield` saves memory only if the data source also streams (an unbuffered cursor or paged queries) and the consumer doesn't collect everything again.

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
**Key terms**
- **`Throwable`:** the base interface for everything that can be thrown in PHP 7+. `Exception` (expected failures) and `Error` (engine errors such as `TypeError`) both implement it.
- **Dead-letter queue (DLQ) / failed jobs:** where messages go after failing too many times, kept for inspection.
- **Poison message:** a message that fails on every attempt.

**Answer:** Catch `Throwable` at the worker boundary, log context, and release resources in `finally`. **Don't retry bugs forever**: send them to failed jobs or a dead-letter queue. Retry only transient errors (timeouts).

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
**Key terms**
- **SQL injection:** user input being interpreted as part of an SQL statement, letting an attacker change the query.
- **Prepared statement:** a query sent with **placeholders** (`?`, `:id`), with values bound separately so they are always treated as data.
- **Allow-list:** accepting only known-good values (e.g. a fixed map of sortable columns).

**Answer:** Placeholders send **data separately from SQL**, so input can't change the query. They **can't** bind column names or `ASC/DESC`. Whitelist those.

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
**Definitions**
- **XSS (Cross-Site Scripting):** an attacker gets **their JavaScript to run inside your page**, usually by saving input that you later render without escaping. It can steal sessions or act as the user.
- **CSRF (Cross-Site Request Forgery):** a malicious site makes the victim's browser **send a request to your site**, and the browser automatically attaches the victim's cookies.
- **Key difference:** XSS abuses the site's trust in its own output (fix: **escape output**, CSP). CSRF abuses the site's trust in the browser's cookies (fix: **CSRF tokens**, `SameSite` cookies).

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
**Key terms**
- **Hashing:** a one-way function. You can verify a password against a hash but can't reverse it. Encryption, by contrast, is reversible.
- **Salt:** random data added to each password before hashing so identical passwords produce different hashes. `password_hash()` adds it automatically.
- **Cost / work factor:** how slow the hash is (bcrypt cost, Argon2 memory and time). Slower makes brute-forcing harder.

**Answer:** `password_hash()` (bcrypt/argon2id) + `password_verify()`. On successful login, if `password_needs_rehash()` returns true, re-hash the **plain password you just verified** and save it.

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
**Key terms**
- **MIME type:** the declared content type (e.g. `application/pdf`). The browser's value is supplied by the client and can be faked.
- **Content sniffing (`finfo`):** detecting the real file type from its bytes.
- **Web root:** the directory the web server serves publicly. Files inside it may be directly accessible, or even executable.

**Answer:** Treat the filename and MIME type as **claims**. Check size and real content (`finfo`), store under a **random key outside the web root** (or S3), and authorise every download.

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
**Definitions**
- **`composer.json`:** the version **ranges** you allow (e.g. `^2.3`).
- **`composer.lock`:** the **exact versions** that were resolved and installed.
- **`composer install`:** installs exactly what the lock file says.
- **`composer update`:** re-resolves versions within the ranges, installs them, and **rewrites the lock file**.
- **Key difference:** `install` reproduces a known state, `update` changes it. Commit the lock file and use `install` in CI and production.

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
**Definition:** **PSRs (PHP Standards Recommendations)** are shared interfaces and conventions published by PHP-FIG so libraries can work together. Common ones: PSR-3 (logger interface), PSR-4 (autoloading), PSR-7 (HTTP messages), PSR-11 (container), PSR-12 (coding style), PSR-18 (HTTP client).

**Answer:** If both libraries accept a PSR-3 `LoggerInterface`, inject your application's single logger (e.g. Monolog) into both.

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
