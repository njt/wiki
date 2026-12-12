---
url: https://github.com/obra/feedback
title: "Feedback"
author: Jesse Vincent (obra)
date_fetched: 2026-12-13
date_published: 2026-12-09
topics:
  - personal-agents
  - specifications-as-the-product
---

Feedback is Jesse Vincent's standalone, single-user Docker appliance that turns your logged-in social feeds back into RSS. It runs real headed desktop Google Chrome inside a virtual desktop (Xvfb + fluxbox + x11vnc + noVNC), and a pure-Go daemon connects to that Chrome over loopback CDP to passively capture the structured JSON API responses the sites already send — for X (Following, Lists, Mentions, Bookmarks, Profiles, Searches), Threads, and LinkedIn (off by default). You sign in manually once through a browser-based VNC view, 2FA and captchas included; after that the container exports rich Atom 1.0, JSON Feed 1.1, and OPML 2.0 feeds for any reader.

The design bet is that the most durable scraping interface is your own real browser session. No `--headless`, no `--enable-automation`, `navigator.webdriver === false`, a persistent Chrome profile volume, and randomized human-like polling intervals. Capture pauses automatically whenever the VNC browser view is open, and any 401/403, login redirect, or checkpoint trips a per-platform circuit breaker that stops retries and emits an alert entry into a status feed linking straight back to the login screen — human-in-the-loop recovery built into the failure path.

Everything else is defensive plumbing done carefully: an SSRF-hardened unshortener and media cache (SHA-256 content addressing, LRU eviction), self-thread unrolling with a two-minute settle window, `ETag`/`304` support, and a single exposed port (8090) with bcrypt admin auth, a constant-time feed path token, and a same-origin-checked noVNC WebSocket proxy. The repo also ships its full `docs/superpowers/` design spec and task-checkbox implementation plan, explicitly written to be executed by subagent-driven agentic workers under strict offline TDD.
