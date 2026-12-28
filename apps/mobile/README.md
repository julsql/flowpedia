# Flowpedia app

Universal Expo / React Native app of [Flowpedia](../../README.md) (iOS, Android, web), using
expo-router. It reads its content from the [API](../api/README.md): start it first.

## Prerequisites

- Node.js 26+ and pnpm 12.16.1
- For native builds: the Android SDK and `adb`, or macOS with Xcode for iOS

## Run

From the repository root, after `pnpm install`:

```bash
pnpm mobile           # Expo dev server
pnpm mobile:web       # web, http://localhost:8081
pnpm mobile:android   # native Android build
pnpm --filter @flowpedia/mobile ios       # native iOS build
pnpm --filter @flowpedia/mobile build:web # static web build in dist/
```

The API URL comes from `EXPO_PUBLIC_API_URL` (default `http://localhost:3000/api`). Phone setup (USB
or Wi-Fi) and troubleshooting are in the [root README](../../README.md#run-on-a-usb-connected-android-phone).

## Tests

```bash
pnpm --filter @flowpedia/mobile test
```
