# BNX-002: Double tap on Save creates duplicate inventory items and trade-in accepts

| Field | Value |
|---|---|
| **Type** | 🧱 Data integrity |
| **Severity** | High |
| **Likelihood** | High: impatient taps on a slow network are normal behaviour |
| **Risk score** | **9** (release blocker) |
| **Platform** | Android app |
| **Status** | Fixed & verified (Sept 2026) |

## Summary
On **Add Inventory**, entering a new supplier name made the app create the supplier first, then save the item. The Save button stayed active for that whole round trip, so every extra tap started another save. On **Trade-In → Complete**, two taps could stack two confirmation dialogs, and each one sent an accept.

## Steps to reproduce
1. Throttle the network.
2. Add Inventory → fill in the form with a **new** supplier name → tap **Save** three times quickly.
3. Check the inventory list.

## Expected result
One item and one supplier.

## Actual result
Multiple saves sent. Depending on timing, duplicate items or duplicate-IMEI errors.

## Root cause
The button was disabled based on the "request pending" state, which only turns on once the item request starts. The supplier request before it left a window where the button was live.

## Fix & verification
- Both screens now check and set a "submitting" flag **synchronously** on the first tap, before anything is sent.
- The server also serialises creates per identifier as a second line of defence.
- **Verified:** rapid taps on Save and Complete under throttling send exactly one request. A double-tap case was added for every write screen.
