---
id: payments
title: Payment Gateway
short: Payments
color: #8b5cf6
blurb: Trace a payment through timeouts, duplicate webhooks, partial refunds and settlement.
---

## Cheatsheet
- A timeout leaves the payment outcome unknown. Look up the original attempt.
- Acknowledge a webhook after its contents are durably recorded.
- A pending refund already consumes part of the refundable balance.

## Integration Flow

### A buyer pays, closes checkout and never sees your confirmation page. How does the order finish? {mid, hot, id=13hks2}
Price the cart on the server and associate a gateway attempt with the local order. A verified gateway event or server-side lookup confirms amount, currency and capture status. Record payment and enqueue fulfillment durably so the browser can disappear.

#### Practice task
Trace an order from pending to shipped with no browser callback. Which two durable records authorize shipment?

> [!check] A confirmed matching payment and a fulfillment operation tied uniquely to the order let a worker ship once.

### Razorpay Checkout returns a payment ID and signature. Which order ID belongs in verification? {mid, hot, id=1bvk65}
Load the gateway order ID saved by your server. Use the SDK to verify the checkout signature over that order ID and the returned payment ID with the API secret. Check ownership, amount, currency and capture status before fulfillment. [Razorpay checkout verification](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps/)

#### Practice task
The signature validates, but the payment is only authorized. What should happen to the order?

> [!check] Record the authorization and wait for confirmed capture under the order's capture policy. Keep fulfillment pending.

### The cart total changes while checkout is open. Which price should the server charge? {basic, hot, id=358nir}
Establish a server-side quote with currency, amount and an expiry policy. Create the payment attempt for that quote. If it expires or must change, show the new total and obtain confirmation before opening a new attempt.

#### Practice task
A customer approves 1,200 cents and a callback identifies a capture of 1,000. Decide the fulfillment state.

> [!check] Record the discrepancy and hold fulfillment for resolution. A successful capture alone does not satisfy the quoted order.

### A Stripe PaymentIntent requires customer action. Should a retry create another intent? {mid, id=1r39ka}
Save the intent ID against the checkout and continue the same eligible attempt through authentication. Let the client handle the required action. Confirm the authoritative outcome on the server before delivering the purchase.

#### Practice task
The buyer refreshes during authentication. What two things should your server recover before showing the next step?

> [!check] The original order and its PaymentIntent status. Resume, show pending or show paid according to that status.

### A hotel wants to reserve funds at check-in and bill the final stay later. What can expire? {mid, id=fi3l5k}
Authorization reserves available funds for a limited period. Capture collects against a valid authorization. Check the provider's actual capture deadline and permitted amount, and release unused holds according to the payment flow.

#### Practice task
The guest checks out after the authorization deadline. Which assumption must your billing workflow avoid?

> [!check] It cannot assume the old hold can still be captured. Confirm status and arrange a new authorized payment when required.

## Webhooks

### A webhook worker crashes after acknowledging a delivery. How do you avoid losing the payment update? {senior, hot, id=1x4j60}
Verify the signature against the raw request body, then durably store the event or queue it before returning success. A worker can retry from that record. Give each shipment a unique order reference so processing the event twice still ships one parcel. [Stripe webhook delivery](https://docs.stripe.com/webhooks)

#### Practice task
A worker commits a paid transition and crashes before acknowledging its queue job. Predict the result on redelivery.

> [!check] The job finds the committed transition. A unique fulfillment operation prevents a second shipment.

### The browser redirect says success while the webhook is delayed. What should the customer see? {mid, hot, id=1a3n9i}
Show the order's server-recorded status. If confirmation is missing, display processing and retrieve the payment status server-side or await the verified event. Keep the same order reference visible.

#### Practice task
Close the browser after payment and reopen the order in another tab. Where should both pages read the state?

> [!check] Both read the same server-side order, which converges after verified confirmation even if no browser returns.

## Reliability & Money

### A capture request times out. How do you retry without charging twice? {senior, hot, id=mmelpe}
Persist a key for the logical attempt before calling the provider. Retry the same operation with the same key and parameters within the provider's supported window. For an unknown outcome, retrieve or reconcile the original attempt before starting another.

#### Practice task
The provider captured, but your response was lost. Compare using the saved key with issuing a fresh attempt.

> [!check] A supported replay with the saved key recovers the prior result. A new attempt can charge again.

### Your checkout supports yen and dollars. How do you represent 125 of each? {basic, hot, id=tpkf52}
Store the currency alongside an integer amount in its supported minor unit. Use currency-specific precision for conversion and explicit rounding for splits or tax. Never assume every amount uses two decimal places.

#### Practice task
Encode USD 125 and JPY 125, then split 100 cents equally among three recipients without losing money.

> [!check] Store 12500 USD minor units and 125 JPY minor units. A documented remainder rule can allocate 34, 33 and 33 cents.

### One order has a failed attempt, a successful capture and two partial refunds. How would you store that history? {senior, id=63v8xq}
Separate orders, payment attempts and refunds. Link each refund to its capture, preserve independent provider IDs and amounts, and enforce unique external operation keys. Derive the remaining refundable amount from confirmed and reserved refund activity.

#### Practice task
Draw the records for a 1,000-cent capture and completed refunds of 200 and 300.

> [!check] One captured attempt links to two refund rows. The failed attempt remains in history and 500 cents remain refundable.

### Two agents each request a 700-cent refund on a 1,000-cent capture. Where do you stop the second one? {mid, id=1t3akz}
Atomically reserve refundable balance before contacting the gateway. Track pending refunds as well as completed ones. Use a stable provider key per refund and release a reservation only after a confirmed failure.

#### Practice task
The first refund is pending when the second arrives. Compute what the second agent can still request.

> [!check] At most 300 cents. A timeout on the first request keeps its 700 reserved until reconciliation.

### A settlement deposit is smaller than yesterday's captured sales. How do you reconcile it? {senior, hot, id=fw3xfp}
Match provider transaction references, currencies and settlement batches. Account for fees, refunds, disputes and timing before treating the difference as lost revenue. Persist unexplained differences for investigation.

#### Practice task
A batch has 10,000 cents captured, 300 in fees and a 1,000-cent refund, all settled together. What deposit balances it?

> [!check] 8,700 cents, assuming no other adjustments. A different total needs a reference-level explanation.

## Scenarios

### Support sees a bank debit, but the order says failed. What do you do before asking the buyer to pay again? {senior, hot, id=v6h1zy}
Recover the gateway attempt ID and verify the authoritative state. A bank entry may be a hold, or capture may have succeeded after a local timeout. Correct the local state idempotently and make fulfillment or refund follow the confirmed outcome.

#### Practice task
An old failure event arrives after a verified capture for the same attempt. What should your state machine do?

> [!check] Preserve the captured state, record the conflicting event and verify provider history if needed. Avoid recharging.

### A renewal event is delivered twice. How do you avoid granting two extra months? {senior, id=yhb1cm}
Tie entitlement to the invoice and its covered billing period. Record a verified paid invoice once and set access through that period's end. Define how failed renewal, grace and cancellation affect access.

#### Practice task
The same paid invoice for June arrives on June 1 and June 3. Predict the entitlement end after each delivery.

> [!check] Both deliveries produce the same end of the June billing period.

### Gateway A times out during payment. When is it safe to send the buyer to gateway B? {senior, id=yeza12}
A timeout leaves A's result unknown. Keep the original attempt under reconciliation. Switch only after a definitive failure or cancellation that rules out a later capture, with a clearly authorized new attempt.

#### Practice task
A later webhook confirms capture at A while the fallback screen is open. What must B's checkout creation check?

> [!check] Re-read authoritative local order and attempt state before starting a new payment. A captured order no longer needs fallback.

### A support engineer wants full payment payloads in logs. What should you retain for troubleshooting? {mid, id=1xqtoa}
Use hosted card collection or tokenization and keep only the permitted references needed to trace the payment. Allowlist log fields such as order ID, provider request ID and outcome. Confirm the integration's PCI scope with the responsible compliance team.

#### Practice task
Build a support log for a declined test payment. Which fields let someone find it without recording card details?

> [!check] The local attempt ID, provider reference, timestamp and sanitized decline category are sufficient for correlation.

### The happy-path sandbox test passes. Which payment failure would you test before release? {mid, id=1irkvx}
Test a lost response after a successful capture, duplicate delivery and events arriving out of order. Assert the durable order state and count real business effects such as fulfillment records.

#### Practice task
Deliver a pending event, a capture, the same capture again and a late pending event. Write the expected final counts.

> [!check] One captured payment and one fulfillment operation. The late pending event cannot move the payment backward.
