# Troubleshooting

Start with `npm run doctor` for local issues. It checks tools, environment files, and ports. For a deployment, check the [service health endpoints](operations.md#monitoring-and-health-checks) and read the logs for the service that failed.

## Sign-in and startup

| Symptom | What to check |
| --- | --- |
| `csrf_rejected` or “This browser request did not originate from Threadline” | Match `WEB_ORIGIN` to the actual browser URL, including scheme and port. Add other trusted origins to `ADDITIONAL_WEB_ORIGINS`. |
| API fails on every route, including `/health` | Read the startup logs for the rejected setting. `OIDC_ISSUER` and `WEB_ORIGIN` take full origins without paths or trailing slashes. [Boot checks](security.md#boot-time-validation) |
| “Threadline API is not configured” or “Realtime is not configured” | Check `NEXT_PUBLIC_API_ORIGIN` and `NEXT_PUBLIC_REALTIME_ORIGIN`. Deployed web apps need these at build time, so rebuild after changing them. `npm run dev` supplies both for the local stack. [Deployment](deployment.md#keep-browser-authentication-same-origin) |
| “Session unavailable” or “Connection required” | Check `/v1/auth/me`. A `401` means you need to sign in again. A local API restart clears in-memory sessions. |
| The workspace is missing from the URL | The app can restore the last workspace from browser storage. If it shows the wrong workspace, check that the account is still a member. [Workspace selection](frontend.md#shell-composition) |

## Local data (users, rooms, sessions) disappears after editing API code

`npm run dev` uses in-memory storage. Saving API code restarts the process and clears its data. For data that survives a restart, use `npm run docker:up` or set `MONGODB_URI` and start the API with `npm run dev:api`. [Docker Compose](containers-and-kubernetes.md#docker-compose)

## Room events (chat, joins, activity feed) never show up, even though the room connects fine

1. Send a chat message, wait briefly, and reload. Check saved history before joining again. The API creates `room.created` directly, so that entry alone does not confirm Worker delivery.
2. Make sure `PERSISTENCE_WEBHOOK` points to the API's `/v1/internal/room-events` route. The Worker needs that URL and `PERSISTENCE_SECRET` to queue events.
3. Check that the Worker value of `PERSISTENCE_SECRET` matches the API's `INTERNAL_INGEST_SECRET`. The Worker logs and drops rejected deliveries.
4. For local development, check the Worker terminal for request failures. If the API is reachable on the host but the Worker cannot reach the loopback address, try swapping `127.0.0.1` and `localhost` in the local webhook URL.

[Event delivery](realtime.md#persistence-and-retries) · [Missing webhook incident](operations.md#incident-durable-events-never-persisted)

## Calls and multiple accounts

- **The live room never connects.** Check the Worker's `/health` and confirm the API and Worker use the same `ROOM_TICKET_SECRET`. [Ticket settings](security.md#room-tickets)
- **Chat works but camera, screen share, or files fail.** Check browser permissions and test with two separate profiles. When peers are on different networks, missing TURN credentials can block WebRTC. For scripted camera checks, Chromium can use `--use-fake-device-for-media-stream` and `--use-fake-ui-for-media-stream`. [WebRTC limitations](realtime.md#known-limitations)
- **A second login replaces the first.** Tabs in a browser profile share cookies. Use separate browser profiles or separate Playwright contexts to test two accounts.

## Redis and rate limits

`cache: "disabled"` means Redis is not configured. `cache: "unavailable"` means the API is using MongoDB while Redis reconnects. If it persists, check the Redis service and API logs.

During fallback, Redis and MongoDB can count different requests. Redis eviction can also reset a live counter. If the exact shared limit matters, unset `REDIS_URL` so all API instances count in MongoDB. [Rate limits](security.md#rate-limits)

## Test and tool errors

| Symptom | Fix |
| --- | --- |
| TypeScript cannot find `cloudflare:test` | Check that `apps/realtime/tsconfig.json` includes `@cloudflare/vitest-pool-workers` in `types`. |
| “Isolated storage failed” or a `.sqlite-shm` assertion | Consume the body of every `SELF.fetch()` response in the Worker test. |
| Prettier reports changes | Run `npx prettier --write <files>` for the affected files. |
| Wrangler falls back to an older compatibility date | The local workerd version predates the configured date. Check local tool versions if behavior differs from the deployed Worker. |
