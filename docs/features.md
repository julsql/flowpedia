# Behaviour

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
