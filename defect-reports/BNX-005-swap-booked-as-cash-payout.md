# BNX-005: Mobile swap trade-in booked as a cash payout

| Field | Value |
|---|---|
| **Type** | 💰 Money & reporting accuracy |
| **Severity** | High: operating profit drops by the full valuation for every swap |
| **Likelihood** | Medium: every swap taken on mobile would hit it. Caught before any occurred in production |
| **Risk score** | **6** |
| **Platform** | Android app + API |
| **Status** | Fixed & verified (Oct 2026) |

## Summary
A trade-in is either **Outright** (the shop pays cash for the device) or a **Swap** (the shop hands over another phone). The mobile app describes the outgoing phone as free text rather than picking it from stock, so its swaps reached the server with no outgoing device. The server then treated them as outright purchases and posted the **whole valuation as a cash expense**, money that never left the till.

## Steps to reproduce
1. On mobile, create a Swap trade-in: customer brings a phone valued at ₦400,000 and takes another phone.
2. Complete it.
3. Check Expenses and Operating Profit on the web dashboard.

## Expected result
No cash expense. The device taken in goes into stock, and the device going out is recorded against the swap.

## Actual result
A ₦400,000 payout expense is recorded, and operating profit falls by ₦400,000.

## Fix & verification
- The server no longer books a payout expense for a swap, even when no outgoing device is named. The device taken in still reaches stock.
- **Verified:** no swap had come from mobile since the issue existed, and the one payout expense in production is a genuine outright trade. No data needed repair.
- **Open follow-up (tracked separately):** mobile swaps are still only half-recorded until the app picks the outgoing device from inventory, the way the website does.
