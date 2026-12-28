# Flowpedia API

NestJS API of [Flowpedia](../../README.md).

## Features

- Wikipedia proxy, parsing and cache
- Feeds and recommendations from reading signals
- Accounts, social features, real-time updates (socket.io)

## Getting started

### Prerequisites

Node.js 26+, pnpm 12.16.1, and Docker with Docker Compose (optional: Postgres and Redis).

### Installation

From the repository root:

```bash
pnpm install
cp .env.example .env   # set a valid WIKIPEDIA_USER_AGENT
```

### Run

```bash
pnpm infra:up   # optional
pnpm api        # http://localhost:3000/api, restarts on change
```

## Configuration

See the [root README](../../README.md#configuration). Without Postgres the API still runs (events are
only logged).

## Usage

Swagger UI: http://localhost:3000/docs. Health check: http://localhost:3000/health.

## Tests

```bash
pnpm --filter @flowpedia/api test
```

## Deployment

The production image is built from `Dockerfile` with the repository root as context.
