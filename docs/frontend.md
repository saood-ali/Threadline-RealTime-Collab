# Frontend

The web app uses the Next.js App Router and a shared TypeScript client for API calls. [Live app](https://threadline-real-time-collab.vercel.app) · [Route tree](#route-tree) · [Room workspace](#room-workspace)

## Try a room

1. Create an account, save your recovery codes, and create a workspace.
2. Choose **New room**, then select **Join room**. Send a message or draw on the board.
3. For a two-person demo, copy the workspace invite code from **Members**. Redeem it with a second account in a separate browser profile and join the same room.

Reopen and join the room again to see the saved chat and board.

## Screens

| Screen | What you can see |
| --- | --- |
| [Landing page](screenshots/landing.png) · [Workspace dashboard](screenshots/home.png) | The public site and the view after signing in |
| [Room call](screenshots/room-joined.png) · [Chat](screenshots/room-chat.png) · [Whiteboard](screenshots/room-whiteboard.png) | Live controls and shared work |
| [Notes](screenshots/room-notes.png) · [Code editor](screenshots/room-editor.png) · [Files](screenshots/room-files.png) · [Timeline](screenshots/room-timeline.png) | Collaboration panels and saved history |
| [Rooms](screenshots/rooms-directory.png) · [Calendar](screenshots/calendar.png) · [Activity](screenshots/activity.png) | Finding rooms and planning sessions |
| [Workspace members](screenshots/org-members.png) · [Room access](screenshots/room-members.png) · [Settings](screenshots/settings.png) | Workspace and account controls |

## Route tree

| Routes | Main code |
| --- | --- |
| `/`, `/login`, `/register`, `/forgot-password`, `/reset-password` | [Public routes](../apps/web/app/) |
| `/onboarding` | [Create or join a workspace](../apps/web/components/onboarding-flow.tsx) |
| `/app`, `/app/rooms`, `/app/activity`, `/app/calendar` | [Workspace routes](../apps/web/app/app/) |
| `/app/rooms/:roomId` and its `/members` page | [Room workspace](../apps/web/components/room-workspace.tsx) · [Room membership](../apps/web/components/room-members-page.tsx) |
| `/app/org/:orgId/members`, `/app/profile`, `/app/settings/*` | [Members](../apps/web/components/members-page.tsx) · [Profile](../apps/web/components/profile-page.tsx) · [Settings](../apps/web/components/settings.tsx) |

## Workspace session gate

`WorkspaceGate` calls `GET /v1/auth/me` before showing a private page. Signed-out users go to login with a return path. Accounts with no workspace go to onboarding. Other failures show an error. The API independently checks access to each resource. [Session gate](../apps/web/components/workspace-gate.tsx) · [Permission rules](api.md#attribute-based-access-control-abac)

The landing page updates its links when it finds an existing session. Sign-in and recovery pages redirect signed-in users and keep safe return paths inside `/app`. [Session lookup](../apps/web/lib/use-viewer.ts)

## Shell composition

Most signed-in pages share a sidebar and top bar through `AppShell`. The sidebar switches workspaces and links into the selected one. Pages use a valid `?org=` first, then the last-used workspace from local storage, then the first workspace returned for the account. Several components still fetch identity separately. [App shell](../apps/web/components/app-shell.tsx) · [Workspace preference](../apps/web/lib/workspace-preference.ts)

`apiFetch()` sends session cookies, adds JSON headers for request bodies, and raises an `ApiError` with the response status when a request fails. The local stack calls the API directly. In production, Next.js forwards `/api/identity/*` requests to keep the cookie on the web app's origin. [HTTP client](../apps/web/lib/api.ts) · [Deployment](deployment.md#keep-browser-authentication-same-origin)

## Room workspace

The page reads saved history from the API. When a user joins, it gets a ticket, opens a WebSocket, and waits for `room.ready` before treating the room as connected. Each connection owns its own WebRTC mesh.

After an unexpected disconnect the client requests a fresh ticket and retries up to six times. Delays increase from one second up to 15 seconds. Leaving or navigating away clears pending reconnects. [Room component](../apps/web/components/room-workspace.tsx)

### The whiteboard had to stay mounted off-tab

Remote strokes draw directly onto the canvas. If the whiteboard tab unmounts the canvas, incoming strokes have nowhere to go. The room hides the canvas when another tab is open and keeps it mounted. Joining or reconnecting also redraws the coordinator's current board. [Whiteboard state](realtime.md#the-whiteboard)

## Interface details

- **Loading.** Lists display skeletons until data arrives, then show results or an empty state. Shared skeletons use the same layout as the content they replace. [Skeleton components](../apps/web/components/skeletons.tsx)
- **Theme and sound.** The browser stores both preferences locally. Short call and chat cues are synthesized with Web Audio and can be turned off in Settings. [Theme](../apps/web/components/theme-sync.tsx) · [Sound](../apps/web/lib/sound.ts)
- **Keyboard controls.** **M** toggles the mic, **V** the camera, and **S** screen sharing. Shortcuts are ignored while typing. The call bar lists them on devices with a fine pointer. [Shortcut matcher](../apps/web/lib/call-shortcuts.ts)
