# Defect Reports

11 defects from BizNexlog QA in 2026, all now **fixed and verified**. Each report uses the [standard template](../templates/bug-report-template.md).

## The 4 defect types

| Type | What it covers | Why it's tested first |
|---|---|---|
| 🧱 **Data integrity** | Duplicate, lost or drifting records | A store owner can't trust a stock count or a sales total that's wrong |
| 💰 **Money & reporting accuracy** | Profit, expenses, debts, prices shown or charged | Wrong figures lead to wrong business decisions and billing disputes |
| 🔐 **Access control & privacy** | Roles, permissions, read-only mode, data reaching the wrong person | Silent denials block work; silent exposure breaks trust and privacy |
| 🔁 **Cross-platform & spec consistency** | Web, mobile, API and tests disagreeing about a rule | One client accepting what another rejects is a bug waiting to happen |

## Risk matrix

**Risk score = Severity × Likelihood**

| Severity ↓ / Likelihood → | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| **Critical (4)**: money/stock wrong or lost | 4 | 8 | **12** |
| **High (3)**: core flow wrong, no workaround | 3 | 6 | 9 |
| **Medium (2)**: wrong but a workaround exists | 2 | 4 | 6 |
| **Low (1)**: cosmetic, wording, test hygiene | 1 | 2 | 3 |

Score ≥ 8 blocks a release · 5–7 fix this release · ≤ 4 schedule it

## Defect log (ranked by risk)

| ID | Title | Type | Sev. | Lik. | Risk | Platform |
|---|---|---|---|---|---|---|
| [BNX-001](BNX-001-duplicate-sale-offline-replay.md) | Dropped checkout response creates a duplicate sale through the offline queue | 🧱 Data integrity | Critical | High | **12** | Android + API |
| [BNX-002](BNX-002-double-tap-duplicate-save.md) | Double tap on Save creates duplicate inventory items and trade-in accepts | 🧱 Data integrity | High | High | **9** | Android |
| [BNX-004](BNX-004-new-permission-reads-as-denial.md) | A newly added permission is silently denied to customised roles | 🔐 Access | High | High | **9** | Web + API |
| [BNX-006](BNX-006-tradein-payout-double-counted.md) | Trade-in payouts counted twice, so a profitable trade shows as a loss | 💰 Money | High | High | **9** | Web + API |
| [BNX-007](BNX-007-debt-balance-drift.md) | Customer debt balance drifts from the ledger; voided sale reinstated | 🧱 Data integrity | Critical | Medium | **8** | API |
| [BNX-003](BNX-003-phone-match-wrong-customer.md) | Phone-number match records the sale and receipt under a different customer | 🔐 Access & privacy | High | Medium | **6** | Android |
| [BNX-005](BNX-005-swap-booked-as-cash-payout.md) | Mobile swap trade-in booked as a cash payout | 💰 Money | High | Medium | **6** | Android + API |
| [BNX-008](BNX-008-staff-password-rule-mismatch.md) | Add Staff form accepts passwords the API rejects | 🔁 Cross-platform | Medium | High | **6** | Android |
| [BNX-009](BNX-009-staff-locked-out-of-transfers.md) | Staff given the Transfers permission still can't use it | 🔐 Access | Medium | High | **6** | Web + API |
| [BNX-010](BNX-010-landing-page-nonexistent-tier.md) | Pricing page advertises a plan tier that doesn't exist | 💰 Money | Medium | High | **6** | Web |
| [BNX-011](BNX-011-stale-expired-trial-test.md) | Regression test asserts a rule that was deliberately removed | 🔁 Spec | Low | High | **3** | Test suite |

## Lessons that became test cases

- **Disabling a button on "request pending" is too late.** Anything awaited before the request leaves a gap → double-tap cases on every write screen ([POS-10](../test-cases/pos-checkout.md)).
- **"Failed" doesn't mean "didn't happen".** A lost response can hide a successful write → dropped-response cases ([POS-11](../test-cases/pos-checkout.md)).
- **Missing isn't the same as denied.** Allow-lists need a test for every permission added after a role was customised.
- **Guard the write, not the doorway.** Read-only checks are tested from every route into a form ([SUB-12](../test-cases/subscription-read-only.md)).
- **Work the numbers by hand.** Profit and debt figures get worked examples with known answers, not just "a number appears".
