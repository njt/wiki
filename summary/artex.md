---
url: https://github.com/BaaRai/ARTEX
title: "ARTEX — Autonomous penetration testing that keeps its receipts"
author: BaaRai (racem_m3lm)
date_fetched: 2026-12-14
date_published: 2026 (v0.7.1 current)
topics:
  - coding-agents-and-frameworks
  - security-and-sandboxing
---

ARTEX is a self-hosted, LLM-driven penetration-testing platform written in Go (~149k lines of non-test Go across ~1,240 files), with a Next.js UI embedded into a single binary and PostgreSQL as the only external dependency. It is not a chat wrapper around a scanner: a planner decomposes a goal into intents, workers claim and execute them with real tools (nmap, nuclei, sqlmap, ffuf, a Kali toolchain), and results are written back into two linked graphs.

The core architecture is a dual-graph design. A shared **asset graph** (`companies`/`assets` tables) is the program-owned source of truth for what exists — root_domain → subdomain → service → endpoint, deduplicated by code, with agents only submitting raw observations. A per-task **exploration graph** (`exploration_nodes`/`exploration_edges`) records the reasoning: goal/intent/fact/finding/hint nodes joined by `spawns`/`derived_from`/`yields`/`proves` edges. `exploration_anchors` ties the two together, powering asset test coverage. The engine is event-driven: graph changes wake the (debounced) planner, workers claim intents from a frontier queue, write-back triggers the next round until `prove_goal` closes the task.

The distinctive claim is evidence: a recording MITM proxy with a generated CA traces every Bash/HTTP tool call, a browser extension captures authenticated sessions, and findings are `verified` only when bound request/response proof and verbatim evidence quotes support them. A retester agent re-runs findings for a fix-verification loop.

Autonomy has heavy braking: interception gates with argv-prefix approval rules parsed with a real shell grammar (mvdan.cc/sh), scope and target gates, token/turn budgets with a wrap-up reserve, a target noise governor (rate limits, backoff, caching), and an on-by-default untrusted-output boundary that frames tool results between nonce-tagged markers. Workers run in per-task sandbox containers with an egress proxy enforcing scope; the README documents its own residual risks candidly (shared-browser same-UID token exposure, Linux `--no-sandbox` Chromium).

Long-run memory is handled by a cold-digest compaction system (`agent/coldgraph.go`, `agent/compaction.go`): pure graph algorithms fold blocks of nodes inactive for ≥6 planner rounds into LLM-generated digest nodes, tiered minor/major compaction with commit-time liveness rechecks. An experimental Dreamer proposes memory consolidations from exact excerpts; workers can search each other's execution traces, so un-formalized observations stay reusable.
