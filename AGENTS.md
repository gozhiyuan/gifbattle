# GIF Battles — agent instructions

This is the single instruction file for coding agents (`CLAUDE.md` just imports it).

## What this is

GIF Battles is a multiplayer party game: players answer a prompt with a GIF, a captioned meme, an AI image or text, then vote head to head. Next.js 14 (App Router) + TypeScript, deployed on Vercel. Shared game state lives in Upstash Redis; stock media and AI images live in Vercel Blob. Gemini is bring-your-own-key (the host supplies it per room). GIF search uses GIPHY and/or KLIPY (both optional). Sentry and Vercel Analytics are wired in.

## Development base

`main`. Branch from it and open PRs into it. CI (`.github/workflows/ci.yml`) runs `npm ci`, installs Playwright Chromium and runs `npm test` on Node 22 for every push and PR. The runner is pinned to `ubuntu-24.04` because the installed Playwright version does not support newer Ubuntu images; keep the pin until Playwright is upgraded.

## Setup

Node 20.9+ (CI uses 22).

```bash
npm install                      # or npm ci for a clean, lockfile-exact install
cp .env.example .env.local       # optional; every variable is documented in the file
npm run dev                      # http://localhost:3000
```

`npm run dev` starts and serves the home page with no `.env.local`. Creating or joining rooms needs real Upstash credentials (`UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`); there is no local Redis. Use a separate development database, never production. Use a second browser or a private window as a second player. AI images and saved memes need `BLOB_READ_WRITE_TOKEN`. Details: `README.md`.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Dev server on port 3000 |
| `npm run build` | Production build; its `prebuild` step runs `npm run media -- validate`, then type-checks |
| `npm start` | Serve the production build |
| `npm test` | `test:media`, then build, then every Playwright spec (what CI runs) |
| `npm run test:smoke` | Build + `tests/smoke.spec.ts` only |
| `npm run test:e2e` | Build + `tests/e2e` |
| `npm run test:media` | Node test runner over `scripts/media/*.test.mjs` (no network, no build) |
| `npm run media -- validate` | Validates the checked-in media catalog fixture (offline) |

Playwright serves the production build on `127.0.0.1:3100`, forces `MEDIA_CATALOG_SOURCE=fixture`, and mocks Redis, Blob, Gemini and GIF providers. Passing tests do not prove live credentials work. Tests need no secrets. Some provider-specific specs skip unless provider keys are set; to match CI, export the placeholder values from the `env:` block of `ci.yml` (`NEXT_PUBLIC_GIPHY_KEY`, `NEXT_PUBLIC_KLIPY_KEY`, `NEXT_PUBLIC_SITE_URL`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`). First run needs `npx playwright install chromium`. Server logs about an unreachable `example.upstash.io` during tests are expected noise.

Other `npm run media -- <command>` subcommands (`search`, `import`, `tag`, `generate`, `publish-shortlist`, `batch-*` ...) call paid or live services (Pexels, Gemini, Blob, Redis). Do not run them without explicit approval; see `docs/media-library.md`.

## Where things live

| Path | Purpose |
|---|---|
| `components/gif-battle.tsx` | Game logic and UI (about 2,500 lines); `app/page.tsx` just renders it |
| `components/local-picks.tsx`, `meme-editor.tsx`, `media-credit.tsx` | Stock picker, meme caption editor, attribution |
| `app/api/room/{create,join,leave,state,host-presence}` | Room lifecycle and token-checked state writes |
| `app/api/store/route.ts` | Read-only key/value view of Redis |
| `app/api/vote/route.ts` | Token-checked vote writes |
| `app/api/gemini-key`, `generate-prompts`, `generate-image`, `meme-captions`, `meme-answers` | Gemini key storage and AI features |
| `app/api/cleanup-images`, `cleanup-memes` | Blob cleanup (`cleanup-memes` is the daily cron in `vercel.json`, guarded by `CRON_SECRET`) |
| `app/api/{memes,media,meme-contributions,gif-events,gif-search-budget,giphy-search-budget}` | Meme rendering, stock catalog, contributions, provider budgets |
| `lib/room-security.ts` | Token auth, rate limits, TTLs, Gemini key storage |
| `lib/votes.ts`, `lib/answer-modes.ts`, `lib/game-prompts.ts`, `lib/questions.ts` | Vote rules, answer modes, prompt selection, the question library |
| `lib/gemini-retry.ts` | Gemini fetch with exponential backoff |
| `lib/media/` | Catalog, providers, meme rendering and storage |
| `scripts/media/` | Offline media curation CLI and its tests |
| `tests/`, `tests/e2e/` | Playwright specs; `tests/e2e/helpers/mock-api.ts` holds the API mocks |
| `docs/` | Media and question documentation (below) |

## Architecture in brief

- Players poll every 2 s (`POLL_MS` in `gif-battle.tsx`); there are no WebSockets.
- Each room is one JSON value at `gifbattle:room:<CODE>` (6 alphanumeric characters). Votes are separate keys: `gifbattle:vote:<CODE>:<gameId>:<round>:<matchup>:<playerId>` (`gameId` is the room's `submitDeadline`, so Play Again starts clean). Host heartbeat uses `gifbattle:hb:<CODE>`.
- TTLs (`lib/room-security.ts`, `app/api/store/route.ts`): lobby rooms 30 min, active rooms 4 h, game-over rooms 15 min, vote keys 24 h.
- Submission `type` is `"giphy" | "media" | "text" | "ai" | "meme"`. AI images are Vercel Blob URLs, deleted at game end by `/api/cleanup-images`.
- Per-room Gemini rate limits use Redis counters in `lib/room-security.ts`: image 8/min and 120/h, prompt 18/min and 240/h (other buckets for memes, captions and contributions are defined beside them).

## Rules and hazards

- **Never authorize on `pid` alone.** Player IDs are readable by anyone with the room code. Writes must carry the player's secret room `token`; use `authorizeRoomPlayer` (`{ host: true }` for host-only actions).
- `/api/store` is read-only and limited to the `gifbattle:room:`, `gifbattle:vote:` and `gifbattle:hb:` prefixes. Do not add write paths or expose `gifbattle:gemini:` (Gemini keys are managed only through host-authenticated `/api/gemini-key`; room JSON served to clients has `geminiKey` stripped).
- Keep Gemini and provider keys server-side; only `NEXT_PUBLIC_*` values reach the browser. Never commit `.env*` (except `.env.example`) or real credentials. Tests and docs use placeholder values only.
- Do not point local runs at production Redis or Blob.
- Media rights matter: only reviewed, licensed images enter the catalog (`docs/media-library.md`).
- Style: inline styles throughout, no external UI library. Game logic stays in `components/gif-battle.tsx` unless there is a strong reason to split.
- Change product behavior together with its Playwright spec, and run `npm test` before opening a PR.

## Docs

- [`README.md`](README.md): gameplay, deployment, environment variables, key rotation and incident runbooks.
- [`docs/media-library.md`](docs/media-library.md): sourcing, reviewing and publishing stock media.
- [`docs/media-pilot-2026-10-13.md`](docs/media-pilot-2026-10-13.md): results of the stock safety pilot.
- [`docs/question-library.md`](docs/question-library.md): question topics, featured sampling, host topic selection.
