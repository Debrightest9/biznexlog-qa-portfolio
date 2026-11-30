# BNX-007: Customer debt balance drifts from the ledger; voided sale reinstated

| Field | Value |
|---|---|
| **Type** | 🧱 Data integrity |
| **Severity** | Critical: money owed by a customer is invisible and can't be collected |
| **Likelihood** | Medium: triggered by voids on credit sales |
| **Risk score** | **8** (release blocker) |
| **Platform** | API (affects web and mobile Debtors screens) |
| **Status** | Fixed & verified (Nov 2026) |

## Summary
A store reported a customer who owed money but **didn't appear on Debtors** and **couldn't be paid down**. Investigating it uncovered three separate faults.

| # | Fault | Effect |
|---|---|---|
| 1 | The customer's balance was a running total that four flows nudged up and down (sale, debt payment, void, credit hold). Nothing ever checked it against the actual sales and payments. | After the first void, the balance was only right by accident |
| 2 | The automatic reconciler counted **voided** sales. It decided later payments covered a voided sale and set it back to COMPLETED three days later. | A void was undone without anyone touching it |
| 3 | Voiding a sale left its On Hold record marked OWING. | On Hold showed money owed on a receipt that no longer existed |

## Steps to reproduce (simplified)
1. Make a credit sale to a customer.
2. Void the sale.
3. Record a later debt payment for the same customer.
4. Wait for the reconciler to run, then check Sales, Debtors and On Hold.

## Expected result
The voided sale stays voided. The balance equals unpaid sales minus payments. On Hold is cleared.

## Actual result
The sale is back to COMPLETED, the balance doesn't match, the customer is missing from Debtors, and On Hold still shows money owed.

## Fix & verification
- The balance is now **worked out from the ledger every time**, never stored and nudged.
- The reconciler ignores voided sales. Voiding a sale clears its On Hold row.
- **New feature from this investigation:** a debt payment recorded in error can be **reversed**. The record stays, marked with a reason, and no cash-out is written because no cash left the till.
- **Verified:** a test script measures cash and bank totals before and after both taking and reversing a payment, and replays the exact sequence that caused the original report.
