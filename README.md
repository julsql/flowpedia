# Flowpedia

A social-style feed of Wikipedia articles: scroll, like, share and bounce from topic to topic.
React Native / Expo app (iOS, Android, web) and NestJS API, with Postgres and Redis. UI in 14
languages; visual source of truth: [`design/README.md`](design/README.md).

<p align="center">
  <img src="docs/screenshots/feed.png" alt="Home feed" width="32%">
  <img src="docs/screenshots/article.jpg" alt="Article reader" width="32%">
</p>

## Features

- Endless feeds (For you, Popular, News, Flow, Explore) and search
- Article reader with tappable internal links and section navigation
- Guest mode, or accounts with public/private profiles
- Follows, 24h stories, messages, sending articles, notifications
- Liked and saved articles, light/dark themes

How feeds, accounts and social features behave: [docs/features.md](docs/features.md).

## Components

- [`apps/mobile`](apps/mobile/README.md) — Expo app
- [`apps/api`](apps/api/README.md) — NestJS API
- [`packages/shared`](packages/shared/README.md) — Shared types and design tokens

## Getting started

### Prerequisites

- Node.js 26+ and pnpm 12.16.1
- Docker with Docker Compose (optional: Postgres and Redis; accounts need Postgres)
- For Android: `adb`, plus the Android SDK for native builds

### Installation

```bash
pnpm install
cp .env.example .env   # set a valid WIKIPEDIA_USER_AGENT
```

### Run

Start the API first, the app reads its feed from it:

```bash
pnpm infra:up     # optional: Postgres (port 5433) + Redis
pnpm api          # http://localhost:3000/api
pnpm mobile       # Expo; press "w" for web, "a" for Android
```

`.env.example` points `EXPO_PUBLIC_API_URL` to the production API: use
`http://localhost:3000/api` for local work (the default when unset). See the
[app README](apps/mobile/README.md) to run on a phone.

## Configuration

All settings live in the root `.env`, documented in [`.env.example`](.env.example).

| Variable | Description |
|----------|-------------|
| `WIKIPEDIA_USER_AGENT`, `WIKIPEDIA_LANG` | Required by Wikimedia; default content language |
| `DATABASE_URL`, `POSTGRES_*`, `REDIS_URL` | Database and cache |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Account tokens (long random secret in production) |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | SMTP; without it, links are logged |
| `PORT`, `APP_URL`, `ARTICLE_CACHE_TTL` | API port, web origin for emails, cache lifetime |
| `EXPO_PUBLIC_API_URL` | API URL used by the app, including `/api` |
| `RECO_EMBEDDINGS` | `1` enables embedding-based ranking |

## Tests

```bash
pnpm test
```

## Deployment

A push to `main` publishes the API and web images to GHCR and **redeploys production** on k3s
(manifests in [`k3s-manifests`](https://github.com/julsql/k3s-manifests)). `EXPO_PUBLIC_API_URL` is
baked into the web image at build time. Article content is **CC BY-SA**: keep the source link visible.

Details: [docs/deployment.md](docs/deployment.md).
