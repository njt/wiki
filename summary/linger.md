---
url: https://github.com/simplexai-labs/linger
title: "Linger — open-source personal agent with a local Claude-class brain"
author: SimplexAI Labs
date_fetched: 2026-12-13
date_published: 2026-12 (active development, 0.2.x releases)
topics:
  - personal-agents
  - local-and-open-source-inference
---

Linger is an open-source personal agent ("Another Me") that runs a large MoE
model locally on consumer hardware — a 125B model on a 12 GB GPU — and acts as
a persistent, proactive sidekick: it reads your inbox back through months of
history to build a personal wiki, watches mail and calendar to decide what
deserves your attention, and delegates long work to background copies of
itself. All memory, sessions and files stay on your disk; cloud models join
only when asked.

The repo is a large pnpm/Go monorepo: a Go TeamHub server (Postgres 17, River
jobs, 155-command agent CLI), a Node 26 node-services layer (Hono, Yjs/Hocuspocus
documents, the memory and LLM-wiki pipeline), a Go Computer Daemon per machine
(SQLite event ledger, outbound-only WebSocket), an Electron desktop shell, and
a React 19 web app. Inference comes from PolyStrata, the sibling MoE engine
that keeps hot experts on GPU and the rest in RAM/SSD, plus BasinKV sparse KV
offload for 128K–256K context on 8–24 GB cards and Apple Silicon.

Standout engineering details: a two-level memory design (shared typed personal
wiki + per-agent conversation memory) where the app, not the model, writes the
change log and enforces section-level edit contracts; a Meta/AlterEgo
delegation model where background tasks can never talk to the user; a
`team.md` file as a multi-agent coordination protocol; and adaptive model
concurrency scheduling that probes BYOK endpoints and llama.cpp slot counts in
the background.
