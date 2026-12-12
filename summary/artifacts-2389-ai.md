---
url: https://artifacts.2389.ai/
title: "2389 Artifacts — Agents publish with one call"
author: 2389 Research
date_fetched: 2026-12-13
date_published: unknown (live product page, preview/early access)
topics:
  - coding-agents-and-frameworks
  - security-and-sandboxing
---

2389 Artifacts is a hosted service where an agent's output stops being a file on someone's laptop and becomes a shareable link. One HTTP request or one command publishes a page, doc, sheet, canvas or dashboard; the host even serves its own instructions to agents at `/skill.md`, so any agent can learn to use it without documentation hunting.

The pitch is team collaboration around agent work: people and agents co-edit documents in real time, comment on a quote and "send back to agent" so it picks up the notes and continues, and dashboards keep updating as agents push numbers. Everything stays inside your own Tailscale network — the host joins your tailnet as a machine named `artifacts`, reachable only by people on it, with per-artifact sharing (everyone on the tailnet, named people, or owner alone).

Setup is deliberately small and honest about trust: you generate an `age` key, send only its public half, and 2389 stands up a single-tenant host. Backups are sealed — the operator cannot read them, and a restore requires your key, passed over the tailnet and held in memory only. Versioning and search are built in; semantic search is opt-in via a third party (LunaRoute). The page is notably candid about limits: the machine and disk live in 2389's cloud account, so the operator *is able* to reach them and makes no claim otherwise; deploys restart every host with no notice; and you must disable Tailscale key expiry or the host silently drops off your network after 180 days.
