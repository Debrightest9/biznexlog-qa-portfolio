# Test Suite: Password Rules

**Rule (enforced by the server):** at least **8 characters**, an **uppercase and a lowercase letter**, and **at least one number**.
**Applies to:** Register, Reset Password, Change Password, Add Staff (web + mobile).
**Cross-platform requirement:** every form must show and enforce the same three rules. A form that accepts a password the API then rejects is a defect (see [BNX-008](../defect-reports/BNX-008-staff-password-rule-mismatch.md)).

| ID | Input | Class | Expected | Priority |
|---|---|---|---|---|
| PWD-01 | `Biznex26` | 8 chars, upper + lower + digit | Accepted; all three rules ticked | P1 |
| PWD-02 | `Biznex2` | 7 chars (boundary −1) | Rejected: length rule unmet | P1 |
| PWD-03 | `biznex26` | No uppercase | Rejected: case rule unmet | P1 |
| PWD-04 | `BIZNEX26` | No lowercase | Rejected: case rule unmet | P1 |
| PWD-05 | `Biznexlog` | No digit | Rejected: number rule unmet | P1 |
| PWD-06 | `Bz1` + 125 more characters | Very long | Accepted, or a clear maximum is shown. No crash and no silent truncation | P2 |
| PWD-07 | `Bíznex26` | Accented letter | Behaviour is the same on client and server | P3 |
| PWD-08 | `Biznex26` on **Add Staff** (mobile) | Same rule on a secondary form | Same three rules shown and enforced as on Register | P1 |
| PWD-09 | Show/hide toggle | Tap the eye icon | Password visible/hidden; rule ticks don't reset | P3 |
| PWD-10 | Paste with trailing space | `Biznex26 ` | Same result on web, mobile and API | P2 |
