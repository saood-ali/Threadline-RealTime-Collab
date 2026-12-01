# Threadline

<div align="center">
  <img src="docs/threadline-icon.png" alt="Threadline app icon" width="120" height="120" />
  <h3>Real-Time Collaboration for Engineering Teams</h3>
  <p>Meet, share your screen, and work together in a room that keeps your chat, notes, code, and whiteboard ready for the next session.</p>
</div>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/frontend-Next.js-000000?logo=nextdotjs&amp;logoColor=white" alt="Frontend: Next.js" />
  <img src="https://img.shields.io/badge/backend-Node.js-339933?logo=nodedotjs&amp;logoColor=white" alt="Backend: Node.js" />
  <img src="https://img.shields.io/badge/database-MongoDB-47A248?logo=mongodb&amp;logoColor=white" alt="Database: MongoDB" />
  <img src="https://img.shields.io/badge/cache-Redis-DC382D?logo=redis&amp;logoColor=white" alt="Optional cache: Redis" />
  <img src="https://img.shields.io/badge/realtime-Cloudflare-F38020?logo=cloudflare&amp;logoColor=white" alt="Realtime: Cloudflare" />
  <img src="https://img.shields.io/badge/manifests-Kubernetes-326CE5?logo=kubernetes&amp;logoColor=white" alt="Deployment manifests: Kubernetes" />
</p>

<p align="center">
  <a href="https://threadline-real-time-collab.vercel.app"><strong>Live Demo</strong></a> ·
  <a href="docs/frontend.md#screens">Screenshots</a> ·
  <a href="https://threadline-api-iess.onrender.com/api-docs">API Explorer</a>
</p>

## Key Features

### Live Rooms

- **Audio and video calls.** Join a room, see who’s online, and share your screen.
- **Direct file transfer.** Send files to connected participants through WebRTC.

### Shared Work

- **Chat and whiteboard.** Discuss ideas and sketch them together.
- **Notes and code.** Edit together and reopen the room later to continue.

### Workspace Management

- **Team access.** Invite teammates, assign roles, and restrict who can join a room.
- **Calendar and activity.** Schedule sessions and see recent changes across rooms.

## Tech Stack

All three services use TypeScript.

| Domain | Technologies |
| --- | --- |
| **Frontend** | TypeScript, React, Next.js |
| **HTTP API** | Node.js, Express, Zod, OpenAPI, Swagger UI |
| **Authentication** | Session cookies, OpenID Connect, JWT room tickets, Argon2id |
| **Data and caching** | MongoDB Atlas, Redis for rate limits and credential usage |
| **Realtime** | Cloudflare Workers, SQLite-backed Durable Objects, WebSockets, WebRTC|
| **Live hosting** | Vercel, Render, Cloudflare for realtime |
| **Containers and infrastructure** | Docker, Docker Compose, Kubernetes manifests with Kustomize |
| **Testing and CI** | Vitest, Supertest, Playwright, GitHub Actions, GitHub Container Registry |
| **Logging and monitoring** | Pino |

[Architecture](docs/architecture.md) 

## Quick Start

Use Node.js 22 or newer.

### 1. Clone the repository

```bash
git clone https://github.com/saood-ali/Threadline-RealTime-Collab.git
cd Threadline-RealTime-Collab
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Start the services

```bash
test -f apps/realtime/.dev.vars || cp apps/realtime/.dev.vars.example apps/realtime/.dev.vars
npm run dev
```

Open [localhost:3000](http://localhost:3000) and create a room. The local API stores data in memory. Use Docker Compose to keep accounts and rooms between restarts. [Room walkthrough](docs/frontend.md#try-a-room) · [Docker Compose](docs/containers-and-kubernetes.md#docker-compose)

## Documentation

- **System design.** Follow a room join from the browser to the API and the room coordinator. [Architecture](docs/architecture.md) · [Realtime](docs/realtime.md)
- **API and permissions.** Find endpoints, request schemas, and access rules. [API guide](docs/api.md) · [Security model](docs/security.md)
- **Running the app.** Find test commands, hosting instructions, and production incident notes. [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Operations](docs/operations.md#incidents)

### Contributing

Run `npm run check`. Explain why you made the change and what you verified. Use Conventional Commits for the title and commits. [Git hooks](scripts/README.md#git-hooks) · [Report a bug](https://github.com/saood-ali/Threadline-RealTime-Collab/issues) · [Report a vulnerability](SECURITY.md)

---

<div align="center">
  <strong>Built by <a href="https://github.com/saood-ali">Saood Ali</a></strong>
  <br />
  <a href="LICENSE">MIT License</a>
</div>
