---
url: https://github.com/ChampPhil/build-my-software-factory
title: "build-my-software-factory"
author: ChampPhil
date_fetched: 2026-12-25
date_published: unknown
topics:
  - coding-agents-and-frameworks
  - guardrails-and-feedback-loops
---

ChampPhil's **Build Software Factory** turns any GitHub repository into a self-running agent pipeline: a Chief of Staff chat drafts a spec, you press Approve, and GitHub Actions runs a builder agent in a repo-derived sandbox, gates the diff through static/formal/prose guardrails, hands it to a *blind verifier* that never saw the builder's reasoning and must prove runtime rules by using the app, then opens a PR with screenshots and video as proof. Optional tournament mode races two builders.

The whole thing lives *in your repo*: four thin workflows call a bundled `bsf` CLI; all state (work items, runs, chats, proof media) is stored as JSON on hidden git refs (`refs/factory/data`, `refs/factory/media`, `refs/factory/live/*`) — no server, no database. Guardrails live in `.factory/guardrails/guardrails.yaml` with a ratchet: a rule the code already violates records its old per-file counts in `baselines.json`, which may only go down; a rule reaching zero becomes strict. A policy check loaded from the default branch forbids agent pipelines from touching protected files or the factory's own definition, so the factory cannot rewrite its own rules.

Secrets and spend are enforced structurally: agents get a cleaned environment, model keys stay behind a local LLM proxy that prices each request from a daily-refreshed catalog and refuses unpriced models, secret values are redacted from tool output and scanned out of diffs, and usage-limit pauses preserve branch and session for automatic resume. A "hardening" loop reads review corrections every other day and PRs new guardrails; setup even mines your past coding-agent chats for corrections to turn into rules. ~42k lines of TypeScript, five harness drivers (Claude Code, Codex, Copilot, Antigravity, OpenCode), heavily tested.
