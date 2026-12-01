# API guide

The Express API manages accounts, workspace and room permissions, and saved history. Swagger and ReDoc show the request and response schemas for each endpoint.

[Swagger](https://threadline-api-iess.onrender.com/api-docs) · [ReDoc](https://threadline-api-iess.onrender.com/api-docs/redoc) · [OpenAPI JSON](https://threadline-api-iess.onrender.com/openapi.json)

[Endpoints](#endpoints) · [Authentication](#three-ways-to-authenticate) · [Permissions](#attribute-based-access-control-abac)

For the local API explorer, start the stack with `npm run dev` and open the Swagger page. [Local Swagger](http://localhost:4000/api-docs)

## Three ways to authenticate

| Credential | Use it for | Lifetime |
| --- | --- | --- |
| Session cookie | The web app, including account settings, browser sessions, and room tickets | 30 days from issuance, or until revoked |
| Personal access token (PAT) | Scripts and tools calling scoped REST endpoints | Optional expiry, immediately revocable |
| OpenID Connect (OIDC) access token | First-party clients calling `/oauth/userinfo` | 15 minutes |

Use `Authorization: Bearer tl_pat_…` to send a personal access token. A session is required to change a profile, manage browser sessions or tokens, list OIDC clients, or request a room ticket. This also applies to callers holding a token with `admin:*`.

### Scopes

`rooms:read`, `rooms:write`, `orgs:read`, and `orgs:write` are used by protected resource routes. `admin:*` satisfies any token scope check. `messages:*` and `artifacts:*` are reserved for future routes. The caller's workspace and room permissions still apply after a scope check. [Scope definitions](../apps/api/src/domain.ts)

## Attribute-based access control (ABAC)

Every room decision starts with workspace membership. An explicit room role takes precedence. Without one, workspace owners and admins act as hosts. Other workspace members get access only if the room is organization-visible and not confidential.

| Action | Who can do it |
| --- | --- |
| Read or join a room | Any caller with an effective room role |
| Write to a room | A caller with the owner, host, or member room role |
| Manage a room | A caller with room access who is a workspace owner or admin, has delegated member-management permission, or explicitly owns the room |
| Read a workspace | Any workspace member |
| Create rooms, manage members, or schedule events | Workspace owners and admins, or members with the matching delegated permission |

The API applies the same policy on event delivery from realtime. Joins and leaves need `join_live`. Saved mutations need `write`. [Policy source](../apps/api/src/policy.ts) · [Ingest checks](security.md#realtime--api-ingest-secret)

## Endpoints

| Task | Routes |
| --- | --- |
| Create an account or session | `POST /v1/auth/register` and `POST /v1/auth/login` |
| Read or edit your profile | `GET` or `PATCH /v1/auth/me` |
| Change your password or sign out | `POST /v1/auth/password` and `POST /v1/auth/logout` |
| End sessions or manage automation tokens | `/v1/sessions` and `/v1/pats` |
| Recover an account | `/v1/auth/password-reset/*` and `/v1/auth/recovery-codes` |
| Check that the service responds | `GET /health` reports process and cache status. [Health checks](operations.md#monitoring-and-health-checks) |

### Organizations & rooms

| Task | Route | PAT scope |
| --- | --- | --- |
| List or create workspaces | `GET` or `POST /v1/orgs` | `orgs:read` or `orgs:write` |
| Join through a workspace invite code | `POST /v1/join` | `orgs:write` |
| Get or regenerate the code | `GET /v1/orgs/:orgId/invite` or `POST /v1/orgs/:orgId/invite/regenerate` | `orgs:read` or `orgs:write` |
| Manage the workspace roster and invite settings | `/v1/orgs/:orgId/members` and `PATCH /v1/orgs/:orgId/settings` | `orgs:read` or `orgs:write` |
| List or create rooms | `GET` or `POST /v1/orgs/:orgId/rooms` | `rooms:read` or `rooms:write` |
| Read a room or its history | `GET /v1/rooms/:roomId` or `GET /v1/rooms/:roomId/events` | `rooms:read` |
| List, grant, or revoke room access | `/v1/rooms/:roomId/members` | `rooms:read` or `rooms:write` |
| Join a live room | `POST /v1/rooms/:roomId/ticket` | Session only |
| Read or schedule calendar events | `GET` or `POST /v1/orgs/:orgId/calendar` | `orgs:read` or `orgs:write` |
| Read the workspace activity feed | `GET /v1/orgs/:orgId/activity` | `rooms:read` |

Registration creates the account, session, and recovery codes. The user then creates a workspace or joins one with its invite code. Workspace owners and admins can share the code, and they can allow members to do the same. Regenerating the code invalidates the previous one. [Invite permissions](security.md#workspace-invite-codes-and-role-changes)

### Reading room history

`GET /v1/rooms/:roomId/events?limit=200` returns the newest page in oldest-first order. `limit` can be 1–500 and defaults to 200. If `hasMore` is true, pass `nextBefore` as the next request's `before` timestamp cursor. Workspace activity returns up to 100 events from rooms visible to the caller. The repository bounds both queries. [History tests](testing.md#api-integration-tests)

### Personal access tokens

Create a token with `POST /v1/pats` using a label, scopes, and optional expiry. The raw token is shown once. List metadata with `GET /v1/pats` and revoke using `DELETE /v1/pats/:tokenId`. [Token storage](security.md#personal-access-tokens)

### Email delivery

Registration issues eight single-use recovery codes. Redeem one with a new password at `POST /v1/auth/password-reset/redeem`. This works without email.

The reset link flow requires an operator-provided `AUTH_DELIVERY_WEBHOOK` and its secret. The request endpoint responds `202` for both existing and unknown addresses. Email verification was removed. Older verified accounts can still have an `email_verified` claim. [Account recovery](security.md#recovery-codes)

## OIDC Authorization Code with PKCE, end to end

1. An approved first-party client sends the browser to `/oauth/authorize` with its client ID, exact registered redirect URI, scopes, and an S256 PKCE challenge.
2. The API checks the browser session and returns a single-use authorization code via the client's redirect URI. The code expires after five minutes.
3. The client posts the code and PKCE verifier to `/oauth/token` as form data. A successful exchange returns signed access and ID tokens and an opaque refresh token.
4. The access token works at `GET /oauth/userinfo`. Refresh requests go to `/oauth/token` and replace the old refresh token.

Clients can discover endpoints through `/.well-known/openid-configuration` and get the public signing key at `/oauth/jwks.json`. The API also provides `/oauth/revoke`, `/oauth/introspect`, and a session-only `GET /v1/oidc/clients`. [OIDC credentials](security.md#first-party-oidc)
