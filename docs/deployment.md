# Deployment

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
