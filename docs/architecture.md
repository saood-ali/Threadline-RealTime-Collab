# System architecture

Threadline has three services. Next.js serves the UI, Express checks access and stores history, and a Cloudflare Durable Object keeps each room in sync.

[Room join](#request-lifecycle-opening-a-room) · [Data model](#data-model) · [Event delivery](#durable-event-hand-off) · [Design trade-offs](#why-its-split-this-way)

## System topology

```mermaid
flowchart LR
    Browser -->|HTTP with session cookie| Web["Next.js on Vercel"]
    Web -->|Same-origin API proxy| API["Express on Render"]
    Client["CLI or automation"] -->|Scoped token| API
    Browser -->|WebSocket with room ticket| Worker["Cloudflare Worker"]
    Worker --> Room["Durable Object per room"]
    Room -->|Authenticated event ingest| API
    API --> Mongo[("MongoDB Atlas")]
    API -.-> Redis[("Optional Redis")]
    Browser <-->|WebRTC| Peer["Peer browser"]
```

- The web app proxies browser API calls through `/api/identity/*` in production. This lets the browser use a first-party session cookie. [Same-origin configuration](deployment.md#keep-browser-authentication-same-origin)
- The API uses MongoDB as the store of record. Optional Redis holds temporary rate-limit counters and reduces writes for credential usage timestamps. Authorization always checks the repository. [Cache fallback](security.md#where-the-counters-actually-live)
- Media and files travel over WebRTC, directly or through TURN when configured and needed. The Durable Object relays the setup messages and coordinates live room updates. [Realtime and WebRTC](realtime.md)

## Request lifecycle: opening a room

```mermaid
sequenceDiagram
    participant Web as Browser
    participant API as Express API
    participant Room as RoomDurableObject
    Web->>API: GET /v1/rooms/:roomId
    API->>API: Check read permission
    API-->>Web: Room and effective role
    Web->>API: POST /v1/rooms/:roomId/ticket
    API->>API: Check join permission
    API-->>Web: Signed room ticket
    Web->>Room: Open WebSocket with ticket
    Room->>Room: Verify ticket and room ID
    Room-->>Web: room.ready with presence, events, and board
```

## Trust boundaries at a glance

The API derives permissions from current membership, role, delegated permissions, room visibility, and classification. The Durable Object verifies its own room ticket before admitting a socket. When the coordinator sends an event to the API, the API checks the ingest secret and rechecks whether the event author can perform the action. [Permission rules](api.md#attribute-based-access-control-abac) · [Credentials and secrets](security.md)

## Durable Object lifecycle

The Worker routes a room ID to one `RoomDurableObject` with `idFromName(roomId)`. Cloudflare can remove the idle object from memory while its WebSockets stay open. When the room wakes, the object restores its recent events and board from storage and rebuilds presence from the live sockets' attachments. A pending delivery alarm can wake it even when nobody is connected. [Room coordinator](realtime.md#roomdurableobject)

## Monorepo layout

| Area | Start here |
| --- | --- |
| App routes and session gate | [Next.js app layout](../apps/web/app/layout.tsx) · [WorkspaceGate](../apps/web/components/workspace-gate.tsx) |
| Room UI, API calls, and WebRTC | [Room workspace](../apps/web/components/room-workspace.tsx) · [HTTP client](../apps/web/lib/api.ts) · [Peer mesh](../apps/web/lib/peer-mesh.ts) |
| API startup and routes | [Environment and startup](../apps/api/src/index.ts) · [Express app factory](../apps/api/src/application.ts) |
| API permissions and storage | [Policy](../apps/api/src/policy.ts) · [Repository](../apps/api/src/repository.ts) · [Cache](../apps/api/src/cache.ts) |
| Realtime routing, storage, and protocol | [Worker and RoomDurableObject](../apps/realtime/src/index.ts) |
| Container and cluster setup | [Docker and Kubernetes](containers-and-kubernetes.md) · [Docker Compose](../compose.yaml) |

`createApp()` builds the Express app from injected options without opening a listener. The entry point selects the repository, initializes signing and other services, and then starts the server. Tests inject an in-memory repository and call the same app over HTTP with Supertest. [API tests](testing.md#api-integration-tests)

## Data model

```mermaid
erDiagram
    USER ||--o| CREDENTIAL : has
    USER ||--o{ SESSION : uses
    USER ||--o{ PERSONAL_ACCESS_TOKEN : creates
    USER ||--o{ MEMBERSHIP : holds
    ORGANIZATION ||--o{ MEMBERSHIP : grants
    ORGANIZATION ||--o{ ROOM : contains
    USER ||--o{ ROOM_MEMBERSHIP : holds
    ROOM ||--o{ ROOM_MEMBERSHIP : grants
    ROOM ||--o{ ROOM_EVENT : records
    ORGANIZATION ||--o{ CALENDAR_EVENT : schedules
    ROOM |o--o{ CALENDAR_EVENT : links
```

A user can belong to many organizations, called workspaces in the UI. Each membership records a role and permissions such as creating rooms or scheduling. A room belongs to one organization and can grant explicit access to particular members. Room history and calendar events are scoped to that organization. Account recovery, OIDC records, and audit events also live in the API repository. [Domain types](../apps/api/src/domain.ts)

## Durable event hand-off

1. The coordinator validates a live message and broadcasts it to the room.
2. It saves a queue entry in SQLite for events that belong in history. Editor updates share a queue entry per document, so the latest full snapshot is sent. The live board is stored on the coordinator.
3. The API checks the event author's current permission before writing to MongoDB. The queue entry's delivery ID becomes the event ID, so retrying the same delivery does not create another event.
4. Temporary failures retry on an alarm. The coordinator drops permanent rejections and stops retrying after eight failed attempts. Without both persistence settings, the room still works live but queues no API deliveries.

[Retry rules](realtime.md#persistence-and-retries) · [Missing history runbook](troubleshooting.md#room-events-chat-joins-activity-feed-never-show-up-even-though-the-room-connects-fine)

## Why it's split this way

| Choice | Benefit | Cost |
| --- | --- | --- |
| [One Durable Object per room](#durable-object-lifecycle) | One place owns presence and the order of live updates. | A busy room depends on its coordinator's capacity. |
| [Peer-to-peer WebRTC mesh](realtime.md#webrtc-mesh) | Small calls run without an app-owned media server. | Each participant sends media to every peer. |
| [Repository interface](../apps/api/src/repository.ts) | Local development and tests can run without MongoDB. | Both storage implementations must honor the same contract. |
| [Separate authentication methods](api.md#three-ways-to-authenticate) | Browser users, scripts, and first-party apps get credentials shaped for their use. | Each method has its own lifecycle and checks. |
| [Optional Redis cache](security.md#where-the-counters-actually-live) | Frequent temporary writes can avoid MongoDB. | Redis and MongoDB can count separately during fallback. |

## Live deployment topology

The web app runs on Vercel, the API on Render, and the realtime service on Cloudflare. MongoDB Atlas stores the durable record. For hostnames, service settings, and how to verify a deployment, use the [deployment guide](deployment.md#live-reference-deployment). For failure modes and fixes, read [operations](operations.md).
