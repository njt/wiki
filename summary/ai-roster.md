---
url: https://joeysim.github.io/ai-roster/
title: "AI Roster"
author: Joey Sim
date_fetched: 2026-12-29
date_published: unknown
topics:
  - developer-tools
  - personal-agents
---

AI Roster is a macOS menu bar popover for tracking AI subscription account usage: it shows per-account usage bars, reset countdowns, and plan badges (Ultra, Pro Lite, Teams) pulled from provider responses, with the account closest to a limit sorted to the top. It supports multiple Claude, ChatGPT, and LunaRoute accounts in one list.

The feature set is practical rather than visionary: notifications at 70% and 90% of quota, views of used lanes, overflow, seven-day peaks and queues, and tokens by model. A five-minute refresh timer respects a four-minute per-account gap and backs off on HTTP 429 — politeness engineering against the providers' own rate limits.

Privacy posture is a selling point: credentials stay in the login Keychain, with no logging, telemetry, analytics, or third-party dependencies. Accounts connect through browser flows (Claude, ChatGPT) or an `lr_` key (LunaRoute); existing local logins import on first launch.
