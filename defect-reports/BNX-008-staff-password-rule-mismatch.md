# BNX-008: Add Staff form accepts passwords the API rejects

| Field | Value |
|---|---|
| **Type** | 🔁 Cross-platform & spec consistency |
| **Severity** | Medium: the owner can't add staff, but the error is recoverable |
| **Likelihood** | High: most owners pick a simple password for new staff |
| **Risk score** | **6** |
| **Platform** | Android app |
| **Status** | Fixed & verified (Sept 2026) |

## Summary
The server's password rule was tightened to require **upper and lower case and a number** as well as 8 characters. The mobile **Add Staff** form still only checked length, so it accepted passwords like `staffpass` and then failed on submit.

## Steps to reproduce
1. On mobile, open Staff → Add Staff.
2. Enter password `staffpass` (8+ characters, lowercase only).
3. Submit.

## Expected result
The form shows all three rules, marks the unmet ones, and doesn't submit.

## Actual result
The form accepts it, and the API rejects it on submit.

## Root cause
Register and Reset Password had been updated to the new rule, but Add Staff, a secondary form, was missed.

## Fix & verification
- The Add Staff form uses the same shared password rules as every other form.
- **Verified:** the full [password suite](../test-cases/password-rules.md) runs on **every** form that sets a password, not just Register.
