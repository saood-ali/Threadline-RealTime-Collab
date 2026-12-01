---
title: Overview
---

# Threadline code reference

TypeDoc builds this reference from the project's TypeScript. For a tour and local setup, start with the [repository README](https://github.com/saood-ali/Threadline-RealTime-Collab#readme). For HTTP requests and responses, use the [OpenAPI spec](https://saood-ali.github.io/Threadline-RealTime-Collab/openapi/openapi.json).

| Package | What you will find |
| --- | --- |
| `@threadline/api` | Express routes, session and token tools, permission rules, and storage interfaces. |
| `@threadline/realtime` | The Cloudflare Worker and the Durable Object that coordinates each room. |
| `@threadline/web` | The browser HTTP client, WebRTC mesh, and other shared utilities. |

[Architecture](architecture.md)

## Build the reference

Run `npm run docs` to generate `docs/api-reference/` or `npm run docs:serve` to view it locally. The Documentation workflow publishes the reference and OpenAPI spec from `main` to GitHub Pages.
