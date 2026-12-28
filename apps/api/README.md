# Flowpedia API

NestJS API of [Flowpedia](../../README.md): Wikipedia proxy and cache, feed and recommendations,
accounts, social features and real-time updates (socket.io).

## Prerequisites

- Node.js 26+ and pnpm 12.16.1
- Docker with Docker Compose (optional: Postgres and Redis; accounts need Postgres)

## Run

From the repository root:

```bash
pnpm install
cp .env.example .env   # set a valid WIKIPEDIA_USER_AGENT
pnpm infra:up          # optional
pnpm api               # http://localhost:3000/api, restarts on change
```

Swagger UI is on http://localhost:3000/docs and the health check on http://localhost:3000/health.
The settings are described in the [root README](../../README.md#configuration).

`pnpm --filter @flowpedia/api build` compiles to `dist/`; the production image is built from
`Dockerfile`, with the repository root as context.

## Tests

```bash
pnpm --filter @flowpedia/api test
```
