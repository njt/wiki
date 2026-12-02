---
url: https://github.com/kana-ai/edgar
title: "EDGAR — An AI engineer that takes a card from your tracker to a reviewed pull request"
author: Kana (kana-ai)
date_fetched: 2026-12-03
date_published: 2026 (ongoing; early releases)
topics:
  - coding-agents-and-frameworks
  - security-and-sandboxing
---

EDGAR is an open-source (Apache-2.0, TypeScript on Bun, Postgres-backed) autonomous engineering agent from Kana. It reads a card from a tracker, works out what to change, and opens a pull request that has passed the project's checks and an internal review; a human merges, always. It runs on your own server, works with whatever coding agent you already use (Claude Code, the Claude Agent SDK, Codex), and keeps all state in one Postgres database.

The pipeline is a fixed staged workflow: Triage → Plan → Checkout → Implement → Verify → Review → Pull request → CI → Merge-and-deploy wait. Each agent stage is a separate session in its own sandbox, and each step is persisted in Postgres before the next begins, so a run survives crashes and resumes where it stopped. When any stage is stuck, EDGAR stops and asks a person one clear question rather than improvising; it never merges its own PRs, and waits up to 14 days for a human.

Under the hood it is a durable execution engine (leases, fences, outbox, owed writes, spend caps, a reaper) wrapped around pluggable agent runtimes, with an unusually serious containment story: every agent session runs as a dedicated OS user inside a systemd unit with per-property hardening, a shell-lexer-guarded root launcher, an allow-listing model proxy that meters token spend per session and run, and pgvector-backed recall memory explicitly framed as data, not instructions. Configuration is a plain, git-tracked workspace folder (`edgar init`) rather than a hidden database.
