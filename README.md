# Flowpedia

A social-style feed of Wikipedia articles — scroll, like, share and bounce from
topic to topic, with familiar Instagram/TikTok interaction patterns and a
recommendation algorithm driven by reading signals.

> Code is in English; the app UI is available in 14 languages (de, el, en, es, fr,
> it, ja, ko, nl, pl, pt, ru, tr, zh), switchable in the profile.
> Visual source of truth: [`design/README.md`](./design/README.md) (Direction A).

## Screenshots

<p align="center">
  <img src="docs/screenshots/feed.png" alt="Home feed" width="32%">
  <img src="docs/screenshots/article.jpg" alt="Article reader" width="32%">
</p>

<sub>Web build (Expo) in a mobile viewport; the feed shows live Wikipedia content.</sub>

## Stack

- **Mobile** — React Native + Expo (universal: iOS / Android / web), expo-router, FlashList.
- **API** — NestJS (Node/TypeScript), Wikipedia REST proxy + cache.
- **Shared** — `@flowpedia/shared`: DTO types + design tokens.
- **Data** — Postgres (accounts, social graph, signals) and Redis (cache), run
  locally with Docker Compose; socket.io for real-time updates.

## Monorepo layout

| Path | Role |
| --- | --- |
| [`apps/mobile/`](apps/mobile/README.md) | Expo app (iOS, Android, web) |
| [`apps/api/`](apps/api/README.md) | NestJS API |
| [`packages/shared/`](packages/shared/README.md) | Shared types and design tokens |
| [`design/`](design/README.md) | Design handoff (Direction A) |

## Prerequisites

- Node.js 26+
- pnpm 12.16.1 (the version pinned in `package.json`)
- Docker with Docker Compose (optional, for Postgres and Redis)
- For Android: `adb`, plus the Android SDK for native builds
- No external API key is needed

## Getting started

```bash
pnpm install
cp .env.example .env                     # single root .env; set a valid WIKIPEDIA_USER_AGENT
pnpm infra:up                            # optional: Postgres + Redis (needed for accounts)

pnpm api                                 # API on http://localhost:3000/api
```

Always start the API first — the app reads its feed from it. Swagger UI is served
on http://localhost:3000/docs and the health check on http://localhost:3000/health.

## Configuration

All settings live in the single root `.env`; [`.env.example`](./.env.example)
documents each of them.

| Variable | Description |
|----------|-------------|
| `WIKIPEDIA_USER_AGENT`, `WIKIPEDIA_LANG` | Required User-Agent for Wikimedia; default content language. |
| `ARTICLE_CACHE_TTL` | Article cache lifetime in seconds. |
| `PORT` | API port (default 3000). |
| `DATABASE_URL`, `POSTGRES_*` | Postgres connection. |
| `REDIS_URL` | Redis cache (in-memory fallback if unreachable). |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Account tokens. Use a long random secret in production. |
| `APP_URL` | Web origin used in emailed links. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | SMTP; without credentials, links are logged to the console. |
| `EXPO_PUBLIC_API_URL` | API URL used by the app, including `/api`. |
| `WEB_PORT`, `API_PORT` | Host ports in production. |
| `RECO_EMBEDDINGS` | `1` enables embedding-based ranking (off by default, needs `@huggingface/transformers` and a database). |

### Run on web

```bash
pnpm mobile        # then press "w", or directly:
pnpm mobile:web    # opens http://localhost:8081 in the browser
```

`.env.example` sets `EXPO_PUBLIC_API_URL` to the production API. To use your local
API, run the app with `EXPO_PUBLIC_API_URL=http://localhost:3000/api` (also the
default when the variable is unset).

### Run on a USB-connected Android phone

1. On the phone: enable **Developer options → USB debugging**, plug it in, and
   accept the "Allow USB debugging" prompt.
2. Install **Expo Go** from the Play Store (no native build needed this way).
3. Make the phone reach the local API through the USB cable:

   ```bash
   adb devices                  # confirm the phone is listed/authorized
   adb reverse tcp:3000 tcp:3000   # phone's localhost:3000 -> your machine
   ```

4. Start the app and open it on the device:

   ```bash
   pnpm mobile        # then press "a" (Expo Go)
   # or, to compile and install a native build (needs the Android SDK):
   pnpm mobile:android
   ```

With `adb reverse`, the default API URL (`http://localhost:3000/api`) works as-is.

### Run over Wi-Fi (no cable)

The API binds to `0.0.0.0`, so it's reachable from any device on the same
network. On start it prints the LAN URL to use, e.g.:

```
Flowpedia API → http://localhost:3000/api
            LAN → http://<lan-ip>:3000/api  (set EXPO_PUBLIC_API_URL to this on your phone)
```

Point the app at that address (skip `adb reverse`):

```bash
EXPO_PUBLIC_API_URL=http://<lan-ip>:3000/api pnpm mobile
```

Then scan the QR with Expo Go (phone + Mac on the same Wi-Fi). If the phone
can't reach the API, allow incoming connections for Node in
**System Settings → Network → Firewall** (or turn the firewall off briefly to
confirm), and make sure the network isn't "client isolation"/guest mode.

## What works now

- **Infinite, always-varied feeds.** Every source is a large pool shuffled per
  session (so reloads/pull-to-refresh bring new content) and never runs out
  (random-article fallback past the pool). Tabs differ by source:
  - **For you** (default landing) — content-based "more like" your liked/saved
    interests; falls back to popular until you have signals.
  - **Popular** — global most-viewed (reshuffled each session).
  - **News** — Wikimedia current events + most-read of the day.
  - **Flow** — immersive full-screen "discover": your interests blended with
    popular, serendipitous and endless.
  - **Explore** — trending grid with continuous (infinite) scroll + search.
- **Temporary unique user** generated on first launch (persisted); attached to
  every signal (Postgres `userId`). Guest mode stays fully usable without an account.
- **Accounts & auth:** email sign-up + login (JWT), password reset by email
  (Gmail SMTP, console fallback in dev), change username/password, **public or
  private** account, delete account **or** wipe all data (RGPD). A signed-in
  account's library (liked/saved/shared) and signals move **server-side, per
  account** (synced on login); guests stay local.
- **Social:** follow / unfollow (with **approval for private accounts**),
  followers & following lists, find people, remove a follower, accept/reject
  follow requests.
- **Stories:** reshare an article to your followers for **24h** — bubbles at the
  top of Home (Instagram-style), grouped by author.
- **Send pages:** send an article straight to another account's **inbox**, with an
  optional note (from the share sheet → "Send to an account").
- **Messages:** conversations between accounts, with an inbox and unread count.
- **Notifications:** in-app center + **unread badge** (bell on Home), with native
  **push** (Expo) for follow requests, accepted requests, new followers and
  received pages. In-app text is localized; push is best-effort (needs an EAS
  `projectId` for real device tokens).
- **Profile** (handoff-style): avatar + name + bio, stats (Read / Liked / Saved),
  derived interest chips, a saved grid, and compact theme + language controls.
- **Theming:** light / dark / system, switchable in the profile and persisted
  (AsyncStorage); amber accent kept across both palettes.
- **Explore (handoff screen 5):** search (live Wikipedia full-text) + a
  "Trending today" 2-column grid.
- **Shared (handoff screen 6 area):** local history of the articles you've shared.
- Card feed (handoff screen 1) fed by the live Wikipedia REST API, with caching.
- **Article detail (handoff screen 3):** section chips that jump/track on scroll,
  body text with **tappable internal links** that push the target article (the
  rabbit-hole bounce), a "Keep exploring" block of related links, localized
  section labels. Parsed server-side from Wikipedia HTML (chrome stripped).
- **Immersive flow (handoff screen 2):** full-screen, vertically-paged Reels-like
  view with action column; swipe/tap to open the article.
- **Share sheet (handoff screen 4):** slide-up bottom sheet with contacts, copy
  link, etc.
- **Bookmark & like persisted** locally (AsyncStorage); saved articles listed in
  the profile. **Language choice persisted** too.
- `GET /feed`, `GET /articles/:id` (parsed sections + inline links),
  `POST /events` — signals (dwell, openFull, linkClick, like, share, save)
  **persisted to Postgres** when reachable, otherwise logged (graceful fallback).
- Web: content constrained to a centered column; bottom tab bar, language switcher.

> Postgres runs on host port **5433** (avoids clashing with a local 5432).
> `pnpm infra:up` to start it; without it the API still runs (events are logged).

## Troubleshooting

**`Unable to resolve "./metroServerLogs"` or other "Unable to resolve" errors on
start** — stale Metro cache (common after an Expo SDK upgrade or dependency
change). Clear it once:

```bash
pnpm mobile:clear   # = expo start --clear
```

After clearing once, `pnpm mobile` works normally again.

## Tests

```bash
pnpm test                                    # API (Vitest) and mobile (node:test)
pnpm --filter @flowpedia/api test -- parse-article.spec.ts   # a single API test file
```

## Deployment

The app runs on **k3s**. `.github/workflows/ci.yml` typechecks the shared package
and the API and runs the tests on pull requests and `main`; `docker.yml` builds and
publishes the images.

- **CI** — `.github/workflows/docker.yml` runs on every push to `main` (or
  manually). It builds two images and pushes them to **GHCR**:
  `ghcr.io/<owner>/flowpedia-api` and `ghcr.io/<owner>/flowpedia-web` (each tagged
  `latest` + the commit `sha`). `EXPO_PUBLIC_API_URL` is baked into the web image
  at **build time** (a `build-arg`), so it can't be changed at runtime.
- **Rollout** — Deployment is automatic: after the push, the CI pings the
  server (Keel webhook), which updates its pods. No SSH, no manual `kubectl`.
- **Manifests** — the k8s objects (Deployments, Services, Ingress, Postgres,
  secrets) live in the separate [`k3s-manifests`](https://github.com/julsql/k3s-manifests)
  repo, not here.

CORS is open on the API, so cross-origin web → API calls work. User signals are
persisted to Postgres; if the DB is down the API still serves (events are logged
only).

## Wikipedia / licensing

Content comes from the Wikimedia REST API. A custom `User-Agent` is required, and
article content is **CC BY-SA** — keep the source link visible in the UI.
