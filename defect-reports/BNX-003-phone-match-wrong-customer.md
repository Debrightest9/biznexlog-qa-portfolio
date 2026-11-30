# BNX-003: Phone-number match records the sale and receipt under a different customer

| Field | Value |
|---|---|
| **Type** | 🔐 Access control & privacy |
| **Severity** | High: a sale is attributed to the wrong person, and their receipt goes to someone else's email |
| **Likelihood** | Medium: needs a phone number already on file under another name (shared or mistyped numbers) |
| **Risk score** | **6** |
| **Platform** | Android app (the website had the same behaviour and was fixed alongside) |
| **Status** | Fixed & verified (Aug 2026) |

## Summary
To prevent duplicate customers, the API returns the existing record when a phone number matches. It never overwrites the name and only fills in a blank email. So typing **a new person's name** against **someone else's phone number** quietly recorded the sale under the existing customer and emailed the receipt to **their** address. Nothing on screen said so.

## Steps to reproduce
1. Customer A exists: "Ada Obi", phone 0803 000 0001, ada@example.com.
2. In POS, start a sale and enter customer "Tunde Bello" with phone 0803 000 0001.
3. Complete the sale.

## Expected result
The app warns that this number belongs to Ada Obi and asks who the sale is for before continuing.

## Actual result
The sale was silently recorded against Ada Obi, and the receipt was emailed to ada@example.com.

## Fix & verification
- The customer step now stops on a confirmation naming **who the sale will be recorded against** and **where the receipt will go**. Continue stays hidden until it's answered.
- A match where the name agrees still passes straight through, so normal use isn't slowed down.
- **Verified:** on web and mobile. Added as [POS-08, POS-09](../test-cases/pos-checkout.md).
