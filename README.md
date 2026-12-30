# FLUX · Personal Finance Manager

A personal finance web app to plan savings, track investments, lending, borrowing and goals, and get rule-based financial suggestions. Built with plain HTML, CSS and JavaScript, with Supabase for login and cloud sync, and hosted on Netlify.

**Live app:** https://flux-fin.netlify.app
**Privacy policy:** https://flux-fin.netlify.app/privacy.html

> **Disclaimer:** FLUX is a personal planning and tracking tool. It does not give SEBI-registered investment advice, stock recommendations, or guaranteed returns. Verify market rates, tax rules, and product details from official sources before making any financial decision.

---



## Features

- **Overview:** enter the amount saved this month, see the investable amount, and get a plan showing how much to put in each asset bucket, based on a chosen risk mode (Chill, Balanced, Full send).
- **Holdings:** add stocks, equity mutual funds, crypto, gold, silver, bonds, FD/RD, and cash. Prices are updated manually. Profit/loss is calculated automatically.
- **Lending:** record money given to people, with interest, repayments, and outstanding amounts.
- **Borrowing:** record loans taken, with EMI, payments, and outstanding principal.
- **Goals:** set a target and deadline, track progress, and see the monthly amount needed.
- **Ideas:** an educational guide to asset classes, with risk level, growth potential, and key risks.
- **Ledger:** a log of investments, withdrawals, lending, borrowing, and repayments.
- **Suggestions:** simple, rule-based alerts (emergency fund, concentration, high-interest debt, overdue loans, goal shortfall).
- **Login:** email/password and Google sign-in, with password reset.
- **Cloud sync:** each user's data is saved to their own account and loads on any device after login.

## Tech stack

- **Frontend:** HTML, CSS (glassmorphism, responsive layout), vanilla JavaScript. 
- **Backend:** Supabase (Authentication, Postgres database, Row Level Security).
- **Hosting:** Netlify (static hosting).

## Project structure

```
index.html      Main app (UI, logic, Supabase connection)
privacy.html    Privacy policy and disclaimer page
README.md       This file
screenshots/    Screenshots used in this README
```

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser.
3. Without Supabase keys, the login screen shows a message, and you can use **Bina login ke local mode me try karo** to try the app. Data stays only in that browser.



## Status

- Core features are implemented in the code.
- Manual testing has been done for login, cloud save and reload, and two-account data separation.
- Not yet done: a full automated test suite, a security review by a third party, and a mobile device test matrix.

## Roadmap

- Safe sync when the same account is edited on two devices (conflict handling)
- Edit options for holdings, lending, borrowing, and goals
- Replace browser `prompt()` dialogs with proper forms
- CSV import and export, and data backup
- Installable app (PWA)
- Optional live price integration

## License

To be decided.
