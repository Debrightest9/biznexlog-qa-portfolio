# BizNexlog — QA Portfolio

QA work on **BizNexlog**, a live inventory, point-of-sale and marketplace platform for phone and gadget retailers.
It runs on **web (Next.js)**, **mobile (React Native / Expo, Android)** and a shared **REST API**.

I'm the Product & QA Lead (01/2025 – present). This repo shows how I test it: what I plan, what I check, and how I write up what I find.

> **Note on confidentiality:** BizNexlog is a live commercial product. Customer names, store data, internal file paths and credentials have been left out. Defects are described by behaviour, the way a tester sees them.

---

## 📂 What's in here

| Folder / file | What it shows |
|---|---|
| [`test-plan.md`](test-plan.md) | Scope, approach, environments, entry/exit criteria and risk areas for a release |
| [`test-cases/`](test-cases/) | Test case suites for IMEI validation, POS checkout, subscription read-only mode and password rules |
| [`defect-reports/`](defect-reports/) | 11 defect write-ups from real issues found and fixed in 2026, grouped into 4 types and ranked by risk |
| [`templates/bug-report-template.md`](templates/bug-report-template.md) | The bug report format I use |

## 🧭 How I approach testing BizNexlog

1. **Follow the money and the stock.** Shop owners trust this app with their sales, debts and stock. Any defect that changes a total, duplicates a sale or loses a record is rated Critical, however small it looks on screen.
2. **Every rule has two clients.** The website and the mobile app each enforce the same rules (IMEI checks, password rules, read-only mode). I test the same inputs on both and against the API, because the clients drift apart.
3. **Test the unhappy path on a bad network.** Lagos shops lose signal mid-sale. Dropped responses, double taps and offline replay are where the worst bugs have come from.
4. **Check who can see what.** Roles (Owner, Manager, Staff, Cashier), cost-price visibility, expired trials and multi-store accounts all change what a user can do. Access rules get their own test cases.

## 📊 Defects at a glance

| Type | Count | Highest risk |
|---|---|---|
| 🧱 Data integrity | 3 | Critical: duplicate sale through offline replay |
| 💰 Money & reporting accuracy | 3 | High: trade-in payout counted twice in profit |
| 🔐 Access control & privacy | 3 | High: new permission silently denied to 9 of 27 customised manager roles |
| 🔁 Cross-platform & spec consistency | 2 | Medium: staff form accepted passwords the API rejected |

Full list with severity and risk scores: [`defect-reports/README.md`](defect-reports/README.md)

## 🛠 Tools & techniques used

Manual and exploratory testing · Boundary-value analysis and equivalence partitioning · Cross-platform regression · API checks (request/response shapes, status codes) · Browser DevTools (network throttling, offline mode) · Android device testing (APK builds) · Risk-based prioritisation

---

**Bright Edom**, QA / Software Tester · Brampton, ON · [LinkedIn](https://linkedin.com/in/edom-bright-tochukwu)
