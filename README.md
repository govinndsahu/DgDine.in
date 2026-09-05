# DgDine

**DgDine** is a SaaS platform for restaurants and cafes to run QR-code-based digital menus and ordering — no app install for customers, no reprinting menus every time a price changes.

🔗 **Live:** [dgdine.in](https://dgdine.in) · **Customer menu:** menu.dgdine.in

> **Note on this repo:** This is a **documentation-only** repository. The production codebase is closed-source; what's here is a technical write-up of how DgDine is designed and built.

---

## What it does

An owner signs up, creates a menu, and gets a QR code to place on their tables. Customers scan it, browse the menu, and order from their phone — no app, no login required. Orders land on the restaurant's staff dashboard and print automatically to a kitchen thermal printer. Owners manage everything — menu items, staff accounts, live orders, and billing — from their own dashboard.

## Why it's architecturally interesting

Most SaaS platforms serve every customer from one shared backend. DgDine doesn't — **every restaurant gets its own dedicated AWS Lambda function**, provisioned automatically the moment they sign up, running the same codebase but fully isolated from every other restaurant's data and traffic. That's fronted by a **Cloudflare caching layer** that absorbs the vast majority of read traffic (menu browsing, page refreshes) before it ever reaches AWS.

That combination shapes the rest of the system:

- A traffic spike or bug at one restaurant can't affect any other restaurant
- Plan limits are enforced locally, with no shared rate-limiter to design around
- Menu images are cached for up to a year with zero staleness risk (unique keys per upload), while menu data uses a short cache window plus active purge-on-edit
- When a restaurant upgrades their plan, the control plane pushes the new limits straight to that restaurant's function — signed with HMAC — rather than the restaurant backend having to check in

Read the full breakdown in [ARCHITECTURE.md](./dgdine-docs/ARCHITECTURE.md).

## Highlights

- **QR-code digital menus** with a downloadable "Scan & Order" table card
- **Edge-cached ordering** — repeat menu views are served from Cloudflare's cache, not the restaurant's Lambda, at effectively zero marginal cost
- **Kitchen printing via MongoDB change streams** — a local bridge app watches for new orders in real time using a read-only DB connection and prints to a Bluetooth thermal printer
- **Per-restaurant staff accounts**, separate from the owner's Google OAuth login, with admin/staff roles
- **Optional geofencing** so orders must originate near the restaurant
- **Razorpay-powered subscriptions** across five tiers plus custom enterprise pricing
- **One codebase, many deployments** — every restaurant's Lambda runs identical code, configured entirely through environment variables

## Docs

| Doc                                  | What's in it                                                                                                                     |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| [ARCHITECTURE.md](./dgdine-docs/ARCHITECTURE.md) | System diagrams — onboarding, ordering, printing, billing, and caching flows; the control-plane/data-plane split; security notes |
| [FEATURES.md](./dgdine-docs/FEATURES.md)         | Feature-by-feature deep dive: menu & ordering, order management, printing, staff accounts, geofencing, billing, caching          |
| [DEPLOYMENT.md](./dgdine-docs/DEPLOYMENT.md)     | CloudFormation + Cloudflare DNS orchestration, caching setup, and a real production cost model                                   |

## Tech Stack

React + Vite · Node.js/Express · AWS Lambda · AWS CloudFormation · MongoDB · Cloudflare (CDN, DNS, R2) · Razorpay · Google OAuth 2.0 · Web Push · Bluetooth thermal printing (Node.js)

---

Built and maintained by [Govind Sahu](https://github.com/govinndsahu).
