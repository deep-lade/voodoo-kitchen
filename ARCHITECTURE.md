# Architecture

## Overview

Voodoo Kitchen is a static website talking directly to a managed Postgres backend. There is no custom server: all rules live in the database, and the website is plain files served from a CDN.

```mermaid
flowchart LR
  Customer([Customer browser]) -->|loads site| Netlify[Netlify static hosting]
  Owner([Owner browser]) -->|loads site| Netlify
  Customer -->|reads menu, places orders, looks up status| DB[(Supabase Postgres)]
  Owner -->|signs in, manages orders and menu| DB
  DB --- Rules[Row Level Security and server-side rules]
```

## Order flow

```mermaid
sequenceDiagram
  participant C as Customer
  participant W as Website
  participant DB as Database
  participant K as Kitchen owner
  C->>W: Chooses a dish and fills in the form
  W->>W: Creates a tracking code and hashes it
  W->>DB: Sends the order with the hash only
  DB->>DB: Checks dish, day, meal, window, quantity
  DB->>DB: Sets price, total, status and time
  DB-->>W: Accepted or rejected
  W-->>C: Confirmation, tracking code and PDF receipt
  K->>DB: Signs in and reads incoming orders
  K->>DB: Updates order status
  C->>DB: Looks up status with phone and hashed code
  DB-->>C: Status and basic details only
```

## Key design decisions

**Static site, no framework.** The interface is a small set of views (home, menu, order, My Orders, admin). Plain JavaScript keeps the page fast, removes build tooling and keeps the free hosting tier trivial.

**No backend server.** Free-tier limits and a small team mean fewer moving parts is better. Business rules are enforced inside the database instead of in an API layer.

**Rules in the database, not the browser.** Anything a customer could tamper with (price, status, timing) is decided by the server when an order is inserted.

**Accountless order tracking.** Making customers register would reduce orders. A short private code plus the mobile number gives tracking without passwords.

**Menu as data.** The weekly menu is stored as structured records the owner edits from the dashboard, including cut-off times, availability and images.

**Ordering windows.** Each dish opens for ordering the day before it is served and closes at its cut-off time on the serving day, in Indian Standard Time. Outside that window, customers can leave a non-binding pre-order interest instead.

**Observability for the owner.** The dashboard checks for new orders every 15 seconds and plays a sound, so orders aren't missed during service.
