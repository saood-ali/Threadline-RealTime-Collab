# Threadline

Threadline gives small engineering teams a room for live calls, shared work, and the history they want to revisit afterward. You can share your screen, sketch on a whiteboard, or edit notes and code together while you talk.

[**Open the live app**](https://threadline-real-time-collab.vercel.app) · [Explore the API](https://threadline-api-iess.onrender.com/api-docs) · [Read the architecture](docs/architecture.md)

![A Threadline room with call controls and a shared whiteboard](docs/screenshots/room-whiteboard.png)

## Try a room

1. Create an account and save your recovery codes. Create a workspace, then choose **New room**.
2. Open the room and select **Join room**. Send a chat message or draw on the whiteboard.
3. Reopen the room and join again to see the saved chat and board. To see updates across two browser profiles, copy the invite code from the workspace's **Members** page and use it to join with a second account.

Rooms also support direct file transfers between participants. Outside the room, workspaces have a calendar, an activity feed, and controls for who can access restricted rooms. [More screenshots](docs/frontend.md#screens)

## How it works

| Service | What it does | Start reading |
| --- | --- | --- |
| **Web** · Next.js on Vercel | Renders the workspace and connects browsers for calls, screen sharing, and files. | [Room UI](apps/web/components/room-workspace.tsx) |
| **API** · Express on Render, with MongoDB | Manages accounts, checks permissions, and stores room history. | [Room access policy](apps/api/src/policy.ts) |
| **Realtime** · Cloudflare Workers | Runs one Durable Object per room for presence, live updates, and WebRTC setup. | [Room coordinator](apps/realtime/src/index.ts) |

- **Joining takes two checks.** The API checks room access before signing a short-lived ticket. The room coordinator verifies that ticket before opening a WebSocket. [Room join flow](docs/architecture.md#request-lifecycle-opening-a-room)
- **Live updates and history take different paths.** Participants see updates immediately. The room queues events in SQLite and retries temporary API failures. Notes and code are saved in history as snapshots. The room coordinator keeps the current whiteboard so it can reopen where you left it. [Event delivery](docs/realtime.md#persistence-and-retries)
- **Calls are built for small groups.** Each browser opens a WebRTC connection to each peer. That keeps media out of the app servers and increases the bandwidth each participant needs as the room grows. [WebRTC mesh](docs/realtime.md#webrtc-mesh)

## Running it locally

Clone the repository and run these commands from its root with Node.js 22 or newer and npm.

```bash
npm ci
test -f apps/realtime/.dev.vars || cp apps/realtime/.dev.vars.example apps/realtime/.dev.vars
npm run dev
```

Open [localhost:3000](http://localhost:3000). The API runs on port 4000 and realtime on port 8787. The API keeps local data in memory, so restarting it clears accounts and rooms. For persistent local data, use [Docker Compose](docs/containers-and-kubernetes.md#docker-compose).

If setup fails, run `npm run doctor`. Run `npm run check` for formatting, lint, types, tests, and a production build. [Troubleshooting](docs/troubleshooting.md) · [Test guide](docs/testing.md)

## Project guides

- [Architecture](docs/architecture.md) · [API](docs/api.md) · [Realtime and WebRTC](docs/realtime.md)
- [Deployment](docs/deployment.md) · [Incident notes](docs/operations.md#incidents)

## Contributing

Use Conventional Commits for commits and pull request titles, for example `fix(web): keep chat in sync`. In your pull request, explain why you made the change and list the checks you ran. Run `npm run docs:links` when updating Markdown. [Git hooks and releases](scripts/README.md)

Report bugs in GitHub Issues and vulnerabilities privately. [Issues](https://github.com/saood-ali/Threadline-RealTime-Collab/issues) · [Security reporting](SECURITY.md)

Released under the [MIT License](LICENSE).
