# Operations

Start with the service health checks, then join a room and verify that a sent message appears in history after reload. [Health checks](#monitoring-and-health-checks) · [Incidents](#incidents) · [Username cleanup](#runbook-resolving-duplicate-usernames)

## Monitoring and health checks

| Check | What it confirms |
| --- | --- |
| Web `GET /` | The app is serving pages. |
| API `GET /health` | The API started and can answer requests. The response includes the optional cache state. |
| Worker `GET /health` | The realtime service can answer requests. |
| Join a room and send a message | The web app, API session, ticket, and WebSocket work together. |
| Reload and read saved room events | A live event reached the API and was written to the database. |

After a deployment, use a test workspace and two separate browser profiles. Join the same room from both and send a chat message. Reload and check that it is still in history. If the test fails, start with the log for the first service that failed. [Troubleshooting](troubleshooting.md)

### `cache` on the API's `/health`

| State | Meaning |
| --- | --- |
| `disabled` | The API is using the repository for rate limits and usage timestamps. |
| `ready` | Redis is connected. |
| `unavailable` | Redis is configured but disconnected. Requests fall back to the repository while the client reconnects. |

If `unavailable` persists, check the Redis service and API logs for connection changes. During fallback, rate-limit counts can be split between the two stores. [Rate-limit details](security.md#where-the-counters-actually-live)

## Incidents

### Incident: a unique index on a pre-existing collection took down every request

The API failed at boot when it tried to create a unique index on workspace invite codes. Existing organizations had no code, and MongoDB treated the missing values as duplicates. Backfilling each existing organization with a unique code restored startup. New required unique fields on existing collections need a data migration before rollout.

### Near-miss: duplicate usernames blocked a new index

Old sign-ups could produce the same username for two users with matching email prefixes. When the API added a unique index, the build failed on those duplicates. The API logged the problem, kept a regular index for reads, and continued serving requests. Deduplicating the usernames and restarting allowed the unique index to build. [Username cleanup](#runbook-resolving-duplicate-usernames)

### Incident: stale presence after disconnect, and the whiteboard off-tab loss

Two independent browser sessions exposed two separate bugs. Cloudflare still listed a closing socket during the close handler, so its participant could remain visible. The handler now excludes that socket, and broadcasts skip failed sends. A hidden whiteboard also used to lose remote strokes because the canvas was unmounted. The canvas now stays mounted when another panel is open. [Realtime presence](realtime.md#roomdurableobject) · [Whiteboard rendering](frontend.md#the-whiteboard-had-to-stay-mounted-off-tab)

### Incident: durable events never persisted

Chat worked live but was missing after reload. The Worker had no `PERSISTENCE_WEBHOOK`, so it did not queue any API deliveries. After the URL was added, the ingest endpoint still rejected events because `PERSISTENCE_SECRET` and `INTERNAL_INGEST_SECRET` did not match. Setting the URL and matching the secrets restored saved history. [Missing history runbook](troubleshooting.md#room-events-chat-joins-activity-feed-never-show-up-even-though-the-room-connects-fine)

### Incident: the realtime container built but could not start

The Alpine image could install workerd, but the binary needed glibc and failed to start with `ENOENT`. The image moved to Debian slim. CI now starts Compose and checks HTTP responses, including the web app's proxy to the API. [Image requirements](containers-and-kubernetes.md#why-the-realtime-image-is-not-alpine)

### Incident: deploying from the wrong branch silently reverted production

A manual production deploy from an older branch restored an obsolete registration flow. Deploying the combined changes and testing registration from the production URL recovered it. Automated releases now come from successful CI runs on `main`. [Release workflow](../.github/workflows/release.yml)

### Other fixes

| Symptom | Cause and fix |
| --- | --- |
| Recently issued room tickets failed | The API and Worker had different `ROOM_TICKET_SECRET` values. Both were updated to the same value. |
| Hitting the login rate limit also blocked sign-up | Express rebased `request.path` to `/` inside each mounted limiter. Buckets now use `request.baseUrl` and a shared store. |
| The landing page loaded but sign-in was unavailable | Web API and realtime settings were missing at build time. The web app was rebuilt with the correct settings. |
| The deployed web app got `csrf_rejected` | The API trusted the local origin only. The public web origin was set as `WEB_ORIGIN`. |
| Every API route failed after an OIDC change | `OIDC_ISSUER` contained a proxy path. The API now uses its own origin. |
| Next.js built locally but failed on Vercel | Installs resolved different Next.js versions. The project pins Next.js and uses the lockfile. |
| The seeded OIDC client's callback stayed on localhost | The database set it on insert only. Startup now updates the client's callback from current configuration. |

## Runbook: resolving duplicate usernames

When startup reports that the username unique index could not be created, load `MONGODB_URI` from the target deployment's secret store and run the report first.

```bash
npm run dedupe:usernames --workspace=@threadline/api
```

After reviewing the proposed renames, apply the cleanup.

```bash
npm run dedupe:usernames --workspace=@threadline/api -- --apply
```

The oldest account keeps each username. Other accounts get a short suffix. Restart the API, then confirm the report shows `username_unique` as unique and zero duplicates. [Cleanup script](../apps/api/scripts/dedupe-usernames.ts)

## Room history performance

Older versions read the full room and activity history before trimming the result. The API now limits both reads in the repository. If either gets slow, check the requested page size and the room-event index. [History limits](api.md#reading-room-history)
