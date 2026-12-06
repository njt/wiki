---
url: https://obra.github.io/edition/
date_fetched: 2026-12-06
---

# Read all your feeds without drowning in them.

Edition turns overlapping RSS feeds into a dated front page and cited story briefings, built for keyboard speed and offline reading.

## From daily overview to the original reporting.

Start on your Front Page, skim cited multi-source briefings, expand any article inline in clean prose, or define your own topic streams in plain English.

## Tune what rises. Keep the timeline honest.

### Quiet recurring noise without hiding history

Mark a post, story cluster, or whole topic More or Less. Stories you tune down fold to a quiet one-line muted strip without marking themselves read, so deal roundups or noisy beats stay out of your way.

### Switch to chronological order in every stream

All Unread, topic streams, and individual feeds open in ranked order by default and switch to pure chronological order in one click (or `r`), keeping muted items visible in chronological place.

### Classic Google Reader keyboard speed

Summaries open inline as one continuous river with no accordion jumps. Move through dozens of stories and expand source reporting without lifting your hands from the keyboard.

## Built for phones, tablets, and flights.

### Offline-first background sync

A dedicated Web Worker syncs your latest Front Page, streams, hydrated full-text articles, and Saved queue into IndexedDB. Open Edition on a plane, read and mark stories done offline, and let changes reconcile automatically when you reconnect.

### Compact cards and configurable swipes

Mobile cards put crisp five-line previews up front with right-aligned thumbnails, clear bottom action controls, optional auto-mark-read on scroll, and swipe gestures you can map to Mark read, Save, or Less like this.

### Designed for iOS, iPadOS, and iPhone Duo

Install Edition to your home screen as a calm standalone web app with four-edge safe-area support, bottom tab navigation, and zero push notifications.

## One container. One SQLite file. Yours to run.

Host Edition on a laptop, home server, or private Tailscale node with no separate database server and no third-party account.

### Single Go binary and SQLite

Everything runs in one static Go binary with an embedded React app, SQLite in WAL mode, FTS5 full-text search, and an in-process vector index. Back up decades of reading history by copying `edition.db`.

### Passkeys, passwords, and device login

First-run browser onboarding protects new instances by default. Sign in with WebAuthn passkeys (Face ID, Touch ID, 1Password, or security keys) over HTTPS or localhost, and authorize CLI tools with RFC 8628 device codes.

### Bring years of archive history

Import categories, feeds, articles, read state, and starred favorites straight from a FreshRSS SQLite database, or move subscriptions freely with standard OPML 2.0 import and export.

### Works with or without AI

Read RSS feeds, search full text, and save Read It Later links with zero API key. Add a LunaRoute key whenever you want Front Page editions, multi-source briefings, topic discovery, and Previous Coverage.

## Run Edition on your own machine.

Requires Docker Compose and a feed URL. Keep it local on loopback or front it with Tailscale HTTPS for passkeys and mobile offline sync.
