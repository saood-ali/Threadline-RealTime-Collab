# Realtime and WebRTC

One Durable Object per room tracks who is connected, broadcasts updates, and relays WebRTC setup messages. The browsers handle calls and file transfer. [Worker source](../apps/realtime/src/index.ts)

[Joining](#joining-a-room) · [WebSocket messages](#websocket-protocol) · [Saving history](#persistence-and-retries) · [WebRTC](#webrtc-mesh)

## Joining a room

The browser requests a signed ticket from the API and opens `/rooms/:roomId?ticket=…` over WebSocket. The Durable Object verifies the HS256 signature, expiry, and room ID before accepting it. A missing ticket returns `401` and an invalid ticket returns `403`. The coordinator attaches the verified identity to the socket and uses it for later messages. [Full room join flow](architecture.md#request-lifecycle-opening-a-room)

## RoomDurableObject

- **Presence follows connections.** Each WebSocket has a connection ID and an attachment with the verified user, role, join time, and screen-share state. The object restores presence from attachments after hibernation. Joining from two devices creates two connections, with one join event for the first connection and one leave event after the last.
- **Recent state survives hibernation.** SQLite-backed storage holds the last 250 events, the current board, and pending API deliveries. `room.ready` includes the most recent 100 events and the board in a separate field.
- **Closed sockets can still appear in Cloudflare's socket list.** The close handler excludes the departing socket when rebuilding presence. Broadcast also skips failed sends so one closing connection cannot prevent delivery to the rest of the room or stop the leave event from being recorded. [Incident notes](operations.md#incident-stale-presence-after-disconnect-and-the-whiteboard-off-tab-loss)

## WebSocket protocol

Messages are JSON. The coordinator rejects binary frames, text frames longer than 64,000 characters, and invalid payloads. The server sets the sender and timestamp on relayed events.

| Client sends | Payload or routing | What happens |
| --- | --- | --- |
| `signal` | Top-level `to` connection ID and a setup payload | Relayed to the target peer. A user-ID fallback supports older clients. |
| `cursor` | Cursor update | Broadcast live. |
| `heartbeat` | No payload needed | The coordinator replies with a timestamp. |
| `chat` | `{ text }`, up to 4,000 characters | Trimmed, broadcast with the sender's username, and saved. |
| `editor` | `{ document, content }`, with document `code` or `notes` | Broadcast immediately and saved as a snapshot. |
| `whiteboard` | `{ from, to }` with finite coordinates, or `{ clear: true }` | Broadcast immediately and applied to the stored board. |
| `screen-share` | `{ active }` | Broadcast and saved, then reflected in presence. |

Viewers can send signals, cursor updates, and heartbeats. Members, hosts, and owners can also send the four shared-state updates. The coordinator sends `room.ready` to the new socket and `presence` to the room when participants or screen-share state change.

## Persistence and retries

When `PERSISTENCE_WEBHOOK` and `PERSISTENCE_SECRET` are both set, the coordinator queues eligible events in SQLite for `POST /v1/internal/room-events`. It uses a stable `deliveryId` for retries, so the API can store a delivery once. The API accepts the ingest secret and checks current permissions for the event author before writing.

| Delivery result | What happens |
| --- | --- |
| Success | The coordinator removes the entry. |
| Network failure, `408`, `425`, `429`, or `5xx` | A Durable Object alarm retries after 30 seconds, with exponential backoff capped at 30 minutes. The coordinator drops the entry after eight failed attempts. |
| Other rejection | The coordinator logs and drops the entry. |

The coordinator sends the latest notes or code snapshot after two seconds without edits, or within ten seconds of continuous editing. Cursor updates and WebRTC signaling stay live only. If either persistence setting is missing, the coordinator skips API delivery even while the room works live. [Missing history runbook](troubleshooting.md#room-events-chat-joins-activity-feed-never-show-up-even-though-the-room-connects-fine)

## The whiteboard

The coordinator stores the board under `whiteboard_strokes` and keeps the latest 4,000 segments. A clear message empties the board. New joiners receive the current board even after all participants have left. The coordinator also sends snapshots to the API, which currently rejects them. The board restores from the coordinator's storage. [Frontend room lifecycle](frontend.md#room-workspace)

## WebRTC mesh

[PeerMesh](../apps/web/lib/peer-mesh.ts) opens one peer connection and one file data channel for each other browser connection. Both `room.ready` and `presence` update the peer list. The lower connection ID starts the first offer so the pair can connect in either join order. WebRTC handles the media transport after the coordinator relays the offer, answer, and ICE candidates.

### Screen sharing

The client sends the screen as a separate track, so the camera and microphone can stay on during a share. Stopping from the app or the browser's native control removes the screen track. [Room UI](../apps/web/components/room-workspace.tsx)

### File transfer

The sender uses open WebRTC data channels. Each transfer sends a header, 16 KiB chunks, then an end marker. The receiver assembles a downloadable file in the browser. Files are never saved to the API. The UI can report how many peers were sent the file, with no progress bar or delivery acknowledgement.

## Known limitations

- Each browser's bandwidth and connection count grow with room size. Threadline's mesh is designed for small groups.
- A recent chat message can appear twice when the browser loads it from both API history and realtime replay on rejoin.
- The API can issue short-lived relay credentials when `TURN_KEY_ID` and `TURN_KEY_API_TOKEN` are configured. Without TURN, some corporate firewalls and network setups block media and file connections even when chat works. [Deployment settings](deployment.md)
