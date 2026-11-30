# Test Suite: POS Checkout

**Feature:** Point-of-sale cart → customer → payment → sale recorded → receipt.
**Payment methods:** Cash, Card, Transfer, Split, Credit, Crypto. **VAT:** 7.5%, toggled per sale.
**Key risk:** one checkout must create **exactly one sale**, even on a bad network.

## Happy path & calculations

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| POS-01 | Single item, cash, VAT off | Add 1 item (₦250,000) → Cash → Pay | One sale of ₦250,000; stock −1; receipt shows store footer | P1 |
| POS-02 | VAT on | Same as POS-01 with VAT toggled on | Tax ₦18,750; total ₦268,750; `taxAmount` sent matches what's shown on screen | P1 |
| POS-03 | Line discount | Item ₦250,000, discount ₦10,000 | Total ₦240,000; profit figure reflects the discount | P1 |
| POS-04 | Split payment | ₦300,000 as ₦100,000 Cash + ₦200,000 Transfer | Sale completes; both payment lines are recorded; they add up to the total | P1 |
| POS-05 | Split doesn't add up | Split payments total less than the sale total | Checkout is blocked with a clear message | P1 |
| POS-06 | Credit sale | Customer selected → Credit | Sale completes; customer appears on Debtors with the correct balance | P1 |
| POS-07 | Quantity box | Clear the quantity field and type `3` | Field accepts typing over; line total = 3 × unit price | P2 |

## Customers

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| POS-08 | Existing phone, same name | Enter the phone number + name of an existing customer | Matches silently; sale is recorded against them | P2 |
| POS-09 | Existing phone, **different name** | Type a new name against an existing customer's phone number | App **asks for confirmation**, naming who the sale will be recorded against and where the receipt will go. Continue is hidden until answered. See [BNX-003](../defect-reports/BNX-003-phone-match-wrong-customer.md) | P1 |

## Network faults & duplicates

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| POS-10 | Double tap on Pay | Tap Pay twice quickly (or tap 5× on a throttled network) | Exactly **one** request leaves the device; one sale | P1 |
| POS-11 | Response lost | Throttle the network → tap Pay → cut the connection after the request is sent, before the response arrives | Sale is queued for sync. After reconnecting, still **one** sale (the server recognises the retry). See [BNX-001](../defect-reports/BNX-001-duplicate-sale-offline-replay.md) | P1 |
| POS-12 | Fully offline sale | Airplane mode → complete sale → reconnect | Pending badge shows 1 → sync → badge clears; one sale on the server; stock deducted once | P1 |
| POS-13 | Sync failure | Offline sale for an item that sold out on another device meanwhile → reconnect | Action marked **failed** with a readable error; retry count increments; not silently dropped | P1 |

## Access

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| POS-14 | Read-only store | Log in to an expired-trial store → open POS → build cart → Pay | Pay is dimmed but tappable; the tap explains *why* and offers Subscribe; API returns 403 if called directly | P1 |
