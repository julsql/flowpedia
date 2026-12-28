# Flowpedia app

Expo / React Native app of [Flowpedia](../../README.md) for iOS, Android and the web. It reads its
content from the [API](../api/README.md): start it first.

## Features

- Feeds, article reader, social features and profile (see the [root README](../../README.md#features))

## Getting started

### Prerequisites

Node.js 26+ and pnpm 12.16.1. For native builds: the Android SDK and `adb`, or macOS with Xcode.

### Installation

From the repository root:

```bash
pnpm install
```

### Run

```bash
pnpm mobile           # Expo dev server
pnpm mobile:web       # http://localhost:8081
pnpm mobile:android   # native Android build
pnpm --filter @flowpedia/mobile ios         # native iOS build
pnpm --filter @flowpedia/mobile build:web   # static web build in dist/
```

USB Android phone: `adb reverse tcp:3000 tcp:3000`. Over Wi-Fi:
`EXPO_PUBLIC_API_URL=http://<lan-ip>:3000/api pnpm mobile` (allow Node in the firewall). On "Unable to
resolve" errors, run `pnpm mobile:clear`.

Step by step and troubleshooting: [running on a phone](../../docs/running-on-a-device.md).

## Configuration

| Variable | Default | Role |
| --- | --- | --- |
| `EXPO_PUBLIC_API_URL` | `http://localhost:3000/api` | API URL, baked in at build time |

## Tests

```bash
pnpm --filter @flowpedia/mobile test
```
