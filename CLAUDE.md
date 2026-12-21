# CLAUDE.md

Hearthboard is a drag-and-drop family wall calendar for a home network. It runs in Docker, shows on a
TV or tablet, and is arranged from a phone or PC. `README.md` covers features, setup and how it works.

## Commands

```sh
npm ci
npm run dev:demo                 # server on :8080 with sample data, Vite on :5173
npm run lint && npm run typecheck && npm run format:check
npm test                         # unit and API tests
npm run build
npm run test:e2e                 # Playwright; run the build first
```

Needs Node 22. The CalDAV integration tests run only when Radicale is installed
(`pip install radicale`). CI runs all of these on pull requests.

## Layout

- `shared/`: types and schemas used by both sides
- `server/src/`: Fastify API, SQLite storage, calendar sync and sign-in
- `web/src/`: the React app. `widgets/` holds the board's widgets.
- `e2e/`: Playwright tests, which share one demo server and run one at a time
- `docs/`: setup guides

A new widget takes a component in `web/src/widgets/`, an entry in `web/src/widgets/registry.tsx` and a
config schema in `shared/src/widgets.ts`.

## Constraints

- Boards, calendars and photos are private to signed-in people and paired screens. Every new endpoint
  needs that check.
- Sign-in passwords are hashed with scrypt. Calendar passwords and tokens are encrypted at rest. None of
  them are ever logged.
- Calendar writes use ETag checks, so a change made elsewhere is never silently overwritten.
- Boards already saved must still load after an update.

## Shipping

Open a pull request to `main`. Merging publishes a new Docker image.

This repo is public. Don't put real names, calendar links or network details in code, docs, tests or
pull requests.
