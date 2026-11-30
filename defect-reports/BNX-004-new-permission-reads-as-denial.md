# BNX-004: A newly added permission is silently denied to customised roles

| Field | Value |
|---|---|
| **Type** | 🔐 Access control |
| **Severity** | High: managers lose access to a feature the owner never turned off |
| **Likelihood** | High: affects every store that customised a role before the permission existed |
| **Risk score** | **9** (release blocker) |
| **Platform** | Web + API (and mobile, which reads the same permissions) |
| **Status** | Fixed & verified (Oct 2026) |

## Summary
Role permissions are stored as an **allow-list**: a permission that's on has a row, and one that's off has no row. When a new permission (Quotations) was added to the product, stores that had **already customised** a role had no row for it, so the system read that as "denied". In production, **9 of 27 customised Manager roles** were silently blocked from Quotations.

## Preconditions
A store whose owner customised the Manager role **before** the Quotations permission was released.

## Steps to reproduce
1. As Owner, customise the Manager role (any change) and save.
2. Release a build that adds a new permission (Quotations, default **on** for Managers).
3. Log in as a Manager in that store and open Quotations.

## Expected result
The Manager gets the default for the new permission (allowed), because the owner has never seen it or made a decision about it.

## Actual result
Quotations is hidden and access is refused.

## Impact
Owners were unaffected (their role is locked and uses defaults), which is why it went unnoticed: the person who sets permissions never saw the problem.

## Fix & verification
- A single function now decides what a role holds. Each save records the **list of permissions that existed at the time**. A permission introduced after that falls back to the role default, while one the owner saw and switched off stays off.
- Saving a role with everything switched off now counts as a real decision, rather than looking like "never customised".
- **Verified (read-only against production data):** 9 managers gain Quotations, no permission is lost anywhere, and untouched roles are unchanged.
- **New regression rule:** every new permission is tested against a role customised *before* it existed.
