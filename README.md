# DgDine

**DgDine** is a SaaS platform for restaurants and cafes to run QR-code-based digital menus and ordering — no app install for customers, no reprinting menus every time a price changes.

🔗 **Live:** [dgdine.in](https://dgdine.in) · **Customer menu:** menu.dgdine.in

> **Note on this repo:** This is a **documentation-only** repository. The production codebase is closed-source; what's here is a technical write-up of how DgDine is designed and built, for anyone interested in the system architecture.

---

## What it does

An owner signs up, creates a menu, and gets a QR code to place on their tables. Customers scan it, browse the menu, and order from their phone — no app, no login required. Orders land on the restaurant's staff dashboard and print automatically to a kitchen thermal printer. Owners manage everything — menu items, staff accounts, live orders, and billing — from their own dashboard.

## Why it's architecturally interesting

Most SaaS platforms serve every customer from one shared backend. DgDine doesn't — **every restaurant gets its own dedicated AWS Lambda function**, provisioned automatically the moment they sign up, running the same codebase but fully isolated from every other restaurant's data and traffic.

That single decision shapes most of the rest of the system:
- A traffic spike or bug at one restaurant can't affect any other restaurant
- Plan limits (orders/month, menu items) are enforced locally, with no shared rate-limiter to design around
- When a restaurant upgrades their plan, the control plane pushes the new limits straight to that restaurant's function — signed with HMAC so the receiving function can trust it — rather than the restaurant backend having to check in

Read the full breakdown in [ARCHITECTURE.md](./dgdine-docs/ARCHITECTURE.md).

## Highlights

- **QR-code digital menus** with a downloadable "Scan & Order" table card
- **Direct-to-Lambda ordering** — the customer-facing menu talks straight to the restaurant's own backend, not through a shared API
- **Kitchen printing via MongoDB change streams** — a local bridge app watches for new orders in real time using a read-only DB connection and prints to a Bluetooth thermal printer
- **Per-restaurant staff accounts**, separate from the owner's Google OAuth login, with admin/staff roles
- **Optional geofencing** so orders must originate near the restaurant
- **Razorpay-powered subscriptions** across five tiers, from a free plan up to custom enterprise pricing
- **One codebase, many deployments** — every restaurant's Lambda runs identical code, configured entirely through environment variables

## Docs

| Doc | What's in it |
|---|---|
| [ARCHITECTURE.md](./dgdine-docs/ARCHITECTURE.md) | System diagrams — onboarding, ordering, printing, and billing flows; the control-plane/data-plane split; security notes |
| [FEATURES.md](./dgdine-docs/FEATURES.md) | Feature-by-feature deep dive: menu & ordering, order management, printing, staff accounts, geofencing, billing |
| [DEPLOYMENT.md](./dgdine-docs/DEPLOYMENT.md) | How a restaurant's backend actually gets deployed — CloudFormation, S3-sourced Lambda code, environment parameterization, idempotent deploy handling |

## Tech Stack

React + Vite · Node.js/Express · AWS Lambda · AWS CloudFormation · MongoDB · Razorpay · Google OAuth 2.0 · Web Push · Bluetooth thermal printing (Node.js)

---

Built and maintained by [Govind Sahu](https://github.com/govinndsahu).
