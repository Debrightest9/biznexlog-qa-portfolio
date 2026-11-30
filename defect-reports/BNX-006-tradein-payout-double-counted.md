# BNX-006: Trade-in payouts counted twice, so a profitable trade shows as a loss

| Field | Value |
|---|---|
| **Type** | 💰 Money & reporting accuracy |
| **Severity** | High: the headline profit figure is wrong |
| **Likelihood** | High: every store that does trade-ins |
| **Risk score** | **9** (release blocker) |
| **Platform** | Web dashboard + API (mobile dashboard reads the same figures) |
| **Status** | Fixed & verified (Oct 2026) |

## Summary
A trade-in payout was recorded as an operating expense on the day of the trade, **and** counted again as the device's cost price when it was later sold. The same money was subtracted twice.

## Worked example (the test that exposed it)

| Step | Amount |
|---|---|
| Customer trades in a phone, shop pays out | ₦800,000 |
| Shop later sells that phone | ₦1,050,000 |
| **Real profit on the trade** | **₦250,000** |
| Dashboard showed: ₦800k expense + ₦800k cost of goods | **−₦550,000 loss** |

## Steps to reproduce
1. Record an outright trade-in with a ₦800,000 payout.
2. Sell the traded-in device for ₦1,050,000.
3. Compare the dashboard's Operating Profit with the hand-worked figure.

## Expected result
Revenue − cost of goods = gross profit ₦250,000. The payout doesn't appear in operating expenses.

## Actual result
Operating profit understated by ₦800,000.

## Fix & verification
- **Operating Profit = Gross Profit − running costs** (rent, fuel, salaries) only. A trade-in payout is the price of stock, so it reaches profit through cost of goods when the device sells.
- Payouts now appear as their own figure, so the cash leaving the till is still visible.
- Expenses with **no group** still count as operating (most expenses have none). This edge case was tested specifically.
- **Verified:** Revenue, Gross Profit, Operating Expenses and Operating Profit on screen now add up, checked against the worked example above.
