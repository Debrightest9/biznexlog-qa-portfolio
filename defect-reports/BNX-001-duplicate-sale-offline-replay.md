# BNX-001: Dropped checkout response creates a duplicate sale through the offline queue

| Field | Value |
|---|---|
| **Type** | 🧱 Data integrity |
| **Severity** | Critical |
| **Likelihood** | High: happens on every dropped response, which is common on mobile networks |
| **Risk score** | **12** (release blocker) |
| **Platform** | Android app + API |
| **Status** | Fixed & verified (Sept 2026) |

## Summary
When a checkout request reached the server but the response was lost, the app treated the sale as failed and queued it for offline sync. When the network came back, the queue posted the sale **again**, so it was recorded twice: double revenue, and stock deducted twice.

## Preconditions
Android app, any active store, an item in stock, network that can be throttled or cut.

## Steps to reproduce
1. Add an item to the cart and choose a payment method.
2. Throttle the network heavily.
3. Tap **Pay**, then cut the connection after the request is sent but before the response arrives.
4. Restore the connection and let the offline queue sync.
5. Check Sales history and stock on the web dashboard.

## Expected result
One sale. Stock reduced by one.

## Actual result
Two identical sales. Stock reduced by two.

## Root cause
- The client couldn't tell "the server never got it" apart from "the server got it but I never heard back". Both were queued for replay.
- The server had no way to recognise a repeated sale.
- Separately, Pay was only disabled once the request was in flight. An awaited step ran before that, so a quick second tap could also send a second sale.

## Fix & verification
- Each checkout now carries a **client request ID**, created on the first attempt and kept with the cart until it's emptied. The server returns the original sale for an ID it has already seen, so a replay is harmless.
- Pay now refuses a second tap immediately, before anything is awaited.
- **Verified:** dropped-response, airplane-mode and five-taps-in-a-row scenarios each produce exactly one sale. Added as [POS-10, POS-11, POS-12](../test-cases/pos-checkout.md).
