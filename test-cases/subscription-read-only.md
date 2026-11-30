# Test Suite: Subscription States & Read-Only Mode

**Rules under test**
- Read-only states are **EXPIRED** (a trial that ended unpaid) and **SUSPENDED** (a paid plan lapsed past its grace period).
- Read-only means **every record stays visible and every feature stays reachable, but writes are refused**. The API returns 403 regardless of what the app shows.
- Trial reminder banners start **7 days** before the trial ends. The grace period after a failed payment is **7 days**.
- **Exception:** filing a Lost/Stolen report stays allowed for read-only stores, because it protects other shops.
- Viewing **"all stores at once"** is also read-only, but with a different message (pick one store first).

## State transitions

| ID | From → To | Trigger | Expected banner | Writes allowed? | Priority |
|---|---|---|---|---|---|
| SUB-01 | (new) → TRIAL | Register a store | `Free trial · N days left` · `Billing starts <date>` | ✅ | P1 |
| SUB-02 | TRIAL → EXPIRED | Trial end date passes unpaid | `Free trial ended` · `Your account is read-only…` | ❌ | P1 |
| SUB-03 | EXPIRED → ACTIVE | Pay from wallet | `Active` · `Next billing <date>` | ✅ | P1 |
| SUB-04 | ACTIVE → PAST_DUE | Renewal fails | `Payment past due` | ✅ (grace period) | P1 |
| SUB-05 | PAST_DUE → SUSPENDED | 7 days pass unpaid | `Account suspended` | ❌ | P1 |
| SUB-06 | ACTIVE → CANCELLED | User cancels | `Cancelled` · `Activate the plan below to resume.` | ✅ | P2 |

## Boundary values

| ID | Scenario | Expected | Priority |
|---|---|---|---|
| SUB-07 | Trial with 8 days left | No reminder banner yet | P3 |
| SUB-08 | Trial with 7 days left | Reminder banner appears | P3 |
| SUB-09 | Trial with 1 day left | `1 day left` (singular, not "1 days") | P3 |
| SUB-10 | Wallet balance = plan price exactly | Payment succeeds; no shortfall message | P1 |
| SUB-11 | Wallet balance = plan price − ₦1 | Blocked with `Insufficient wallet balance. You need ₦1 more…` showing required and available amounts | P1 |

## Read-only gating

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| SUB-12 | Every route into a write | In an EXPIRED store, open Add Inventory from **(a)** the Inventory tab, **(b)** the Home quick action, **(c)** a notification, **(d)** the menu → fill the form → Save | Refused with the same explanation by every route. The guard sits on the save, not on the button that opened the screen | P1 |
| SUB-13 | Data remains readable | EXPIRED store → open Inventory, Sales, Debtors, Reports, Trade-In | Everything is visible; no feature or menu item disappears | P1 |
| SUB-14 | Lost/Stolen exception | EXPIRED store → File Report | Report submits successfully | P1 |
| SUB-15 | "All stores" view | Multi-store owner → view all stores → try to add stock | Message: `Pick one store to add stock…`. **Not** "Free trial ended", and no Subscribe button | P2 |
