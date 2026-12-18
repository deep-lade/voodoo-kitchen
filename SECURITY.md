# Security

Voodoo Kitchen handles customer names, phone numbers and delivery addresses, so security was treated as a feature rather than an afterthought. This page describes the approach in general terms.

## Principles

1. **Never trust the browser.** Everything the client sends is treated as untrusted input.
2. **Least privilege.** Each role can do only what it needs.
3. **Defence in depth.** Several independent layers, so one mistake doesn't expose data.
4. **Secrets stay secret.** Only the public, designed-to-be-public key exists in the website. No administrative or service keys are stored in the project.

## Data access

- Row Level Security is enabled on every table.
- Anonymous visitors can read the menu and submit new orders. They cannot read, change or delete any order.
- Only the authenticated owner can read orders, and the owner can change only an order's status, nothing else.
- Admin access requires a real login and membership in an allow-list. Public sign-ups are turned off.
- Internal tables (the admin list and security logs) are completely invisible to the website.

## Server-side validation

When an order arrives, the database itself:
- checks that the dish, day and meal exist on the current menu
- checks the dish is available and that the ordering window is open
- validates quantity and order type
- calculates the price and total from the menu, ignoring any browser-supplied values
- forces the initial status and timestamp
- applies rate limits against spam and flooding

## Order tracking

- Customers have no accounts, so each order gets a random tracking code.
- Only a **one-way hash** of the code (combined with the phone number) is stored. The code itself is shown to the customer once.
- The lookup function returns minimal fields and never returns names, phone numbers or addresses.
- Failed lookups are rate-limited per device, per phone number and globally to resist guessing.
- An earlier phone-number-only lookup was removed after review because it exposed too much.

## Website hardening

- All dynamic content is HTML-escaped before display to prevent cross-site scripting.
- No inline event handlers or inline scripts; interactions go through an allow-list.
- Image links are validated before use.
- CSV exports neutralise spreadsheet formula injection.
- Third-party scripts are pinned to exact versions with integrity hashes.
- Security headers are configured: Content Security Policy, HTTPS enforcement, clickjacking protection, MIME-sniffing protection and a restrictive permissions policy. A stricter policy is being trialled in report-only mode before being enforced.

## Honest scope

Testing covered database rules with attack-style scenarios and the frontend in an automated environment. Real-device testing and automated vulnerability scanning are listed as next steps.
