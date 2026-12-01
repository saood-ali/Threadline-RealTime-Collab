# Security model

The API checks current permissions on protected requests. The realtime service verifies room tickets before accepting connections. The API checks the event sender's permissions again when saving room history. [Trust boundaries](architecture.md#trust-boundaries-at-a-glance)

[Secrets](#secrets-inventory) · [Session cookies](#session-cookies) · [Room tickets](#room-tickets) · [Account recovery](#recovery-codes)

## Secrets inventory

| Secret | Where it belongs | What it protects |
| --- | --- | --- |
| `ROOM_TICKET_SECRET` | API and realtime, same value on both | Signing and verifying room tickets |
| `INTERNAL_INGEST_SECRET` / `PERSISTENCE_SECRET` | API / realtime, same value under different names | Realtime event delivery to the API |
| `OIDC_PRIVATE_JWK` | API | Signing OpenID Connect tokens |
| `MONGODB_URI` and optional `REDIS_URL` | API | Database and cache connections |
| `AUTH_DELIVERY_SECRET` | API and the operator's email webhook | Password reset link delivery |
| `TURN_KEY_API_TOKEN` | API | Issuing temporary WebRTC relay credentials |
| `SENTRY_AUTH_TOKEN` | Web build environment, if configured | Uploading source maps |

Use a different value for signing room tickets and authenticating event delivery. Keep secrets out of Git and `NEXT_PUBLIC_*` variables, which the web build includes in browser code. [Deployment settings](deployment.md)

## Password & credential storage

Passwords use Argon2id. Password hashes live in credential records separate from public user profiles. The API stores only SHA-256 hashes of raw session tokens, personal access tokens, authorization codes, refresh tokens, and recovery codes. [Credential implementation](../apps/api/src/security.ts)

## Session cookies

The `threadline_session` cookie is `HttpOnly`, `SameSite=Lax`, and `Secure` in production. An explicitly allowed HTTP loopback origin has a development exception to `Secure`. Sessions expire after 30 days. Usage timestamps provide bookkeeping and leave the expiry date unchanged.

For a state-changing browser request carrying the cookie, an `Origin` outside the allowlist gets `403 csrf_rejected`. The API reads the session on every authenticated request so revocation is immediate. Changing a password revokes other sessions. A reset revokes all sessions for the account. [Browser setup](deployment.md#keep-browser-authentication-same-origin)

## Rate limits

Each route has its own fixed window per hashed client IP. A blocked request receives `429` and a `Retry-After` value of at least one second.

| Endpoint | Window |
| --- | --- |
| `POST /v1/auth/login` | 12 requests per 15 minutes |
| `POST /v1/auth/register` | 8 per hour |
| `POST /v1/auth/password-reset/request` | 5 per hour |
| `POST /v1/auth/password-reset/redeem` | 10 per 15 minutes |
| `POST /v1/join` | 10 per 15 minutes |

### Where the counters actually live

MongoDB shares counters across API replicas. With `REDIS_URL` set, the API counts in Redis and falls back to the repository if Redis is unavailable or slow. Redis eviction can reset an active window, and the two stores can count separately during fallback. Use MongoDB alone for an exact shared limit.

Redis can also limit writes to a credential's `lastUsedAt` field to one per 60 seconds. The API still checks validity and revocation in the repository on every request.

## Workspace invite codes and role changes

General organization responses omit the join code. The invite endpoints check membership first, then allow owners, admins, and members with invite sharing enabled to view or regenerate it. Regeneration makes the old code unusable. Only an owner can grant the admin role. The owner's role is fixed, and an admin can self-demote only when another admin remains. [Workspace policy](../apps/api/src/policy.ts) · [Workspace API](api.md#organizations--rooms)

## Personal access tokens

A PAT has a `tl_pat_` prefix, explicit scopes, and an optional expiry. The API shows the raw token once and keeps only its hash and a short display prefix. Revocation takes effect on the next request. Session-only routes still require a browser session even when a token has `admin:*`. [Token API](api.md#personal-access-tokens)

## Room tickets

The API issues a ticket after a session passes the room's `join_live` check. The HS256 ticket carries the room ID, user ID, display details, and effective role, and expires after 120 seconds. The Durable Object checks its signature, expiry, and room ID before accepting it.

Open connections keep the role from their ticket. The expiry limits new connections with that ticket. Current membership still applies when the API saves events. [Room join flow](architecture.md#request-lifecycle-opening-a-room)

## Realtime → API ingest secret

The Worker sends `X-Threadline-Ingest` to `POST /v1/internal/room-events`. In addition to checking the secret, the API validates the event type and payload. It checks `join_live` for presence events and `write` for saved edits and messages. Presence payloads must name the same user as the event author. The API stores a delivery ID once, making retries safe. [Realtime retries](realtime.md#persistence-and-retries)

## First-party OIDC

| Credential | Lifetime | Check |
| --- | --- | --- |
| Authorization code | 5 minutes | Single use, tied to the client, exact redirect URI, and PKCE challenge |
| RS256 access and ID tokens | 15 minutes | Signed with a stable key and issued for one client |
| Refresh token | 30 days | Hashed in storage and replaced on every successful refresh |

The public signing key is available through JWKS. Rotating the private key invalidates tokens signed with the old key. [OIDC flow](api.md#oidc-authorization-code-with-pkce-end-to-end)

## Password reset tokens

The reset link request returns `202` for both known and unknown addresses. An eligible token is stored as a hash, expires after an hour, and can be used once. Email delivery needs an operator's webhook and secret. Recovery codes work when email delivery is unavailable. [Email setup](api.md#email-delivery)

## Recovery codes

Registration issues eight single-use recovery codes so account recovery works without email. The API shows them once and hashes them before storage. Redeeming a code consumes it atomically, changes the password, and revokes all sessions. Generating a new set invalidates the previous one. An invalid code and an unknown email produce the same response.

## Boot-time validation

The API requires MongoDB, a stable OIDC signing key, HTTPS origins, and ticket and ingest secrets of at least 32 characters in production. Configuring an email webhook also requires its secret. Redis is optional and connects in the background, leaving the repository available while it reconnects. [API startup](../apps/api/src/index.ts)

## Audit log and response headers

The API records sensitive actions such as sign-ins, member changes, room creation, and token revocation. Audit entries stay in the repository. The API applies Helmet response headers, and the Swagger and ReDoc pages have their own Content Security Policy. [Audit storage](../apps/api/src/repository.ts) · [API docs headers](../apps/api/src/api-docs.ts)

## Error monitoring (Sentry)

The API and web app initialize Sentry only when a DSN is configured. Production traces use a 20% sample rate. Exception messages and stacks can reach Sentry, so keep secrets out of errors. The web build can upload source maps with `SENTRY_ORG` and `SENTRY_AUTH_TOKEN`. [API instrumentation](../apps/api/src/instrument.ts)

## Reporting a vulnerability

Report privately using the process in the [security policy](../SECURITY.md).
