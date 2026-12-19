# Voodoo Kitchen

**A full-stack ordering system for a neighbourhood home kitchen: customer storefront, order tracking and an owner dashboard.**

**Live site:** https://voodookitchen.netlify.app/

> The source code for this project is closed. This repository is a showcase: what I built, how it works and the engineering decisions behind it. No code or database scripts are published here.

---

## Screenshots

| Home                               | Weekly menu                          |
|------------------------------------|--------------------------------------|
| ![Home page](screenshots/home.png) | ![Weekly menu](screenshots/menu.png) |

| Order form                           |Track Orders                                |  
|--------------------------------------|--------------------------------------------|
| ![Order form](screenshots/order.png) |![Track Orders](screenshots/track_order.png)|

---

## What it does

**For customers**
- Browse a weekly menu organised by day and meal (Breakfast, Lunch, Dinner)
- Place an order request while ordering is open, or leave a pre-order interest outside the ordering window
- Get a private tracking code and a downloadable PDF receipt
- Check order status later under **My Orders** using a mobile number and tracking code
- Works well on phones, since most customers order from one

**For the kitchen owner**
- Secure admin login
- Order desk with a status workflow: New, Confirmed, On the way, Delivered, Rejected
- Menu editor: add dishes for any day and meal, set order cut-off times, mark items available or unavailable, and add photos by upload, link or automatic suggestion
- Performance view: delivered orders, portions, top dish, monthly revenue, best sellers, filters by week, month and all time
- CSV export of orders
- Live new-order alerts with a sound chime while the dashboard is open

---

## Tech stack

| Layer        | Choice                                                                       |
|--------------|------------------------------------------------------------------------------|
| Frontend     | Vanilla HTML, CSS and JavaScript (no framework, no build step)               |
| Backend      | Supabase: PostgreSQL, Authentication, Row Level Security, database functions |
| PDF receipts | jsPDF                                                                        |
| Hosting      | Netlify                                                                      |
| Cost         | Runs entirely on free tiers                                                  |

---

## Engineering highlights

- **The database is the source of truth.** Prices, order status, timestamps, menu matching and the ordering window are all enforced on the server side. The browser is never trusted, so editing the page can't change what an order costs or bypass the cut-off.
- **Privacy-first order tracking.** Customers have no accounts. Each order gets a random tracking code, and only a hash of it is stored. Lookups return the minimum information and are rate-limited.
- **Defence in depth.** Row Level Security, input escaping, a Content Security Policy and pinned, integrity-checked third-party scripts.
- **Built to a budget.** Designed to stay free: no server functions, no paid services, minimal deploys.

Details: [Architecture](ARCHITECTURE.md) and [Security](SECURITY.md).

---

## Known limitations and next steps

I keep an honest list of trade-offs:

- Anyone who knows both a customer's mobile number and tracking code can see that order's status. Repeated wrong guesses can temporarily lock a lookup.
- The menu uses day names rather than dates, so it needs a weekly refresh by the owner.
- Orders placed before tracking codes were introduced can't be looked up by customers.
- Not yet done: enforcing the strictest Content Security Policy, a full real-device test pass, and a separate staging environment.

---

## About

Designed and built by **Deep-Lade**.


This is a live site for a real kitchen. You're welcome to browse.
---

## License

Copyright (c) 2026 Deep Lade. All rights reserved. See [LICENSE](LICENSE).
