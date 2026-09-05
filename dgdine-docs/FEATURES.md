# DgDine — Features

A deep dive into each feature area and how it actually works under the hood. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system-level design this all sits on top of.

## Owner Onboarding & Menu Creation

- Restaurant owners sign up / sign in to `dgdine.in` via **Google OAuth 2.0** — no separate password to manage on the owner side.
- First-time signup creates a user document; the owner then fills a short form (restaurant name, contact number, owner name, logo) which creates a **menu document** with `status: inactive`.
- On first dashboard load, DgDine detects the inactive status and deploys a **dedicated Lambda + API Gateway stack** for that restaurant via AWS CloudFormation, then wires up a `*.dgdine.in` subdomain pointing at it through Cloudflare. Once live, the subdomain is stored on the menu document and status flips to `active` — this flag prevents ever deploying a duplicate stack for the same restaurant.
- The dashboard then shows a **QR code** generated client-side from the menu's ID, along with a downloadable printable card ("Scan & Order") the owner can place on physical tables.

## Digital Menu & Ordering (Customer-Facing)

- Customers scan the table QR code to open `menu.dgdine.in/<menuId>` — a dedicated React frontend, not part of the owner dashboard.
- The page fetches basic metadata (logo, name, backend URL) from `dgdine.in`, then talks to that restaurant's own subdomain for everything else: menu items, categories, filtering by All/Veg/Non-veg, cart, and order placement. Repeat visits and page refreshes are served from Cloudflare's cache rather than hitting the restaurant's Lambda every time.
- Menu items support **half/full pricing** alongside a single fixed price, grouped by category with manual sort order.
- Placing an order opens a confirmation dialog: buyer name (optional) and table number (required). On submit, the restaurant's backend validates the order, optionally checks geofencing, checks the order count against the plan limit, and saves the order — order creation is never served from cache, it always reaches the live backend.

## Order Management (Staff/Owner-Facing)

- Live orders are queryable separately from completed ones, so staff see an active queue rather than a mixed list.
- Staff can mark a single order done, mark **all** orders done in bulk, delete an individual order, or clear a batch of orders by ID.
- Completed orders remain queryable as **order history**.
- New orders trigger a **web push notification** to subscribed staff devices.

## Kitchen Printing

- A separate, downloadable local application bridges orders to a physical thermal printer.
- It connects to the restaurant's database with a **read-only** connection string, configured via a `.env` file during a guided 4-step setup in the dashboard.
- It opens a **MongoDB change stream** on the orders collection — the moment an order is inserted, it formats and prints a ticket over Bluetooth (BLE).
- Built-in resilience: uncaught exceptions trigger an automatic restart, and it shuts down cleanly on SIGINT/SIGTERM.

## Fast Menu Loading (Cloudflare Caching)

- Product/category/config data and menu images are cached at Cloudflare's edge, so a customer's page load is typically served without the request ever reaching AWS.
- **Images** use a unique key per upload, so they can be cached for up to a year with no risk of staleness — a new photo simply gets a new URL rather than overwriting the old one.
- **Menu data** uses a short cache window (10–30 seconds) combined with an **active purge** the instant an owner edits a product or category — customers see updates within seconds without needing to wait for the cache to expire naturally.
- This also means a customer refreshing the page repeatedly (e.g. due to a shaky connection) doesn't generate additional load on the restaurant's backend or additional cost — repeat requests are absorbed by the cache.

## Staff & Admin Accounts (Per-Restaurant)

Separate from the owner's Google OAuth login on `dgdine.in` — each restaurant's own backend has its own username/password auth system:

- The **first user registered** on a restaurant's backend is automatically assigned the admin role.
- Admins can register additional staff accounts, promote a user to staff, view all users, or remove one.
- Sessions are cookie-based rather than JWT.
- Role-gated middleware (`isLoggedIn`, `isAdmin`, `isStaff`) protects sensitive routes.

## Location Validation (Geofencing)

- Owners can optionally require that orders originate from within a set radius of the restaurant's physical location.
- Configuration stores a latitude/longitude/radius; toggleable per restaurant at any time.

## Subscriptions & Billing

- Plans are tiered by monthly order volume and menu-item count: **Free** (100 orders / 10 items, ₹0), **Starter** (5,000 / 100, ₹69), **Growth** (15,000 / 100, ₹129 — most popular), **Pro** (25,000 / 150, ₹199 — best value), **Enterprise** (50,000 / 200, ₹299), and **Custom** (negotiated).
- Billing runs through **Razorpay**; subscription lifecycle events are handled via webhook on the control plane.
- When a payment succeeds, `dgdine.in` **pushes** the new limits directly to that restaurant's backend, authenticated with an **HMAC signature**.
- The restaurant's backend enforces its own limits locally on every relevant request, rather than checking back with `dgdine.in` each time.

## Progressive Web App (PWA) Support

- The customer-facing menu is installable as a PWA, including manual install guidance for iOS Safari.

---

*See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system diagrams behind these flows, and [DEPLOYMENT.md](./DEPLOYMENT.md) for infrastructure and caching details.*