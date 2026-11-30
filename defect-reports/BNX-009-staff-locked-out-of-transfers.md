# BNX-009: Staff given the Transfers permission still can't use it

| Field | Value |
|---|---|
| **Type** | 🔐 Access control |
| **Severity** | Medium: multi-store owners have to receive stock transfers themselves |
| **Likelihood** | High: affects **every** staff member in a multi-store account |
| **Risk score** | **6** |
| **Platform** | Web + API |
| **Status** | Fixed & verified (Nov 2026) |

## Summary
In a multi-store account, the owner granted a staff member the **Transfers** permission. Nothing changed: the menu entry stayed hidden, and opening the page by URL showed no destination stores. Staff are exactly the people who receive stock when the van arrives.

## Steps to reproduce
1. As Owner of an account with 2+ stores, grant a Staff user the Transfers permission.
2. Log in as that Staff user.
3. Look for Transfers in the sidebar, then open the Transfers page by URL and try to send stock.

## Expected result
Transfers is visible, and the other stores in the account are listed as destinations.

## Actual result
- The sidebar hides Transfers.
- The page lists no destinations.
- The API answers **409 "this shop is not part of an account yet"**.

## Root cause
Three checks asked a question about the **person** when they should have asked about the **shop**:
1. Account lookup returned "no account" for users with no store memberships, and staff never have them.
2. The sidebar counted how many stores the *user* can switch between (always 1 for staff) instead of how many the *account* has.
3. Destinations were taken from the user's memberships instead of the account's stores.

## Fix & verification
- All three now ask about the account the current shop belongs to.
- **Verified:** tested as Owner, Manager and Staff in single-store and multi-store accounts, with the permission on and off.
