---
id: php
title: PHP
short: PHP
color: #7b7fc4
blurb: Follow a request through PHP-FPM, compare tricky values and test the boundaries of a PHP service.
---

## Cheatsheet
- Identifiers with leading zeros should stay strings.
- A generator saves memory only when the reader and writer also stream.
- An occupied PHP-FPM worker can be waiting even when CPU usage is low.

## Core PHP

### An import uses "0012" and "12" as distinct product codes. How should PHP compare them? {basic, hot, id=11r9xy}
Compare validated strings with strict equality. Loose equality can compare numeric strings as numbers and erase meaningful leading zeros. Keep identifiers as strings from input through storage.

#### Practice task
Predict the loose and strict comparison results for those two codes.

> [!check] Loose equality is true. Strict equality is false because the strings differ.

### A missing PHP bootstrap file lets a job start half-configured. How should startup behave? {basic, id=1g3smi}
Required configuration should fail startup immediately. Use Composer autoloading for classes and `require_once` for a necessary bootstrap file that must execute once. Implement optional features explicitly.

#### Practice task
Remove the bootstrap from a test package. What should happen before the first job is claimed?

> [!check] Startup fails and reports the missing dependency before any work is consumed.

### A cart disappears whenever traffic moves to another PHP server. Where would you look? {basic, hot, id=1qusxv}
A session cookie usually holds an identifier while cart data lives on the server. If each server stores sessions on local disk, another server may see an empty session. Use shared session storage and consistent cookie settings.

#### Practice task
Send the same session cookie to replicas A and B after adding an item on A. What verifies the fix?

> [!check] Both requests retrieve the same cart, including after A is removed from service.

### A search works on GET but reads the wrong value on POST. Which PHP input should the handler use? {basic, id=1iyn1y}
Read from the source defined by the endpoint contract. Use `$_GET` for query parameters, `$_POST` for supported form fields, or decode a JSON request body. Validate type and shape before using the value.

#### Practice task
Put page 2 in the query and page 5 in a form body. What should a query-only pagination endpoint use?

> [!check] Page 2. A documented source prevents ambiguous precedence between inputs.

### CPU is quiet but Nginx waits for PHP-FPM. Why might OPcache tuning miss the bottleneck? {mid, hot, id=1koi9v}
FPM workers remain occupied while waiting on a database or external API. OPcache saves compilation time. Inspect worker occupancy, the listen queue and dependency spans before increasing worker count.

#### Practice task
All 20 workers wait one second for shipping quotes. Estimate their maximum steady completion rate for those requests.

> [!check] Around 20 requests per second before other costs. Additional workers also consume memory and provider capacity.

### A helper changes the original order even though its object parameter has no ampersand. Why? {basic, id=1wgu57}
PHP passes the object handle by value. Updating a property through that handle changes the shared object. Reassigning the local variable affects only the local binding unless passed by reference.

#### Practice task
Compare changing the order's status with assigning a new order to the parameter. Which change does the caller see?

> [!check] The caller sees the property update on the original object and keeps its original handle after local reassignment.

## OOP

### Two shipping carriers need the same quote API but different authentication. Which PHP abstraction fits? {mid, hot, id=shdtyu}
Define a carrier interface for the behavior checkout needs and implement a separate adapter per carrier. Share genuinely common code through composition. Add an abstract base class only when the shared workflow is stable.

#### Practice task
Specify a fake carrier that can be substituted for both real adapters in a checkout test.

> [!check] It accepts the same quote request and returns the same quote or error contract without using either carrier's credentials.

### A support script can set an invoice balance to a negative number. How would OOP help? {basic, hot, id=19b15y}
Keep balance private and expose operations such as applying a credit that validate amount and currency. Give callers an invoice abstraction whose public operations preserve the business rules.

#### Practice task
Start with 500 cents and attempt credits of 200 and 400 in sequence. Define the expected balance after each.

> [!check] The first succeeds with 300 remaining. Under a no-overcredit rule, the second fails and the balance stays 300.

### Adding SMS receipts forces changes to the invoice calculator. Which design dependency is wrong? {mid, hot, id=wei1fc}
Separate calculation from delivery. Let the order workflow depend on a receipt-sender interface. Email and SMS implement that narrow contract, so adding delivery channels leaves pricing rules independent.

#### Practice task
Sketch a test for rounding tax that needs no delivery fake. What does it instantiate?

> [!check] Only the calculator and its pricing inputs. A separate workflow test covers sending the calculated receipt.

### A named constructor in a PHP base class returns the base type when called on a subclass. What changes? {mid, id=ktms9k}
If subclass construction is part of the contract, `new static(...)` uses the class named by the caller. `new self(...)` constructs the defining class. Ensure subclasses support the factory's constructor arguments.

#### Practice task
Call an inherited factory on ExpressShipment and predict the class produced by each expression.

> [!check] Late static binding constructs ExpressShipment. The self expression constructs the class defining the factory.

### A misspelled property on a PHP model silently returns null. How would you expose the error earlier? {mid, id=1o4fbp}
A broad magic `__get` can hide spelling errors. Prefer declared properties or explicit accessors for fixed fields. When a dynamic field map is intentional, reject unknown keys and document the allowed names.

#### Practice task
Read a known nullable field and a misspelled one. How should a strict accessor distinguish them?

> [!check] The known field can return null. The unknown name produces a distinct error.

## Modern PHP (8.x)

### A PHP API accepts any string as an order status. Which language feature would tighten the contract? {mid, hot, id=1by19y}
Represent the finite statuses with a backed enum in PHP 8.1 or later. Convert untrusted strings at the boundary and handle unknown values explicitly. The rest of the application then receives a valid status.

#### Practice task
Map "paid" and "paidd" using a string-backed enum's `tryFrom`. What should the endpoint do?

> [!check] Accept the paid case. Handle the null result for the typo with a validation error.

### A status mapper treats integer 1 and string "1" as the same case. How can you make that explicit? {basic, id=lk5dql}
PHP `match` uses strict comparison and returns a value. Normalize or validate the external type first, then handle each permitted case. Decide how unknown values should fail.

#### Practice task
With only an integer arm for 1 and a default arm, predict the result for the string "1".

> [!check] It reaches the default arm. Matching can reveal that the integration supplied the wrong type.

### A PHP job exports a million rows. Does adding `yield` alone bound memory use? {mid, id=s3ablg}
A generator yields one item at a time, but its source and consumer must also stream. Reading all rows with fetchAll before yielding, or collecting every yielded row afterward, still holds the whole dataset.

#### Practice task
Mark the eager step in this pipeline: fetchAll, yield rows, write CSV lines. Replace it.

> [!check] Fetch bounded pages or use an appropriately configured unbuffered cursor, then write and release each row.

### A PHP worker claims a job and then a TypeError escapes. How should it finish? {mid, id=l68alz}
At the worker boundary, catch `Throwable` for failure reporting and release resources in `finally`. Classify deterministic code errors separately from transient failures. Acknowledge successful processing only after its durable effects succeed.

#### Practice task
A malformed job fails identically three times. Specify its next destination and what debugging context travels with it.

> [!check] Move it to failed-job handling with job identity, exception type and safe diagnostics. Endless immediate retries repeat the same fault.

## Security

### A report filters by customer and lets users choose a sort column. Which parts can be PDO parameters? {basic, hot, id=e7yuqg}
Bind data values such as customer ID. Choose column names and directions from a fixed map, since a value placeholder cannot represent SQL syntax. Keep account authorization in the query scope.

#### Practice task
Design the mapping for sort choices newest and total. What happens for an unknown choice?

> [!check] Map them to prewritten order clauses for date and total. Reject an unknown choice or use a documented default.

### A profile form both saves a biography and renders it later. Which two boundaries need protection? {mid, hot, id=12p0g5}
Verify CSRF protection on the cookie-authenticated write. Escape the stored biography for its output context when rendering it. Each check protects a different part of the request lifecycle.

#### Practice task
Submit a valid biography without a CSRF token, then render a previously stored biography containing angle brackets.

> [!check] The write is denied. The plain-text biography displays literal brackets when rendered in HTML.

### How do you change password hashing settings without resetting every user's password? {basic, hot, id=1gtdo1}
Verify the existing hash with `password_verify`. After successful login, use `password_needs_rehash` with the chosen policy, then hash the submitted password and replace the old hash.

#### Practice task
Trace one successful login with an older hash and one failed login. Which row can be upgraded?

> [!check] Only the successfully verified password can produce a trusted replacement hash.

### A customer uploads a file named invoice.pdf. What must the PHP service decide before sharing it? {mid, id=g14eg1}
Treat the name and browser MIME type as claims. Enforce size and allowed content checks, store under a server-generated key outside executable paths, and authorize downloads. Keep a display name separately.

#### Practice task
Two customers upload files with the same name. Define storage keys and access-test outcomes.

> [!check] The stored objects have different keys. Each customer can download only their authorized object.

## Composer & Standards

### A Composer build passes locally but CI installs different transitive versions. Which file matters? {basic, hot, id=1ovp1v}
Commit the application's `composer.lock` and deploy with `composer install`. Use `composer update` deliberately to resolve new versions and review the lockfile change with the test results.

#### Practice task
Build the same commit twice from empty vendor directories with compatible PHP platforms. Which dependency input fixes the versions?

> [!check] The committed lockfile selects the resolved package versions for both installs.

### A vendor library demands its own logger. How can two PHP packages share your application's logger? {mid, id=uv8aal}
Use the PSR-3 LoggerInterface at their boundary. Inject an adapter for the application's logging backend and pass structured context with the message. Keep credentials and customer secrets out of that context.

#### Practice task
Specify a test logger assertion for a failed order sync. What fields allow support to find the request?

> [!check] Assert the expected severity and an order or correlation ID alongside the message.
