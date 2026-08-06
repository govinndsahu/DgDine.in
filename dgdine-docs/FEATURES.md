# DgDine — Features

A deep dive into each feature area and how it actually works under the hood. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system-level design this all sits on top of.

## Owner Onboarding & Menu Creation

- Restaurant owners sign up / sign in to `dgdine.in` via **Google OAuth 2.0** — no separate password to manage on the owner side.
- First-time signup creates a user document; the owner then fills a short form (restaurant name, contact number, owner name, logo) which creates a **menu document** with `status: inactive`.
- On first dashboard load, DgDine detects the inactive status and deploys a **dedicated Lambda function** for that restaurant via AWS CloudFormation, named from the restaurant name + menu ID. Once deployed, the function URL is stored on the menu document and status flips to `active` — this flag prevents ever deploying a duplicate stack for the same restaurant.
- The dashboard then shows a **QR code** generated client-side from the menu's ID, along with a downloadable printable card ("Scan & Order") the owner can place on physical tables.

## Digital Menu & Ordering (Customer-Facing)

- Customers scan the table QR code to open `menu.dgdine.in/<menuId>` — a dedicated React frontend, not part of the owner dashboard.
- The page fetches basic metadata (logo, name, backend function URL) from `dgdine.in`, then talks **directly** to that restaurant's own Lambda for everything else: menu items, categories, filtering by All/Veg/Non-veg, cart, and order placement.
- Menu items support **half/full pricing** (e.g. for dishes commonly sold in half portions) alongside a single fixed price, and are grouped by category with manual sort order.
- Placing an order opens a confirmation dialog: buyer name (optional) and table number (required). On submit, the restaurant's backend:
  1. Validates order data against a schema
  2. Optionally checks the request against a configured **geofence** (see below)
  3. Checks the current order count against the plan's monthly limit
  4. Saves the order and increments the count

## Order Management (Staff/Owner-Facing)

- Live orders are queryable separately from completed ones (`isDone: false` vs `isDone: true`), so staff see an active queue rather than a mixed list.
- Staff can mark a single order done, mark **all** orders done in bulk, delete an individual order, or clear a batch of orders by ID.
- Completed orders remain queryable as **order history**, with the ability to delete individual history entries.
- New orders trigger a **web push notification** to subscribed staff devices ("You have a new order"), so staff don't need to keep the dashboard open and refreshing.

## Kitchen Printing

- A separate, downloadable local application (not part of the web app) bridges orders to a physical thermal printer.
- It connects to the restaurant's database with a **read-only** connection string and Bluetooth device name, configured via a `.env` file during a guided 4-step setup in the dashboard (download → extract → configure → start).
- Instead of polling or receiving a webhook, it opens a **MongoDB change stream** on the orders collection — the moment an order is inserted, it formats and prints a ticket over Bluetooth (BLE).
- Built-in resilience: uncaught exceptions and unhandled promise rejections trigger an automatic restart rather than a silent crash, and it shuts down cleanly on SIGINT/SIGTERM.

## Staff & Admin Accounts (Per-Restaurant)

This is separate from the owner's Google OAuth login on `dgdine.in` — each restaurant's own backend has its own lightweight username/password auth system:

- The **first user registered** on a restaurant's backend is automatically assigned the admin role.
- Admins can register additional staff accounts, promote a user to staff, view all users, or remove one.
- Sessions are cookie-based (signed session ID → session document → user lookup) rather than JWT.
- Role-gated middleware (`isLoggedIn`, `isAdmin`, `isStaff`) protects sensitive routes like product/category management and configuration.

## Location Validation (Geofencing)

- Owners can optionally require that orders originate from within a set radius of the restaurant's physical location.
- Configuration stores a latitude/longitude/radius; when enabled, every order-creation request is checked against it before being accepted — a lightweight anti-abuse measure to stop orders being placed from outside the restaurant.
- This can be toggled on/off per restaurant at any time from the dashboard.

## Subscriptions & Billing

- Plans are tiered by **monthly order volume and menu-item count**: Free (100 orders / 10 items), Starter (3,000 / 50, ₹199), Growth (7,000 / 100, ₹499), Pro (15,000 / 150, ₹999), and Custom (negotiated).
- Billing runs through **Razorpay**; subscription lifecycle events (charged, cancelled, paused, resumed, pending, completed) are handled via webhook on the control plane.
- When a payment succeeds, `dgdine.in` doesn't wait for the restaurant's backend to ask — it **pushes** the new limits directly to that restaurant's Lambda function URL, authenticated with an **HMAC signature** so the receiving function can verify the request genuinely came from the control plane.
- The restaurant's backend enforces its own limits locally on every relevant request (order creation, product creation), rather than checking back with `dgdine.in` each time.

## Progressive Web App (PWA) Support

- The customer-facing menu is installable as a PWA, including manual install guidance for iOS Safari (which doesn't support the standard install prompt).

## App Version Tracking

- Each restaurant's backend tracks its own deployed version, exposed via a version endpoint — groundwork for detecting when a restaurant's Lambda is running stale code after a platform-wide update.

---

*See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system diagrams behind these flows, and [DEPLOYMENT.md](./DEPLOYMENT.md) for infrastructure details.*
