# BNX-010: Pricing page advertises a plan tier that doesn't exist

| Field | Value |
|---|---|
| **Type** | 💰 Money & reporting accuracy (spec vs. billing) |
| **Severity** | Medium: misleading pricing, and a risk of billing disputes |
| **Likelihood** | High: seen by every visitor to the homepage |
| **Risk score** | **6** |
| **Platform** | Web (public landing page) |
| **Status** | Fixed & verified (Nov 2026) |

## Summary
The homepage pricing section advertised a **"Pro" multi-store tier at ₦15,000/month, "Coming soon"**, with 20 staff seats, unlimited inventory and priority support. None of that matched the billing code:

| Landing page said | What the product actually does |
|---|---|
| A separate "Pro" tier | There's one plan, priced per store |
| Unlimited inventory | Nothing unlocks unlimited inventory |
| Priority support | Not something that's sold |
| Multi-store "Coming soon" | Multi-store was already live |

## How it was found
A spec-vs-implementation check: comparing every price, limit and feature claim on the marketing pages with what the billing code charges and enforces.

## Root cause
Prices and limits were typed into the page by hand, so they drifted from the billing configuration.

## Fix & verification
- The pricing section now reads its figures from the **same configuration the biller uses** (plan price, maximum stores per account, free days on an added store), so they can't drift again.
- The fake tier, the "Most popular" badge and the struck-through "Priority support" were removed. A real "Multiple Stores" card and an FAQ entry were added.
- **Verified:** every number on the page was cross-checked against the billing configuration.
