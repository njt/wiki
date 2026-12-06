---
url: https://obra.github.io/edition/
title: "Edition — Read all your feeds without drowning in them"
author: Jesse Vincent (obra)
date_fetched: 2026-12-06
date_published: unknown (product page, current as of late 2026)
topics:
  - personal-agents
  - developer-tools
---

Edition is Jesse Vincent's self-hosted RSS reader, pitched in one line: turn overlapping feeds into a dated front page and cited multi-source story briefings, built for keyboard speed and offline reading.

The reading experience is the headline. A front page skims cited briefings that cluster same-story coverage across feeds; any article expands inline in "clean prose." Tuning is additive, never destructive: marking a post, cluster, or topic More or Less folds noise into a one-line muted strip that stays in the timeline without being marked read. Every stream — All Unread, topic streams, single feeds — opens ranked but switches to pure chronological order with one click or the `r` key, in the spirit of "classic Google Reader keyboard speed": summaries open as one continuous river with no accordion jumps.

Under the hood it is deliberately boring infrastructure: one static Go binary with an embedded React app, SQLite in WAL mode with FTS5 full-text search and an in-process vector index, all backed up by copying a single `edition.db` file. A dedicated Web Worker syncs the front page, streams, hydrated full-text articles, and the Saved queue into IndexedDB, so the app is offline-first — readable on a plane, with changes reconciling on reconnect. Mobile ships as an installable web app with compact five-line cards, configurable swipes, and zero push notifications.

Deployment and identity are self-hosted end to end: Docker Compose, loopback or Tailscale HTTPS, first-run browser onboarding, WebAuthn passkeys (Face ID, Touch ID, security keys), and RFC 8628 device-code login for CLI tools. Migration paths respect incumbents — FreshRSS SQLite import including read state and stars, standard OPML 2.0 in and out. AI is strictly optional: feeds, full-text search, and read-it-later work with no API key; a "LunaRoute" key unlocks the AI features (front-page editions, briefings, topic discovery, Previous Coverage).

The whole page is an argument for a particular shape of personal software: single-tenant, single-file, owned, fast, and quiet by default.
