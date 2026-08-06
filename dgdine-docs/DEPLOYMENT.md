# DgDine — Deployment & Infrastructure

How DgDine actually gets a new restaurant's backend running on AWS, and how the platform stays operable at scale. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system design this implements.

## One Codebase, Many Deployments

A key detail: every restaurant's Lambda function runs the **exact same application code** — a single build (`MenuServer.zip`) stored once in an S3 bucket. What makes each restaurant's Lambda distinct isn't different code, it's different **environment variables**: its own database URL, restaurant name, and a per-restaurant secret used to verify signed requests from the control plane.

This is the same pattern as a "golden image" in traditional infra — build once, configure per instance — applied to serverless functions instead of VMs.

## What Gets Provisioned Per Restaurant

Each restaurant gets its own AWS CloudFormation **stack**, containing:

| Resource | Purpose |
|---|---|
| IAM Execution Role | Scoped to that restaurant's Lambda only, with basic Lambda execution permissions |
| Lambda Function | Runs the shared `MenuServer.zip` code, 256MB memory, 300s timeout, configured entirely via environment variables |
| Lambda Function URL | A public HTTPS endpoint for that restaurant's backend — this is the URL customers' browsers call directly |
| Invoke Permissions | Allow public (unauthenticated) invocation of the function URL |

The function URL is intentionally public — access control isn't done at the AWS layer (`AuthType: NONE`), it's handled inside the application itself (session cookies for staff/admin routes, HMAC signature verification for control-plane requests, and no auth needed for public menu browsing).

## Per-Restaurant Environment Variables

Each stack is parameterized with values specific to that restaurant, including:

- Restaurant name and a dedicated **menu secret** (used to verify HMAC-signed requests arriving from `dgdine.in`, e.g. subscription limit updates)
- A MongoDB connection string — built from a shared connection URL with a **restaurant-specific database name** (`<restaurant-name>-<menuId>`), so each restaurant's data lives in its own database, isolated from every other restaurant even though the underlying cluster is shared
- Web push keys (VAPID) for order notifications
- Razorpay plan IDs (so the restaurant's own backend can validate/display plan info without calling back to the control plane)
- The control plane's own backend URL, so the restaurant Lambda knows where to reach `dgdine.in` if it ever needs to

## Deploy Logic & Idempotency

The control plane's deploy service handles the realities of CloudFormation being slow and occasionally messy:

- **Create vs. update** — it checks whether a stack already exists for that restaurant; if so, it issues an `UpdateStack` rather than trying to create a duplicate.
- **Stuck rollback recovery** — if a stack is stuck in `ROLLBACK_FAILED` (a bad previous deploy), it automatically deletes the broken stack and waits for full deletion before recreating it, rather than requiring manual AWS console intervention.
- **Duplicate-deploy protection** — if a deploy for the same stack is already in progress (e.g. a user double-clicking, or a race between requests), the in-flight promise is reused instead of firing a second CloudFormation call.
- **Polling for completion** — since CloudFormation deploys are asynchronous, the service polls `DescribeStacks` every few seconds until the stack reaches a terminal `_COMPLETE` or `_FAILED`/`ROLLBACK` state, then extracts the Lambda function URL from the stack's outputs to save back onto the menu document.

## Environments

- **Control plane (`dgdine.in`)** — Node/Express backend, itself deployed as a Lambda behind a function URL; React/Vite frontend deployable to any static host.
- **Data plane (per restaurant)** — one CloudFormation-managed Lambda per active restaurant, in `ap-south-1`.
- **Menu frontend (`menu.dgdine.in`)** — a single static React app shared by all restaurants; it's the *code* that's shared, not the backend — it dynamically points itself at whichever restaurant's function URL matches the `menuId` in the page's route.
- **Local printer bridge** — runs on hardware inside the restaurant's own premises, outside AWS entirely, connecting outbound only.

## Regions & Runtime

- AWS region: `ap-south-1` (Mumbai) — chosen for proximity to the primary user base.
- Lambda runtime: Node.js 20.x/22.x.
- Database: MongoDB, one logical database per restaurant on a shared cluster.

---

*See [ARCHITECTURE.md](./ARCHITECTURE.md) for system diagrams and [FEATURES.md](./FEATURES.md) for what each part of the platform actually does.*
