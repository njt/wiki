---
url: https://ajaychavda.com/blog/offload-the-commands-not-the-agents
title: "Offload the Commands, Not the Agents"
author: Ajay Chavda
date_fetched: 2026-12-13
date_published: 2026
topics:
  - personal-agents
  - agent-orchestration
---

Ajay Chavda responds to Dmitry Kudryavtsev's self-hosted software development factory with his own, and deliberately inverts every design decision. Where Dmitry moved agents into isolated VMs off his laptop, Chavda keeps agents on his desktop and offloads only the expensive *commands* — builds, tests, lints — onto six old PCs.

The core mechanism is a bash wrapper that shadows `go` on PATH: every build, test and vet call is routed by weight (heavy vs light modules), reserved against per-host memory budgets, and shipped over SSH to the least-loaded build server, with rsync'd worktrees, reverse tunnels for local database ports, and output copied back. 93,500 commands sent since late October; median 0.6s sync overhead; the desktop hasn't frozen since. Alongside this sits a full pipeline (sharpen → plan → execute → review + forge → gated ship) run in herdr lanes, with Opus reviewers told to assume the diff is broken, a "disprove" pass on critical findings, and exit-code shell gates instead of agent claims.

On security he is candidly behind Dmitry: agents run as his own user with his keys, web-reading timers could be hijacked, and the build farm is a flat network — three weaknesses he names and plans to copy Dmitry's fixes for. His closing heuristic: if your problem is RAM and test time, offload commands; if your problem is trusting agents with keys, isolate the agents; you can do both.
