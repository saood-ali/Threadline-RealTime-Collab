# Deploying Threadline

Threadline uses three production runtimes by design.

| Component       | Target                     | Required configuration                                                                                                                                          | Optional                                                                  |
| --------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `apps/web`      | Vercel                     | `NEXT_PUBLIC_API_ORIGIN`, `NEXT_PUBLIC_REALTIME_ORIGIN`                                                                                                         | `NEXT_PUBLIC_SITE_URL` (canonical origin), `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_ORG`, `SENTRY_AUTH_TOKEN` (source maps) |
| `apps/api`      | Any always-on Node 22 host | `MONGODB_URI`, `OIDC_ISSUER`, `WEB_ORIGIN`, `OIDC_PRIVATE_JWK`, `ROOM_TICKET_SECRET`, `INTERNAL_INGEST_SECRET` | `AUTH_DELIVERY_WEBHOOK` + `AUTH_DELIVERY_SECRET` (both, or neither — without them no mail is sent, which affects only the mailed reset link; account recovery runs on recovery codes), `SENTRY_DSN`, `TURN_KEY_ID`, `TURN_KEY_API_TOKEN`, `REDIS_URL` + `REDIS_KEY_PREFIX`                         |
| `apps/realtime` | Cloudflare Workers         | `ROOM_TICKET_SECRET`, `PERSISTENCE_WEBHOOK=<api>/v1/internal/room-events`, `PERSISTENCE_SECRET`                                                                 | —                                                                         |

Every "Optional" variable above is additive only — omitting all of them leaves Sentry inert (both SDKs no-op without a DSN) and never fails a build or a boot. See [`security.md`](security.md#error-monitoring-sentry) for exactly what each does and doesn't capture.

`REDIS_URL` deserves one paragraph of its own because it is the only optional variable that changes where data lives. Set, the API counts rate-limit windows and collapses `lastUsedAt` writes in Redis instead of MongoDB ([ADR-0009](decisions/0009-redis-for-ephemeral-counters.md)); unset, unreachable, or slow, all of that goes to MongoDB and the service behaves exactly as it did before. It is never fatal — the API boots without waiting on the connection, serves from MongoDB until Redis answers, and starts using it the moment it does, with no restart. Three things worth checking before pointing production at an instance:

- **Region.** Redis has to be near the API. A cross-region instance makes every cached call slower than the MongoDB call it replaces, which inverts the entire benefit. Measure from the deployed service, not from a laptop.
- **Connection count.** `apps/api` on a serverless platform holds one connection per warm instance. An instance with a low `maxclients` will start rejecting connections under exactly the concurrency that made caching attractive — at which point every call falls back to MongoDB, correctly but with a wasted round trip first. On serverless, prefer a Redis with a generous client limit, or an HTTP-based one.
- **Whether it is shared.** `maxmemory-policy allkeys-lru` evicts across the whole keyspace, so another application's traffic can evict Threadline's rate-limit counters. `REDIS_KEY_PREFIX` (default `threadline:`) keeps the keys attributable but does not partition the memory budget. See [`security.md`](security.md#where-the-counters-actually-live) for what eviction costs.

For Docker Compose and Kubernetes—including one or more clusters—see [`containers-and-kubernetes.md`](containers-and-kubernetes.md). Kubernetes self-hosts only the stateless web/API plane; Cloudflare remains the production owner of room Durable Objects.

## Table of contents

- [Live reference deployment](#live-reference-deployment)
- [Production checklist](#production-checklist)
- [Zero-cost public preview](#zero-cost-public-preview)

## Live reference deployment

The live deployment follows the [zero-cost public preview setup](#zero-cost-public-preview).

| Component       | Host               | Live URL                                                                                       |
| --------------- | ------------------ | ---------------------------------------------------------------------------------------------- |
| `apps/web`      | Vercel             | [`threadline-real-time-collab.vercel.app`](https://threadline-real-time-collab.vercel.app)         |
| `apps/api`      | Render             | [`threadline-api-iess.onrender.com`](https://threadline-api-iess.onrender.com)                      |
| `apps/realtime` | Cloudflare Workers | [`threadline-realtime.saoodali.workers.dev`](https://threadline-realtime.saoodali.workers.dev)    |
| Database        | MongoDB Atlas      | `threadline` database, configured through the API's `MONGODB_URI`                                 |

### Redeploy the live services

Keep the deployment env files outside the checkout with owner-only permissions. The local development files are `apps/api/.env`, `apps/web/.env.local`, and `apps/realtime/.dev.vars`.

1. **Render.** Import `~/.threadline-api-secrets.env` under **Environment**. It contains the Atlas connection string, signing key, shared secrets, and production origins. Deploy the Docker service from the repository root with `apps/api/Dockerfile` and use `/health` for the health check.
2. **Cloudflare.** The public `PERSISTENCE_WEBHOOK` is in `apps/realtime/wrangler.toml`. Keep the two matching secrets in `~/.threadline-worker.env` and run the command below from the repository root.
3. **Vercel.** Import `~/.threadline-vercel.env` into the **Production** environment. Set the root directory to `apps/web` and override the install command with `npm ci --include=dev --workspace=@threadline/web --include-workspace-root`. Including the workspace root makes Husky available to the root `prepare` script.

```bash
npm run deploy --workspace=@threadline/realtime -- --secrets-file "$HOME/.threadline-worker.env"
```

Check [the API through Vercel](https://threadline-real-time-collab.vercel.app/api/identity/health) and [the Worker health endpoint](https://threadline-realtime.saoodali.workers.dev/health) after redeploying. To check room tickets and persistence, join the same room from two browser sessions, send a message, then reopen the room and confirm the message is still in history.

The Worker exposes `/health` for deployment checks. The web app uses signed room tickets to connect to rooms. [Trust boundaries](../ARCHITECTURE.md#trust-boundaries)

## Production checklist

```mermaid
flowchart TD
    A["1. Provision MongoDB Atlas<br/>set MONGODB_URI"] --> B["2. Generate OIDC signing JWK once<br/>set OIDC_ISSUER, COOKIE_SECURE=true"]
    B --> C["3. Deploy apps/realtime<br/>include both Worker secrets"]
    C --> D["4. Deploy apps/web<br/>set both public origins"]
    D --> E["5. Configure a TURN key<br/>for restrictive networks"]
    B --> F["6. Configure AUTH_DELIVERY_WEBHOOK<br/>+ AUTH_DELIVERY_SECRET"]
    C -.->|"ROOM_TICKET_SECRET must match<br/>apps/api's value exactly"| B
    C -.->|"PERSISTENCE_SECRET must match<br/>apps/api's INTERNAL_INGEST_SECRET"| B
    D --> G["7. Confirm the seeded OIDC client's<br/>redirect URI matches the real WEB_ORIGIN"]
    G --> H["8. npm run format:check && lint &&<br/>typecheck && test && build"]

    style C fill:#2b2140,stroke:#8a63ff,color:#fff
```

The dotted arrows show the values shared between the API host and Cloudflare. A mismatch can prevent room joins or event persistence after a successful deployment. [Operational incidents](operations.md#incidents)

1. Provision MongoDB Atlas with a dedicated least-privilege application user and set `MONGODB_URI`.
2. Generate an RSA signing JWK exactly once with `npm run generate:oidc-key --workspace=@threadline/api`, store its JSON as `OIDC_PRIVATE_JWK`, then deploy the Express container behind HTTPS. Set `OIDC_ISSUER` to its public canonical URL and `COOKIE_SECURE=true`.
3. Deploy the Durable Object service with `npm run deploy --workspace=@threadline/realtime`. For an initial deployment, pass both required Worker secrets with `-- --secrets-file /path/to/private-worker.env`.
4. Configure Vercel with the HTTPS API and Worker origins. Set `NEXT_PUBLIC_API_ORIGIN=/api/identity` to keep browser API requests on the frontend origin.
5. Create a Cloudflare Realtime TURN key and set its ID and API token on `apps/api` as `TURN_KEY_ID` and `TURN_KEY_API_TOKEN`. The authenticated room-ticket response generates 24-hour credentials for each room join and passes only those short-lived credentials to `PeerMesh`; the permanent API token never reaches the browser. Port 53 candidates are removed because browsers block them. If TURN is temporarily unavailable, joining falls back to direct STUN-assisted connectivity instead of failing the room ticket.
6. Configure `AUTH_DELIVERY_WEBHOOK` and `AUTH_DELIVERY_SECRET` to a transactional-email worker. It receives the recipient and one-time action URL for a password reset. **The API does not fail fast when this is missing** — it only refuses to boot when the webhook is set without its secret. With neither set, `POST /v1/auth/password-reset/request` still answers `202` (it has to, or it would leak whether an account exists) and the token expires undelivered — so the mailed *link* silently does nothing. Account recovery itself is unaffected: it runs on [recovery codes](security.md#recovery-codes) issued at registration, which need no mail at all. Configure these two only if you want the emailed path in addition. There is no email-verification flow to configure; it was removed for exactly this reason — see [`api.md`](api.md#email-delivery).
7. `users.username` carries a unique index that `MongoRepository.connect` builds at boot. Against a database that
   already holds duplicate usernames it cannot build, and **that is deliberately not fatal** — it logs the offending
   names and continues, because failing the boot here would repeat
   [the incident](operations.md#incident-a-unique-index-on-a-pre-existing-collection-took-down-every-request) that took
   every request down once already. If you see that log line, follow
   [the dedupe runbook](operations.md#runbook-resolving-duplicate-usernames); until you do, uniqueness is best-effort
   rather than atomic.
8. The initial `threadline-web` OIDC redirect is seeded as `<WEB_ORIGIN>/oidc/callback`; add additional first-party clients directly to `oauth_clients`. Exact matching is enforced.
9. Run the same checks as CI: `npm run format:check && npm run lint && npm run typecheck && npm test && npm run build`.

Use sibling HTTPS domains for `WEB_ORIGIN` and the API (for example, `app.example.com` and `id.example.com`) so the HttpOnly browser session cookie remains same-site. Never put MongoDB, OIDC, room-ticket, email-delivery, or TURN credentials in `NEXT_PUBLIC_*` environment variables.

## Zero-cost public preview

You can publish Threadline without buying a domain by using provider URLs. This is suitable for a portfolio release or early testers, with free-tier limits and possible cold starts.

| Component | Free host                      | Example URL                                 |
| --------- | ------------------------------ | ------------------------------------------- |
| Web       | Vercel Hobby                   | `threadline-web.vercel.app`                 |
| API       | Render Free Docker Web Service | `threadline-api.onrender.com`               |
| Database  | MongoDB Atlas Free cluster     | persistent Atlas connection                 |
| Realtime  | Cloudflare Workers Free        | `threadline-realtime.<account>.workers.dev` |

```mermaid
graph TB
    Browser -->|"HTTPS, cookie first-party<br/>to *.vercel.app"| Web["Vercel Hobby<br/>threadline-web.vercel.app"]
    Web -->|"/api/identity/* rewrite<br/>(server-side, browser never<br/>sees Render's origin)"| API["Render Free<br/>threadline-api.onrender.com<br/>sleeps after 15min idle"]
    Browser -->|"WebSocket, signed ticket<br/>(cross-origin — no cookie needed)"| RT["Cloudflare Workers Free<br/>threadline-realtime.*.workers.dev"]
    API --> Atlas[("MongoDB Atlas Free")]
    RT -.->|"ingest webhook"| API

    style Web fill:#0e1a12,stroke:#52e0a2,color:#fff
    style API fill:#1c2b3a,stroke:#5ca4ff,color:#fff
    style RT fill:#2b2140,stroke:#8a63ff,color:#fff
```

There is deliberately no Redis in that diagram: `REDIS_URL` is optional, and the zero-cost path leaves it unset so rate limits and session bookkeeping run on Atlas. Adding one is a later, separate decision — see the three checks above and [ADR-0009](decisions/0009-redis-for-ephemeral-counters.md).

Four different providers, zero shared infrastructure, and the browser only ever sees two origins directly (`Web`, over HTTPS, and `RT`, over WebSocket — which doesn't carry the session cookie at all, only its own signed ticket). `API` is only ever reached server-side, through the rewrite — which is the entire reason the rewrite exists: without it, a session cookie set by Render would not be sent back on a request to a `*.vercel.app` page, because they're different sites.

### Keep browser authentication same-origin

Free-provider hostnames do not share a cookie site. The web app includes a Vercel rewrite at `/api/identity/*` so its session cookie is first-party to the Vercel URL. Configure the Vercel project with:

```text
THREADLINE_API_ORIGIN=https://threadline-api.onrender.com
NEXT_PUBLIC_API_ORIGIN=/api/identity
NEXT_PUBLIC_REALTIME_ORIGIN=https://threadline-realtime.<account>.workers.dev
# Optional — canonical origin for SEO metadata. Defaults to the production
# host, so set it on preview deployments to stop them claiming production's URL:
# NEXT_PUBLIC_SITE_URL=https://threadline-web.vercel.app
# Optional — error/performance monitoring, inert without it:
# NEXT_PUBLIC_SENTRY_DSN=https://<key>@o<org-id>.ingest.us.sentry.io/<project-id>
```

Set the API configuration to:

```text
NODE_ENV=production
WEB_ORIGIN=https://threadline-web.vercel.app
OIDC_ISSUER=https://threadline-api.onrender.com
COOKIE_SECURE=true
MONGODB_URI=<Atlas connection string>
ROOM_TICKET_SECRET=<long random value>
INTERNAL_INGEST_SECRET=<different long random value>
OIDC_PRIVATE_JWK=<output from generate:oidc-key>
AUTH_DELIVERY_WEBHOOK=<email delivery endpoint>
AUTH_DELIVERY_SECRET=<long random value>
# Optional — error/performance monitoring, inert without it:
# SENTRY_DSN=https://<key>@o<org-id>.ingest.us.sentry.io/<project-id>
```

`OIDC_ISSUER` (and `WEB_ORIGIN`) must be a bare origin — no path, no trailing slash. `index.ts`'s `parseOrigin()` enforces this by round-tripping the value through `new URL(value).origin` and rejecting anything that doesn't match exactly; a value like `https://host/api/identity` throws at boot and takes down every request (`FUNCTION_INVOCATION_FAILED` on Vercel), not just OIDC routes. `OIDC_ISSUER` identifies the API itself (it ends up in signed ticket and token `iss` claims) — it is not the browser-facing URL the OIDC flow is reachable at, so it does not need to encode the same-origin rewrite path.

Do not expose `THREADLINE_API_ORIGIN` to the browser. The rewrite relays browser traffic to Render while retaining the Vercel session-cookie origin.

### Render API deployment

Create a free **Web Service** from the repository, select Docker, leave the repository root as the build context, and use `apps/api/Dockerfile` as the Dockerfile path. Add the API variables above. The API has no local persistent state; Atlas retains user and room data when Render restarts. A free Render Web Service sleeps after 15 minutes of inactivity, so its first request after idle can take about a minute.

### Cloudflare realtime configuration

Set `PERSISTENCE_WEBHOOK` to `https://threadline-api.onrender.com/v1/internal/room-events`. Set the Worker `ROOM_TICKET_SECRET` to the API's `ROOM_TICKET_SECRET`, and Worker `PERSISTENCE_SECRET` to the API's `INTERNAL_INGEST_SECRET`.
