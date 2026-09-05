# DgDine — Deployment & Infrastructure

How DgDine gets a new restaurant's backend running on AWS, how it's fronted by Cloudflare's caching layer, and what it actually costs. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system design this implements.

## One Codebase, Many Deployments

Every restaurant's Lambda function runs the **exact same application code** — a single build stored once in an S3 bucket. What makes each restaurant's Lambda distinct isn't different code, it's different **environment variables**: its own database URL, restaurant name, and a per-restaurant secret used to verify signed requests from the control plane.

## What Gets Provisioned Per Restaurant

Each restaurant gets its own AWS CloudFormation **stack**, containing:

| Resource                    | Purpose                                                                                                           |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| IAM Execution Role          | Scoped to that restaurant's Lambda only                                                                           |
| Lambda Function             | Runs the shared code, 256MB memory, configured via environment variables                                          |
| API Gateway + Custom Domain | Public HTTPS endpoint, mapped to the shared `*.dgdine.in` ACM certificate                                         |
| Invoke Permissions          | Allow public (unauthenticated) invocation — access control is handled at the application layer, not the AWS layer |

## Cloudflare DNS Orchestration (the missing link CloudFormation can't provide)

CloudFormation can create the Lambda, API Gateway, and the API Gateway custom domain resource — but it cannot touch Cloudflare's DNS, since Cloudflare isn't an AWS service. This gap is bridged by the control plane's own deploy service, immediately after the CloudFormation stack completes:

1. Read the API Gateway's `RegionalDomainName` from the stack's Outputs (same place the deploy service already reads other stack outputs).
2. Call the Cloudflare DNS API to create (or update, on redeploy) a `CNAME` record: `<subdomain>.dgdine.in → <RegionalDomainName>`, with `proxied: true`.
3. `proxied: true` is what routes the restaurant's traffic through Cloudflare's CDN/cache — a `DNS only` record would bypass caching entirely.
4. Save `https://<subdomain>.dgdine.in` (not the raw AWS domain) as the menu's backend URL — this is what the frontend calls, what HMAC-signed subscription updates target, and what fixed a same-site cookie issue that previously broke login on iOS Safari (the frontend and backend now share the same registrable domain, `dgdine.in`, instead of being on entirely different domains).

**Credentials needed:** a Cloudflare API Token scoped to `Zone:DNS:Edit` for just the `dgdine.in` zone, plus the zone ID — both stored as environment variables on the control-plane Lambda, separate from the per-restaurant Lambda's own secrets.

**Idempotency:** the deploy service checks for an existing DNS record before creating a new one (a duplicate CNAME for the same name is rejected by Cloudflare), and updates it in place on redeploy rather than failing.

## Caching Setup

### API responses (Lambda, via Cloudflare Cache Rules)

1. **Origin sends `Cache-Control` per route** — cacheable `GET` routes (products, categories, config) set a short `s-maxage` (10–30s); order creation and any authenticated route explicitly set `no-store`.
2. **A Cloudflare Cache Rule** matches the zone's traffic and marks it "Eligible for cache," with **Edge TTL set to "Use cache-control header if present, bypass cache if not"** — this makes Cloudflare respect whatever TTL the origin sends, rather than overriding it.
3. **Purge-by-URL is called from the same code path that handles menu edits** — the moment an owner updates a product or category, the backend calls Cloudflare's Purge Cache API for that specific URL so customers see the update within seconds instead of waiting out the TTL.

**A production bug worth documenting, since it cost real debugging time:** the Cache Rule's **Browser TTL** setting is separate from Edge TTL, and controls a _different_ thing — it rewrites the `Cache-Control` header actually sent to the client's browser. It was initially set to **"Bypass cache,"** which caused Cloudflare to append `no-store` onto every outgoing response — visible as a self-contradictory header (`s-maxage=31104000, no-store` together) that took significant effort to trace, since it wasn't present in application code, R2 metadata, Transform Rules, or Workers — only visible on responses that had actually passed through Cloudflare. The fix was changing Browser TTL to **"Respect origin TTL."** Lesson: Browser TTL and Edge TTL are independent controls on the same Cache Rule, and it's easy to assume "Bypass cache" only affects Cloudflare's own cache when it actually affects the client-facing header too.

### Images (Cloudflare R2)

1. **Every upload gets a unique, timestamped key** (e.g. `menus/<menuId>/<timestamp>.ext`) rather than a fixed filename — so a given image URL's content never changes.
2. **Upload sets a long `CacheControl`** directly on the R2 object at upload time (`public, max-age=..., s-maxage=<up to 1 year>`).
3. **Update flow is upload-new → update DB reference → delete-old** (not delete-then-upload), and the R2 **key** (not just the resulting URL) is stored on the database document, so the old object can be cleanly deleted after the new one is confirmed live.
4. Because the URL itself changes on every update, **no purge logic is needed for images at all** — correctness comes from the URL changing, not from invalidating a cache.

### What was deliberately _not_ done

- **Cloudflare Cache Reserve** (a paid, R2-backed persistent cache add-on) was evaluated and declined — standard free edge caching is sufficient at DgDine's traffic volume; Cache Reserve is aimed at large media libraries with infrequent access patterns, not a typical menu-image catalog.
- **Client-side (service worker) caching was removed entirely** — every frontend fetch now uses `{cache: "no-store"}` at the browser level, making Cloudflare the single source of truth for caching rather than having two caching layers (browser SW + edge) that could disagree with each other.

## Deploy Logic & Idempotency (CloudFormation)

- **Create vs. update** — checks whether a stack already exists for that restaurant; issues an `UpdateStack` rather than creating a duplicate.
- **Stuck rollback recovery** — a stack stuck in `ROLLBACK_FAILED` is automatically deleted and recreated rather than requiring manual console intervention.
- **Duplicate-deploy protection** — an in-flight deploy for the same stack is reused instead of firing a second CloudFormation call.
- **Polling for completion** — since CloudFormation deploys are asynchronous, the service polls until the stack reaches a terminal state, then extracts outputs to save back onto the menu document.

## Cost Model (Production Numbers)

Assumptions: 256MB Lambda, ~300ms average execution time, ~10 total requests per order (1 order + ~9 browse/refresh reads), 80% cache hit rate on API responses (conservative), R2 images essentially fetched once per object per edge location rather than per customer. All figures at ₹83/$, with **no free-tier discounts applied** — this is the fully-billed marginal cost.

| Plan       | Orders/mo | Items | Total requests | Lambda MISSes (20%) | Lambda cost | R2 cost | **Total infra/restaurant/mo** | Listed price |
| ---------- | --------- | ----- | -------------- | ------------------- | ----------- | ------- | ----------------------------- | ------------ |
| Free       | 100       | 10    | 1,000          | 200                 | ~₹0.02      | ~₹0.001 | **~₹0.02**                    | ₹0           |
| Starter    | 5,000     | 100   | 50,000         | 10,000              | ~₹1.2       | ~₹0.004 | **~₹1.2**                     | ₹69          |
| Growth     | 15,000    | 100   | 150,000        | 30,000              | ~₹3.6       | ~₹0.01  | **~₹3.6**                     | ₹129         |
| Pro        | 25,000    | 150   | 250,000        | 50,000              | ~₹6.0       | ~₹0.01  | **~₹6.0**                     | ₹199         |
| Enterprise | 50,000    | 200   | 500,000        | 100,000             | ~₹12.0      | ~₹0.01  | **~₹12.0**                    | ₹299         |

**Cloudflare's CDN itself costs $0 regardless of scale** — pricing is per-domain (`dgdine.in` is one zone), not per-request or per-restaurant, so this holds whether DgDine has 10 restaurants or 100,000.

**What's not in this table, and matters more:** MongoDB Atlas runs as a fixed monthly cost independent of request volume — caching reduces read load on it, but it still needs to be sized for the platform's write volume (orders, staff actions) and divided across the paying restaurant base as a fixed overhead, not a per-plan marginal cost. This is currently the largest true cost driver in the stack, well above Lambda or R2 at any realistic restaurant count.

## Environments

- **Control plane (`dgdine.in`)** — Node/Express backend on Lambda; React/Vite frontend.
- **Data plane (per restaurant)** — one CloudFormation-managed Lambda + API Gateway per active restaurant, `ap-south-1`, fronted by a `*.dgdine.in` subdomain proxied through Cloudflare.
- **Menu frontend (`menu.dgdine.in`)** — a single static React app shared by all restaurants, dynamically routing to whichever restaurant's backend matches the `menuId` in the page's route.
- **Images (`images.dgdine.in`)** — Cloudflare R2 bucket behind a custom domain, cached at the edge.
- **Local printer bridge** — runs on hardware inside the restaurant's own premises, outside AWS and Cloudflare entirely.

## Regions & Runtime

- AWS region: `ap-south-1` (Mumbai).
- Lambda runtime: Node.js 20.x/22.x.
- Database: MongoDB, one logical database per restaurant on a shared cluster.

---

_See [ARCHITECTURE.md](./ARCHITECTURE.md) for system diagrams and [FEATURES.md](./FEATURES.md) for what each part of the platform actually does._
