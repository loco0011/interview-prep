---
id: payments
title: Payment Gateway
short: Payments
color: #8b5cf6
blurb: Checkout flow, webhooks, idempotency, money storage, refunds and reconciliation — how real payment teams think.
---

## Cheatsheet
- **The browser is a messenger, not a witness.** Trust only server-verified gateway state.
- **Authorize = reserve the money (a hotel hold). Capture = take it.**
- **Timeout = "unknown", not "failed".** Look it up before retrying.
- **Idempotency key = the same request twice → the same result once.**
- **Money = integer minor units + currency.** Never floats.
- **Webhooks: verify → store → 200 → process later.** Expect duplicates and out-of-order delivery.
- **Pending refunds already "use up" refundable money.**

## Integration Flow

### Walk through a payment flow end to end. What if the buyer closes the tab after paying? {mid, hot, id=13hks2}
**Short answer:** Server creates the order + gateway order/intent (amount from **server-side cart**) → client pays on the gateway UI → the gateway sends a **webhook** → server verifies and marks paid → queues fulfillment. The redirect is a nice-to-have. The **webhook completes the order**.

> [!remember] Paying at a restaurant by card: the **bank's confirmation to the restaurant** matters, not you **telling the waiter "I paid"** as you leave.

#### How it works
1. `POST /checkout` → order `pending` + gateway order ID saved.
2. Buyer pays in Stripe Elements / Razorpay Checkout.
3. Webhook `payment.captured` → verify signature + amount + currency → order `paid`.
4. Outbox → fulfillment job (unique per order).

> [!real] Mobile users often kill the app right after paying. Without webhooks those orders stay "pending" forever.

#### Senior follow-up
**"Webhook never arrives?"** A reconciliation job polls the gateway for pending orders older than N minutes.

#### Practice task
Pending → shipped with no browser callback. Which two records authorize shipping?

> [!check] A confirmed matching payment plus a unique fulfillment record for the order.

### How do you verify a Razorpay payment signature correctly? {mid, hot, id=1bvk65}
**Short answer:** Compute HMAC-SHA256 of **`your_saved_order_id + "|" + razorpay_payment_id`** with your key secret and compare it to the returned signature. Use **the order ID from your DB**, not from the browser. Then check the amount, currency and **captured** status. [Razorpay docs](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps/)

> [!remember] A **wax seal** on a letter. Check it with **your own seal stamp** (secret) against **your own copy of the order number**, not the one the messenger hands you.

#### How it works
- Constant-time comparison (`hash_equals`, `crypto.timingSafeEqual`).
- A valid signature means "this payment belongs to this order". It does **not** mean "captured". Check the status.

> [!real] Using the order ID from the client let attackers replay a cheap order's valid signature for an expensive one.

#### Senior follow-up
**"Auto-capture?"** Razorpay payments can be "authorized" until captured (auto or manual). Ship only after capture.

#### Practice task
The signature is valid, but the status is "authorized". What do you do?

> [!check] Record it and wait for capture. Fulfillment stays pending.

### Why must the server, not the client, decide the amount? {basic, hot, id=358nir}
**Short answer:** Anything from the browser can be edited. The server computes the total, **locks a quote** (amount + currency + expiry) and creates the payment for that quote. On payment, **compare the captured amount with the quote**.

> [!remember] The **customer doesn't write the price on the receipt**. The till does.

#### How it works
- Price changed or the quote expired → show the new total and get confirmation → new payment attempt.
- Mismatch (paid 1,000, quoted 1,200) → hold fulfillment and flag it.

> [!real] Hidden form fields like `<input name="amount">` let people buy laptops for ₹1. A classic bug-bounty find.

#### Senior follow-up
**"Coupons and tax?"** Compute them all server-side inside the quote. Store the breakdown for invoices and refunds.

#### Practice task
Approved 1,200, captured 1,000. Fulfillment state?

> [!check] Hold it and record the discrepancy for review.

### What is 3-D Secure / SCA, and how do you handle "requires_action"? {mid, id=1r39ka}
**Short answer:** The bank asks the customer to **authenticate** (OTP, app approval). In Stripe, the PaymentIntent goes to `requires_action`. **Reuse the same intent** and let Stripe.js handle the challenge, then confirm the final status on the server.

> [!remember] The bouncer asks for **ID**. You show ID and **stay in the same queue**. You don't join a new queue (create a new intent).

#### How it works
- One PaymentIntent per checkout, ID saved against the order.
- On refresh: load the order → retrieve the intent → resume, show pending, or show paid.
- Required in the EU (PSD2 SCA). In India, RBI mandates an additional factor (OTP) for card payments.

> [!real] Creating new intents on each retry left customers with multiple pending authorizations on their card.

#### Senior follow-up
**"Off-session payments?"** Save the card with `setup_future_usage` for subscriptions. Exemptions reduce challenges.

#### Practice task
The buyer refreshes during 3DS. What does the server recover?

> [!check] The order and its PaymentIntent status.

### Authorize vs capture — and what can expire? {mid, id=fi3l5k}
**Short answer:** **Authorize** = hold the funds. **Capture** = actually collect. Authorizations **expire** (often ~7 days for cards online, depending on the network and gateway). After that you can't capture the old hold.

> [!remember] A **hotel deposit hold** on your card. They can take the money at checkout, but only if the hold hasn't **expired** yet.

#### How it works
- Capture ≤ the authorized amount (some gateways allow partial or over-capture in specific industries).
- Release unused holds (void) so customers aren't annoyed.
- Use cases: hotels, car rental, marketplaces (capture on shipping).

> [!real] Pre-orders shipping after 10 days failed to capture because the authorization had expired.

#### Senior follow-up
**"Long stays?"** Re-authorize, extend (where supported), or charge a saved payment method.

#### Practice task
Checkout happens after the authorization deadline. What must you not assume?

> [!check] That the old hold can still be captured. Check, then create a new payment.

## Webhooks

### How do you process webhooks reliably? {senior, hot, id=1x4j60}
**Short answer:** **Verify the signature on the raw body → store the event (unique by event ID) → return 200 quickly → process async.** Processing must be **idempotent**, because gateways retry and can send duplicates. [Stripe docs](https://docs.stripe.com/webhooks)

> [!remember] A **courier delivering a registered letter**: sign for it, **put it in the safe**, then read it later. If you sign and drop it in the bin, it's gone.

#### How it works
```text
POST /webhooks → verify signature → INSERT webhook_events (event_id UNIQUE) → 200
worker → process → mark processed
```
- Slow processing inside the request → timeouts → retries → duplicates.
- Events can arrive **out of order**. Use state-machine rules (never go from paid back to pending).

> [!real] A handler shipped orders twice because it processed inline, timed out, and Stripe retried.

#### Senior follow-up
**"Replay attacks?"** Check the signed timestamp (tolerance ~5 min) and dedupe by event ID.

#### Practice task
A worker commits "paid" and crashes before acking. Redelivery?

> [!check] It sees "already paid". The unique fulfillment record prevents a second shipment.

### The redirect says success but the webhook hasn't arrived. What does the user see? {mid, hot, id=1a3n9i}
**Short answer:** Show **"Payment processing"** from the **server's order state**, not the redirect's query string. Poll the server, or the server looks up the gateway.

> [!remember] The shop says "**we're confirming with your bank**". It doesn't say "paid!" just because you said so.

#### How it works
- Success page → `GET /orders/123` → `pending | paid | failed`.
- Server can call `GET payment` on the gateway to speed things up.
- Keep the order reference visible so support can help.

> [!real] UPI and net-banking redirects often arrive before the webhook. The "processing" state prevents duplicate payments.

#### Senior follow-up
**"Real-time update?"** SSE or a WebSocket push when the webhook lands. Polling with backoff is fine too.

#### Practice task
Pay, close the browser, reopen in another tab. Where do both pages read the state?

> [!check] The same server-side order.

## Reliability & Money

### What is an idempotency key, and how do you retry a timed-out capture? {senior, hot, id=mmelpe}
**Short answer:** A unique key per **logical operation**, saved **before** calling the gateway. Retry with the **same key + same params**, and the gateway returns the **original result** instead of charging again. A timeout = **unknown**: look it up first.

> [!remember] A **lift button**: pressing it 5 times still calls **one lift**.

#### How it works
```http
POST /v1/payment_intents
Idempotency-Key: order_123_attempt_1
```
- Stripe keeps keys for at least 24 h. Different params with the same key cause an error.
- Your own API should accept idempotency keys too (for mobile retries).

> [!real] Network blips during capture caused double charges until keys were added.

#### Senior follow-up
**"Server side?"** Store `(key, request_hash, response)` and return the saved response on replay. Lock while in progress.

#### Practice task
Captured, but the response was lost. Same key vs new attempt?

> [!check] Same key → original result. New attempt → possible double charge.

### How do you store money? Why not floats? {basic, hot, id=tpkf52}
**Short answer:** **Integer minor units + currency code.** `0.1 + 0.2 = 0.30000000000000004` in floats. Not every currency has 2 decimals: JPY has 0, KWD has 3.

> [!remember] Count money like **coins in a jar** (whole numbers of paise or cents), never like **pouring water** (floats).

#### How it works
- USD 125.00 → `12500`. JPY 125 → `125`. KWD 1.250 → `1250`.
- DB: `BIGINT amount` + `CHAR(3) currency` (or `DECIMAL(19,4)` for accounting).
- Splits: allocate the remainder (100 ÷ 3 = 34, 33, 33).

> [!real] Stripe and Razorpay APIs both take amounts in the smallest unit (`amount: 50000` = ₹500).

#### Senior follow-up
**"Rounding?"** Define the rule (banker's rounding, half-up) per tax jurisdiction and apply it once per line or per invoice, consistently.

#### Practice task
Encode USD 125 and JPY 125, then split 100 cents by 3.

> [!check] 12500 and 125. Split = 34, 33, 33.

### How would you model orders, payments and refunds in the DB? {senior, id=63v8xq}
**Short answer:** **Separate tables**: `orders` → many `payment_attempts` → many `refunds` (each linked to a capture). Store gateway IDs, amounts and statuses, and make external keys **unique**. Never overwrite history.

> [!remember] A **bank statement**: every transaction is a **new line**. You don't erase old lines, and the balance is computed from them.

#### How it works
- `payment_attempts(id, order_id, gateway_id UNIQUE, amount, status)`
- `refunds(id, attempt_id, gateway_refund_id UNIQUE, amount, status)`
- Refundable = captured − (completed + pending refunds).
- Optional: double-entry ledger tables for accounting.

> [!real] One order: failed attempt → successful capture → 2 partial refunds. All 4 rows are kept for audit.

#### Senior follow-up
**"Ledger?"** Double-entry (debit and credit must balance) makes reconciliation and audits much easier.

#### Practice task
1,000 captured, refunds of 200 and 300. Records?

> [!check] 1 failed + 1 captured attempt, 2 refunds, 500 still refundable.

### Two agents refund 700 each on a 1,000 capture. How do you stop over-refunding? {mid, id=1t3akz}
**Short answer:** **Atomically reserve** the refund amount **before** calling the gateway: `UPDATE ... SET refunded_pending = refunded_pending + 700 WHERE captured - refunded - refunded_pending >= 700`. Pending refunds count.

> [!remember] **Booking seats on a plane**: once a seat is *reserved*, it's gone for others, even before the ticket is printed.

#### How it works
- Row lock or a conditional update, then call the gateway with an idempotency key.
- Failure confirmed → release the reservation. Timeout → keep it reserved until reconciled.

> [!real] Support tools let two agents refund the same order, a real money loss.

#### Senior follow-up
**"Gateway also checks?"** Yes, but don't rely on it. Your ledger must stay correct.

#### Practice task
The first 700 is pending when the second arrives. Max allowed?

> [!check] 300.

### How does settlement reconciliation work? {senior, hot, id=fw3xfp}
**Short answer:** Match the gateway's **settlement report** line by line (transaction IDs) with your records. Deposit = captures − **fees** − **refunds** − **chargebacks** ± adjustments, often **T+2** or later.

> [!remember] Checking your **salary slip**: gross minus tax minus deductions. If the net doesn't match, **find the line** that differs.

#### How it works
- Daily job: download the settlement → match by gateway ID → flag unmatched or mismatched rows.
- Store unexplained differences for finance.

> [!real] Razorpay/Stripe deposits differ from "sales today" because of timing, fees, GST on fees, refunds and disputes.

#### Senior follow-up
**"Chargebacks?"** A dispute event → hold the funds → submit evidence → won or lost. Track it as a separate ledger entry.

#### Practice task
10,000 captured, 300 fees, 1,000 refund. Deposit?

> [!check] 8,700.

## Scenarios

### The bank debited the customer, but your order says failed. What do you do? {senior, hot, id=v6h1zy}
**Short answer:** **Don't ask them to pay again yet.** Look up the gateway attempt. It may be an **authorization hold** (auto-releases) or a **late capture** after your timeout. Fix the local state from the gateway's truth, then fulfil or refund.

> [!remember] Before saying "you didn't pay", **check the bank's records**, not your own notebook.

#### How it works
- Find the attempt ID → `GET payment` → captured? Mark paid (idempotently). Authorized only? Explain the hold release time.
- State machine: never move from `captured` back to `failed` because of a late event.

> [!real] "Money debited but order failed" is the #1 payment support ticket in India (UPI, net banking).

#### Senior follow-up
**"Prevent it?"** Reconciliation for "failed/pending" orders over the last N hours, plus auto-refund if fulfillment isn't possible.

#### Practice task
An old "failed" event arrives after a verified capture. What does the state machine do?

> [!check] Stays captured and logs the conflicting event.

### A subscription renewal webhook arrives twice. How do you avoid granting 2 months? {senior, id=yhb1cm}
**Short answer:** Tie access to the **invoice and its billing period**, not "add 30 days per event". Set `access_until = period_end`. A repeat gives the **same** result.

> [!remember] "Valid **until 30 June**" (idempotent) vs "**add a month**" (adds up on every duplicate).

#### How it works
- Store `invoice_id UNIQUE`. Set, don't increment.
- Handle grace periods and dunning (retrying failed renewals).

> [!real] SaaS apps gave free months because `access_until += 30 days` ran on every retried webhook.

#### Senior follow-up
**"Plan change mid-cycle?"** Proration invoices, still keyed by invoice and period.

#### Practice task
The same June invoice arrives on June 1 and June 3.

> [!check] Both give the same June period end.

### Gateway A timed out. When can you switch to gateway B? {senior, id=yeza12}
**Short answer:** Only once A is **definitely** failed or cancelled. A timeout is **unknown**, and A may still capture. Re-check the order state right before creating B's payment.

> [!remember] Don't order a second taxi just because the first **didn't answer the phone**. It might be **outside already**.

#### How it works
- Query A's status (or wait for its webhook) before failing over.
- If both capture, auto-refund one, but prevention is better.

> [!real] Multi-gateway setups (Razorpay + Cashfree / Stripe + Adyen) double-charged customers on timeouts.

#### Senior follow-up
**"Circuit breaker?"** Route **new** checkouts to B when A is unhealthy. Don't re-route in-flight ones.

#### Practice task
A webhook confirms capture on A while the B screen is open. What should B check?

> [!check] Re-read the order. It's paid, so no new payment.

### What can you log about payments (PCI DSS)? {mid, id=1xqtoa}
**Short answer:** **Never** log card numbers, CVV or full payloads. Use hosted fields or tokens, and log only **IDs and outcomes**: order ID, attempt ID, gateway reference, decline code, timestamps.

> [!remember] Log the **receipt number**, never the **card itself**.

#### How it works
- Hosted checkout (Stripe Elements, Razorpay Checkout) keeps you in the smallest PCI scope (SAQ A).
- Allowlist log fields. Don't try to blocklist.
- Mask: last 4 digits only, if needed.

> [!real] Debug logs capturing raw request bodies leaked card data and triggered PCI audits.

#### Senior follow-up
**"Who decides scope?"** Your compliance or security team plus a QSA. Engineers should minimise data, not self-certify.

#### Practice task
Log fields for a declined test payment?

> [!check] Attempt ID, gateway reference, timestamp, sanitized decline reason.

### What payment failure scenarios must you test before launch? {mid, id=1irkvx}
**Short answer:** Not just the happy path: **lost response after capture**, **duplicate webhooks**, **out-of-order events**, declines, 3DS abandonment, refund failures and partial refunds.

> [!remember] A fire drill **with the lifts broken and one exit blocked**, not just a stroll out of the front door.

#### How it works
- Gateways provide test cards for declines and 3DS (Stripe `4000 0000 0000 3220`).
- Replay webhooks (Stripe CLI `stripe trigger`, `stripe events resend`).
- Assert **business effects**: exactly one fulfillment, exactly one email.

> [!real] Most payment incidents come from retries and duplicates, not from the happy path.

#### Senior follow-up
**"Chaos in staging?"** Inject delays and timeouts between the app and the gateway (toxiproxy).

#### Practice task
pending → capture → capture again → late pending. Final counts?

> [!check] 1 captured payment, 1 fulfillment. The late pending event is ignored.
