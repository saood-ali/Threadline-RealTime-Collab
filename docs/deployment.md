# Deployment

Deploy the web app, API, and realtime Worker separately. The Worker calls the API over HTTPS to save room events in MongoDB.

[Live services](#live-reference-deployment) · [Production setup](#production-checklist) · [Browser API proxy](#keep-browser-authentication-same-origin)

## Live reference deployment

| Service | Host | URL |
| --- | --- | --- |
| Web | Vercel | [Live app](https://threadline-real-time-collab.vercel.app) |
| API | Render with MongoDB Atlas | [API docs](https://threadline-api-iess.onrender.com/api-docs) |
| Realtime | Cloudflare Workers | [Worker health](https://threadline-realtime.saoodali.workers.dev/health) |

### Redeploy the live services

Keep production environment files outside the checkout. Import the API settings on Render and deploy from the repository root with `apps/api/Dockerfile`. Use `/health` for the API health check.

On Vercel, use `apps/web` as the project root. Set the install command to `npm ci --include=dev --workspace=@threadline/web --include-workspace-root` so the root prepare script can find Husky. Import the web settings before rebuilding.

The Worker's webhook URL is in [wrangler.toml](../apps/realtime/wrangler.toml). Deploy from the repository root with both shared secrets in a private file.

```bash
npm run deploy --workspace=@threadline/realtime -- --secrets-file /path/to/private-worker.env
```

After redeploying, check the [API proxy](https://threadline-real-time-collab.vercel.app/api/identity/health) and [Worker health](https://threadline-realtime.saoodali.workers.dev/health). Then join the same room from two browser profiles, send a message, and reload to verify history. [Health checks and incidents](operations.md)

## Production checklist

1. Provision MongoDB and set `MONGODB_URI` on the API. If startup logs report duplicate usernames, use the [cleanup runbook](operations.md#runbook-resolving-duplicate-usernames).
2. Generate the OIDC signing key with `npm run generate:oidc-key --workspace=@threadline/api`. Store the JSON as `OIDC_PRIVATE_JWK` and use the same key across API replicas and restarts.
3. Set `NODE_ENV=production`. Use HTTPS origins for `OIDC_ISSUER` and `WEB_ORIGIN`. The API seeds its first-party client's redirect URI from `WEB_ORIGIN`.
4. Set two different secrets of at least 32 characters. Match the API's `ROOM_TICKET_SECRET` on the Worker. Match the API's `INTERNAL_INGEST_SECRET` to the Worker's `PERSISTENCE_SECRET`.
5. Set the Worker's `PERSISTENCE_WEBHOOK` to `https://<api-host>/v1/internal/room-events`. Configure the web API proxy and Worker URL at build time.
6. Run `npm run check` before deploying and try the full room flow after deploying.

## Keep browser authentication same-origin

Use a relative API URL in the browser. Next.js forwards `/api/identity/*` to the API behind the scenes, so the session cookie stays on the web app's origin. This works when the frontend and backend use different provider domains.

Set these on the web project before building.

```text
THREADLINE_API_ORIGIN=https://threadline-api.onrender.com
NEXT_PUBLIC_API_ORIGIN=/api/identity
NEXT_PUBLIC_REALTIME_ORIGIN=https://threadline-realtime.<account>.workers.dev
NEXT_PUBLIC_SITE_URL=https://threadline-web.vercel.app
```

Set `WEB_ORIGIN` on the API to the web URL and `OIDC_ISSUER` to the API URL. Use origins without paths. Keep credentials out of `NEXT_PUBLIC_*`. [Secrets inventory](security.md#secrets-inventory)

## Optional services

| Feature | Settings |
| --- | --- |
| WebRTC relay | On the API, set `TURN_KEY_ID` and `TURN_KEY_API_TOKEN`. The room ticket response includes temporary relay credentials when the provider is available. [Call limits](realtime.md#known-limitations) |
| Emailed password reset | Set `AUTH_DELIVERY_WEBHOOK` and `AUTH_DELIVERY_SECRET` together. Recovery codes work with either setup. [Email delivery](api.md#email-delivery) |
| Redis | Set `REDIS_URL` and optionally `REDIS_KEY_PREFIX`. Keep Redis near the API and plan for enough memory and connections. MongoDB handles the same calls during fallback. [Rate-limit trade-offs](security.md#where-the-counters-actually-live) |
| Sentry | Set `SENTRY_DSN` on the API and `NEXT_PUBLIC_SENTRY_DSN` on the web app as needed. Web builds can upload source maps with `SENTRY_ORG` and `SENTRY_AUTH_TOKEN`. [Monitoring](security.md#error-monitoring-sentry) |

## Public preview

Provider URLs let you publish a portfolio preview without a custom domain. The reference uses Vercel, Render, MongoDB Atlas, and Cloudflare Workers. Plan for provider usage limits and possible cold starts. For local Compose or self-hosted web and API services, see [Docker and Kubernetes](containers-and-kubernetes.md).
