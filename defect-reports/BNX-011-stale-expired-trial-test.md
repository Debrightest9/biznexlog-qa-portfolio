# BNX-011: Regression test asserts a rule that was deliberately removed

| Field | Value |
|---|---|
| **Type** | 🔁 Cross-platform & spec consistency (test suite) |
| **Severity** | Low: no user impact, but it erodes trust in the test suite |
| **Likelihood** | High: failed on every run for two months |
| **Risk score** | **3** |
| **Platform** | Automated test suite |
| **Status** | Fixed & verified (Nov 2026) |

## Summary
A test asserting **"an expired trial loses the Marketplace"** had been failing since early September. That behaviour was **removed on purpose**: hiding whole features from a store that had only stopped paying (Trade-In vanished from the sidebar) contradicted the promise that *"you keep every record"*. The test was written a week before that decision and never updated, so for two months the suite showed a red line asserting the **opposite** of the intended rule.

## Why it matters
A test that's always red trains people to ignore red. A real regression in read-only mode could have hidden behind it.

## Fix & verification
- The test now asserts the rule as it stands, with both halves together: **an expired trial keeps every feature, and is read-only**. Asserting only the first half is what made the old expectation look reasonable.
- **SUSPENDED** is now tested too, since that's the state that really does remove features and the one the original test had confused itself with.
- A companion check runs the same rule against a live database.
- **Process change:** when a business rule changes, search the test suites for assertions about it as part of the same change. Mirrored in [SUB-13](../test-cases/subscription-read-only.md).
