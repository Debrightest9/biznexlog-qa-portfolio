# Test Cases

Each suite runs on **web**, **Android** and the **API** unless marked otherwise. A case passes only when all three agree.

| Suite | Cases | Techniques |
|---|---|---|
| [IMEI validation](imei-validation.md) | 14 | Boundary values, equivalence classes, cross-platform |
| [POS checkout](pos-checkout.md) | 14 | Unhappy paths, network faults, double taps, offline replay |
| [Subscription & read-only mode](subscription-read-only.md) | 15 | State transitions, boundary values, access gating |
| [Password rules](password-rules.md) | 10 | Equivalence classes, cross-platform |

**Priority key:** P1 = money, stock or access at risk · P2 = core flow broken, workaround exists · P3 = cosmetic or wording
