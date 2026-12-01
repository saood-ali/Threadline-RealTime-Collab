# Testing

Run these commands from the repository root. The Playwright tests use Chromium to check layout. Use two signed-in browser profiles to check live collaboration. [Manual room check](#everything-the-automated-suites-dont-cover)

| Command | What it checks |
| --- | --- |
| `npm run check` | Formatting, lint, types, Vitest suites, and production build. |
| `make check` | The same checks, with a summary even if an earlier step fails. |
| `npm run test:browser` | Chromium layout tests. Install it first with `npx playwright install chromium`. |
| `npm run docs:links` | Relative Markdown links and headings. |
| `npm run docs:check` | TypeDoc warnings and links in the generated code reference. |

## API integration tests

`npm test` runs HTTP tests against the Express app through Supertest, using a fresh `MemoryRepository`. They cover sessions, scoped tokens, workspace and room permissions, recovery, rate limiting, and event delivery. New permission tests should exercise authorized and denied requests.

Repository tests check storage behavior directly, including bounded history and username uniqueness. Cache tests simulate Redis errors and timeouts. OpenAPI tests compare documented routes with the app and check schema references. [API test files](../apps/api/src/)

## Durable Object tests

Run `npm test --workspace=@threadline/realtime`. Vitest runs the Worker in workerd through Miniflare with real WebSockets and SQLite-backed storage. Tests cover invalid tickets, viewer restrictions, presence on disconnect, separate connections for one account, whiteboard replay, and persistence retry behavior. [Realtime tests](../apps/realtime/src/index.test.ts)

If a test checks only the status of a response returned by `SELF.fetch()`, consume the body as well. An unread body can interfere with per-test storage cleanup. [Troubleshooting](troubleshooting.md)

## Web unit and layout tests

- **Vitest.** Tests peer negotiation, keyboard shortcuts, sound, and workspace preferences. Run only these with `npx vitest run apps/web`. [Web unit tests](../apps/web/lib/)
- **Playwright.** Loads the real CSS in Chromium with small test pages to check control alignment and that the room divider can be dragged. CI runs these separately from `npm test`. [Browser specs](../apps/web/components/)

## Everything the automated suites don't cover

Full collaboration across two signed-in browser profiles and real camera, microphone, and screen sharing still need hands-on checks. Local Worker tests also cannot recreate every production timing issue. [Realtime incident](operations.md#incident-stale-presence-after-disconnect-and-the-whiteboard-off-tab-loss)

For changes to a room, open it from two accounts in separate browser profiles. Check that both see new chat and whiteboard updates. Leave from one profile and check presence in the other. Reopen the room to verify saved history. For loading changes, throttle the network in DevTools and check that a loading screen appears before any empty state.
