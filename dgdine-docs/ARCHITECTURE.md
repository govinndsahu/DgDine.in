# DgDine — System Architecture

> This document describes how DgDine is designed and why — without exposing the underlying source code. DgDine is a multi-tenant SaaS for QR-code digital menus and ordering, built as **two isolated planes** per restaurant, fronted by a **shared caching layer**.

## 1. Design Philosophy: Control Plane vs. Data Plane

The core architectural decision in DgDine is **per-restaurant backend isolation**.

Instead of one shared multi-tenant API serving every restaurant's menu and order data, each restaurant that signs up gets its **own dedicated AWS Lambda function** — its own compute, deployed independently, serving only that restaurant's traffic.

| | **Control Plane** (`dgdine.in`) | **Data Plane** (per-restaurant Lambda) |
|---|---|---|
| Responsibility | Owner accounts, menu provisioning, billing | Menu items, orders, staff, analytics |
| Shared across restaurants? | Yes — one backend | No — one Lambda per restaurant |
| Talks to customers? | No | Yes — this is what `menu.dgdine.in` calls |
| Talks to each other? | Pushes limit updates via signed request | Never talks to other restaurants' Lambdas |

**Why this matters:**
- **Blast radius isolation** — a bug, crash, or spike in one restaurant's Lambda cannot affect another restaurant's ordering flow.
- **Independent scaling** — a busy restaurant's traffic doesn't compete with anyone else's; Lambda scales each function independently.
- **Simple per-tenant limits** — plan limits (order count, menu items) are enforced locally in that restaurant's own function, no shared rate-limiter or cross-tenant lookup needed.
- **Trade-off** — more moving infrastructure (one CloudFormation stack per restaurant) than a typical shared-backend SaaS. This is a deliberate cost accepted for isolation.

## 2. High-Level System Diagram

```mermaid
flowchart TB
    Owner["Restaurant Owner<br/>(browser)"]
    Customer["Customer<br/>(browser, scans QR)"]

    subgraph CF["Cloudflare — shared caching/edge layer"]
        CDN["CDN Cache<br/>(API responses + images)"]
    end

    subgraph ControlPlane["Control Plane — dgdine.in"]
        OwnerAPI["Owner API<br/>(Node/Express on Lambda)"]
        OwnerDB[("MongoDB<br/>users, menus, subscriptions")]
        Razorpay["Razorpay<br/>(billing)"]
    end

    subgraph DataPlane["Data Plane — one per restaurant"]
        MenuLambda["Restaurant Lambda<br/>(products, orders, staff)"]
        MenuDB[("MongoDB<br/>this restaurant's data")]
        R2[("Cloudflare R2<br/>product images")]
    end

    subgraph LocalBridge["Restaurant's local network"]
        PrinterServer["Printer Server<br/>(local Node.js app)"]
        Printer["Bluetooth Thermal Printer"]
    end

    Owner -->|"Google OAuth, create menu, manage billing"| OwnerAPI
    OwnerAPI --> OwnerDB
    OwnerAPI -->|"deploy via CloudFormation"| MenuLambda
    OwnerAPI -->|"HMAC-signed request:<br/>update plan limits"| MenuLambda
    Razorpay -->|webhook| OwnerAPI

    Customer -->|"scan QR → menu.dgdine.in/:menuId"| MenuFrontend["Menu Frontend<br/>(React)"]
    MenuFrontend -->|"fetch logo, name, function URL"| CDN
    CDN -->|"MISS"| OwnerAPI
    MenuFrontend -->|"products, cart, place order"| CDN
    CDN -->|"MISS"| MenuLambda
    MenuFrontend -->|"product images"| CDN
    CDN -->|"MISS"| R2
    MenuLambda --> MenuDB
    MenuLambda -->|"purge on write"| CDN

    MenuDB -.->|"change stream<br/>(read-only connection)"| PrinterServer
    PrinterServer -->|"print via BLE"| Printer
```

## 3. Restaurant Onboarding Flow

```mermaid
sequenceDiagram
    participant O as Owner
    participant CP as Control Plane (dgdine.in)
    participant AWS as AWS API Gateway + CloudFormation
    participant CF as Cloudflare (DNS + CDN)
    participant DP as Data Plane (restaurant Lambda)

    O->>CP: Sign up / sign in (Google OAuth 2.0)
    CP->>CP: Create user document
    O->>CP: Submit menu form (name, contact, restaurant name, logo)
    CP->>CP: Create menu document, status = "inactive"
    CP-->>O: Redirect to dashboard
    O->>CP: Dashboard loads
    CP->>CP: Check menu.status
    alt status is inactive (first time)
        CP->>AWS: Deploy stack "<menuName>-<menuId>"<br/>(Lambda + API Gateway + custom domain)
        AWS-->>CP: Regional API Gateway domain
        CP->>CF: Create CNAME: <subdomain>.dgdine.in -> API Gateway domain<br/>(proxied = true)
        CF-->>CP: DNS record live
        CP->>CP: Save https://<subdomain>.dgdine.in on menu doc,<br/>set status = "active"
    end
    CP-->>O: Show QR code (generated client-side from menu._id)
```

Once `active`, the dashboard never re-triggers a deploy for that menu — the status flag is the guard against duplicate Lambda functions. Routing the restaurant's backend through its own `*.dgdine.in` subdomain (rather than the raw AWS-issued domain) is also what makes the CDN caching layer below apply automatically, and what fixed a same-site cookie issue that previously broke login on iOS Safari.

## 4. Customer Ordering Flow (with Caching)

```mermaid
sequenceDiagram
    participant C as Customer
    participant MF as Menu Frontend (React)
    participant CF as Cloudflare CDN
    participant DP as Restaurant Lambda
    participant R2 as Cloudflare R2
    participant DB as Restaurant's MongoDB

    C->>MF: Scan QR → open menu.dgdine.in/:menuId
    MF->>CF: GET /products, /categories, /config
    alt Cache HIT
        CF-->>MF: Cached response (no Lambda call)
    else Cache MISS
        CF->>DP: Forward request
        DP->>DB: Query
        DP-->>CF: Response (Cache-Control: s-maxage=...)
        CF-->>MF: Response, now cached
    end
    MF->>CF: GET product images
    alt Cache HIT
        CF-->>MF: Cached image (no R2 call)
    else Cache MISS
        CF->>R2: Fetch object
        R2-->>CF: Image (long Cache-Control)
        CF-->>MF: Image, now cached
    end
    C->>MF: Add items to cart, tap "Place Order"
    MF->>DP: Create order (never cached — write request)
    DP->>DP: Validate restaurant location (if geofencing enabled)
    DP->>DP: Check order count vs. plan limit
    DP->>DB: Save order, increment order count
    DP-->>MF: Order confirmed
```

Everything after the initial metadata fetch happens **directly between the customer's browser and that restaurant's own Lambda or Cloudflare's cache of it** — dgdine.in's control-plane backend is not involved in placing an order. Order creation (`POST`) is never cached, by design — only `GET` routes serving menu/product/category data are cache-eligible.

## 5. Kitchen Printing Flow

Printing is deliberately decoupled from the ordering API — there's no webhook or push from the Lambda to the printer. Instead:

```mermaid
flowchart LR
    DB[("Restaurant's MongoDB<br/>orders collection")]
    PS["Printer Server<br/>(local Node.js app)"]
    BT["Bluetooth Thermal Printer"]

    DB -.->|"change stream<br/>(read-only DB user)"| PS
    PS -->|"format ticket"| PS
    PS -->|"print via BLE"| BT
```

- The owner downloads a small Node.js "printer server" package and runs it on a local machine via `startPrinter.bat`.
- It's configured with a **read-only** MongoDB connection string and the printer's Bluetooth device name.
- It opens a **MongoDB change stream** on the orders collection — as soon as a new order is inserted, it fires, formats a ticket, and sends it to the thermal printer over Bluetooth.
- The server includes crash-recovery (auto-restart on uncaught exceptions) and a graceful shutdown handler.

## 6. Subscription & Billing Flow

```mermaid
sequenceDiagram
    participant O as Owner
    participant CP as Control Plane (dgdine.in)
    participant RP as Razorpay
    participant DP as Restaurant Lambda

    O->>CP: Choose a plan, checkout
    CP->>RP: Create subscription
    RP-->>O: Payment
    RP->>CP: Webhook (payment success)
    CP->>CP: Update subscription status on menu doc
    CP->>DP: HMAC-signed request to menu's function URL<br/>(update order/item limits)
    DP->>DP: Verify HMAC signature
    DP-->>CP: Limits updated
```

Rather than the restaurant Lambda calling back to `dgdine.in` to check its own plan, the control plane **pushes** the new limits out directly to that restaurant's function URL the moment a payment succeeds. The request is signed with HMAC so the receiving Lambda can verify it genuinely came from the control plane and reject anything else — no shared API key to leak or rotate.

## 7. Caching Layer (Cloudflare)

Caching was added after launch once real usage patterns showed that read traffic (menu browsing, page refreshes) vastly outweighs write traffic (actual order placement) — see [DEPLOYMENT.md](./DEPLOYMENT.md) for the full cost story and how a single misconfigured setting caused a long-running header bug during rollout.

**Two independent caching surfaces, same platform (Cloudflare), same account — genuinely $0 to operate at DgDine's scale:**

| Surface | What's cached | TTL strategy | Freshness mechanism |
|---|---|---|---|
| **API responses** (products, categories, config) | `GET` routes only, never `POST`/order creation | Short `s-maxage` (10–30s) via `Cache-Control` header, Cache Rule set to "respect origin header" | Purge-by-URL called immediately after any menu edit |
| **Product images** (R2) | All images | Long `Cache-Control` (up to 1 year), unique upload key per image | Never goes stale by design — a new upload gets a new key, so the old cached copy is simply never requested again |

**Key design choices:**
- **Images use immutable, uniquely-keyed URLs** rather than a fixed filename — this means image caching needs no purge logic at all; correctness comes from the URL changing, not from actively invalidating a cache.
- **API responses use short TTL + active purge** instead, since menu data (unlike images) is read from a stable, predictable URL that the frontend expects to keep working — purging is triggered by the same code path that handles product/category edits.
- **Order creation and any authenticated/session route are never cache-eligible** — write operations and personalized responses are excluded at the Cache Rule level, not just by convention.
- **Standard Cloudflare CDN caching (Free plan) was sufficient** — the paid Cache Reserve add-on was evaluated and found unnecessary at this traffic volume.

## 8. Plan Tiers

| Plan | Orders/month | Menu items | Price |
|---|---|---|---|
| Free | 100 | 10 | ₹0 (forever) |
| Starter | 5,000 | 100 | ₹69/mo |
| Growth ⭐ Most Popular | 15,000 | 100 | ₹129/mo |
| Pro 🏅 Best Value | 25,000 | 150 | ₹199/mo |
| Enterprise | 50,000 | 200 | ₹299/mo |
| Custom | As per requirements | As per requirements | Custom pricing |

All tiers include instant order printing and location validation; Growth and above add priority support. Pricing was revised downward from an earlier draft once production caching data confirmed marginal infrastructure cost per restaurant is negligible even at the top tier — see [DEPLOYMENT.md](./DEPLOYMENT.md) for the cost breakdown behind this.

## 9. Security Notes

- **Isolation by design** — no restaurant's Lambda can read or write another restaurant's data; there's no shared database or shared compute between tenants.
- **HMAC-signed control-plane → data-plane calls** — the only trusted write path from `dgdine.in` into a restaurant's backend is signature-verified, not a shared secret.
- **Read-only printer bridge** — the local printer software can only observe orders, never modify them.
- **Optional geofencing** — restaurant owners can require orders to originate from within a set radius of the restaurant's physical location.
- **Write operations are never cached** — Cloudflare's cache eligibility is scoped to `GET` routes only, so a cached response can never serve stale or cross-customer order data.

---

*See [FEATURES.md](./FEATURES.md) for a feature-by-feature breakdown and [DEPLOYMENT.md](./DEPLOYMENT.md) for infrastructure, caching, and cost details.*