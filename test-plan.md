# Test Plan: BizNexlog Web + Mobile Release

| | |
|---|---|
| **Product** | BizNexlog: inventory, POS and marketplace for phone & gadget retailers |
| **Platforms** | Web (desktop + mobile browser), Android app (APK / Play build), REST API |
| **Author** | Bright Edom, Product & QA Lead |
| **Type** | Release test plan (functional, regression, cross-platform) |

## 1. Objective

Confirm that a release is safe for live stores. Sales, stock and money figures must be correct, access rules must hold, and the web and mobile apps must enforce the same rules.

## 2. Scope

### In scope

| Area | Key behaviours under test |
|---|---|
| **Authentication** | Login, registration, email verification, password reset, password rules |
| **Inventory** | Add/edit items, IMEI validation (15 digits + Luhn), duplicate IMEI (409), stolen-device warning, low-stock alerts, categories |
| **POS / Sales** | Product search, cart, VAT toggle, discounts, payment methods (Cash, Card, Transfer, Split, Credit, Crypto), checkout, receipts, voids |
| **Customers & Debtors** | Customer matching by phone, credit sales, debt payments, payment reversal |
| **Trade-In** | Outright and swap trade-ins, valuation, payout recording |
| **Subscription & Wallet** | Trial, Active, Past-due, Expired, Suspended states; read-only mode; wallet top-up; insufficient funds |
| **Roles & Permissions** | Owner / Manager / Staff / Cashier; cost-price visibility; custom role grids |
| **Multi-store** | Store switcher, "view all stores", stock transfers |
| **Offline mode (mobile)** | Queued writes, sync replay, failed/conflict states |
| **Phone Check / Lost & Stolen** | IMEI lookup, filing reports (including from read-only accounts) |

### Out of scope

- Load and performance testing
- Third-party provider internals (payment gateway, IMEI check provider); only our handling of their responses and errors is tested
- iOS (not yet released)

## 3. Approach

| Technique | Where it's used |
|---|---|
| **Risk-based prioritisation** | Money, stock and access-control flows are tested first and most deeply |
| **Boundary-value / equivalence partitioning** | IMEI length and checksum, password rules, wallet balance vs. plan price, trial days remaining |
| **State-transition testing** | Subscription states (TRIAL → EXPIRED → ACTIVE, ACTIVE → PAST_DUE → SUSPENDED) |
| **Cross-platform comparison** | Same input on web, mobile and API; results must match |
| **Exploratory sessions** | Time-boxed charters, e.g. *"Explore checkout on a throttled network with double taps"* |
| **Regression** | Re-run the core suites in [`test-cases/`](test-cases/) on every release candidate, plus a re-test of every defect fixed since the last release |

## 4. Environments

| Environment | Use |
|---|---|
| Staging web + API | Functional and regression testing with seeded test stores |
| Android device(s) | APK release candidates on physical devices, including low-end Android |
| Browser DevTools | Network throttling (Slow 3G), offline toggle, request inspection |
| Test accounts | One per role (Owner, Manager, Staff, Cashier) and per subscription state |

## 5. Entry & exit criteria

**Entry:** the build is deployed to staging, the release notes list every change, and the test accounts are seeded.

**Exit:**
- 100% of Critical and High test cases executed
- No open **Critical** or **High** defects
- Any open Medium defects have a documented workaround and owner sign-off
- Cross-platform checks pass for IMEI, password and read-only rules

## 6. Risk areas

| Risk | Why it matters | Mitigation |
|---|---|---|
| Duplicate writes (double tap, retry, offline replay) | Duplicate sales inflate revenue and double-deduct stock | Double-tap and dropped-response tests on every write screen |
| Web/mobile rule drift | One client accepts what the API rejects | Shared input tables run on both clients |
| Financial calculations | Wrong profit or debt figures break owner trust | Worked examples with known expected totals |
| Permission changes | New features can silently deny or expose access | Test every role on each new permission |
| Read-only (expired) accounts | Must keep reading data but refuse writes | Gate tests on every route into a write action, not just one button |

## 7. Deliverables

- Executed test case suites with pass/fail results
- Defect reports in the [standard template](templates/bug-report-template.md)
- Release sign-off summary: what was tested, what's open, and the risk of shipping
