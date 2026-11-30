# Test Suite: IMEI Validation

**Feature:** IMEI field on Add Inventory, Edit Inventory, Trade-In, Lost/Stolen report and Phone Check.
**Rule:** an IMEI must be **exactly 15 digits** and pass the **Luhn checksum**. An empty field is not a format error; whether it's required depends on the form.
**Messages:** `Must be exactly 15 digits` · `Invalid IMEI (Luhn check failed)`
**Cross-platform requirement:** web, mobile and API must accept and reject exactly the same values.

## Format & checksum (boundary values + equivalence classes)

| ID | Input | Class | Expected | Priority |
|---|---|---|---|---|
| IMEI-01 | `353951101234562` | Valid: 15 digits, Luhn passes | Accepted, no message | P1 |
| IMEI-02 | `490154203237518` | Valid: second known-good IMEI | Accepted | P1 |
| IMEI-03 | `353951101234563` | 15 digits, last digit off by one | `Invalid IMEI (Luhn check failed)` | P1 |
| IMEI-04 | `35395110123456` | 14 digits (lower boundary −1) | `Must be exactly 15 digits` | P1 |
| IMEI-05 | `3539511012345620` | 16 digits (upper boundary +1) | `Must be exactly 15 digits` | P1 |
| IMEI-06 | *(empty)* | Empty | No format message; form decides if required | P2 |
| IMEI-07 | `35395110123456A` | Letter in the string | `Must be exactly 15 digits` | P2 |
| IMEI-08 | `353951 101234562` | Space inside | `Must be exactly 15 digits` (no silent stripping unless specified) | P2 |
| IMEI-09 | ` 353951101234562 ` | Leading/trailing spaces (pasted) | Confirm the intended behaviour: trimmed and accepted, or rejected. Must match on both clients | P2 |
| IMEI-10 | `35-395110-123456-2` | Dashes, as printed on some boxes | `Must be exactly 15 digits` | P3 |
| IMEI-11 | `000000000000000` | All zeros: passes Luhn | ⚠️ **Open question:** accepted by the checksum, but it's never a real device. Raised for a product decision on blocking placeholder IMEIs | P2 |
| IMEI-12 | Typing `3539511…` one digit at a time | Live validation | Shows `Must be exactly 15 digits` until the 15th digit, then clears or switches to the Luhn message | P3 |

## Business rules around the IMEI

| ID | Scenario | Steps | Expected | Priority |
|---|---|---|---|---|
| IMEI-13 | Duplicate IMEI | Add item with IMEI-01 → add a second item with the same IMEI | API returns **409**; the duplicate message is shown **under the field** (not only in a pop-up) and comes from the server's response | P1 |
| IMEI-14 | Stolen-device warning | Add an item whose IMEI is on the Lost/Stolen register | Save is held; the stolen warning and report details are shown; saving only goes ahead if the user explicitly overrides | P1 |

## Cross-platform run sheet

| ID | Web | Android | API | Match? |
|---|---|---|---|---|
| IMEI-01 … IMEI-14 | ☐ | ☐ | ☐ | ☐ |
