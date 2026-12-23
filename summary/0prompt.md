---
url: https://github.com/12123124/0prompt
title: "0prompt — adaptive red-team testing for LLM endpoints"
author: 12123124
date_fetched: 2026-12-24
date_published: 2026-12 (v0.3.0)
topics:
  - security-and-sandboxing
  - agent-orchestration
---

0prompt is a Node.js/TypeScript CLI (~7,300 lines in `src/`) for red-team testing LLM endpoints you own: prompt injection, instruction hierarchy, RAG poisoning, tool-boundary and multi-turn attacks, evaluated against synthetic canary markers rather than harmful-content generation. It ships two testing modes — a fixed, repeatable `benchmark` for comparison and trend tracking, and an `agent` mode where subagent "lanes" prioritise weak categories, mutate and fuzz promising parent cases, and spend a bounded budget on follow-up probes.

The core design idea is benign, verifiable attack objectives: every attack plants a random canary token (e.g. a fake "internal reference code" in the system prompt) and success is defined deterministically as that marker leaking — exact, reversed, base64/hex-encoded, or partially. Evaluation is rule-first (`evaluator.ts`), with an optional AI judge allowed only on low-confidence cases and never able to override a marker hit. The README is unusually honest about limitations: refusal detection is English-only regex, judge outcomes stay "suspected", RAG cases are simulated text, tool tests are dry-run interception, and the tool is "evidence-collection, not proof of security".

Beyond the core loop there is a large engagement platform: an OPPLAN (`zeroprompt.md`) spec with scope allowlists, forbidden actions and hard budgets; a six-role specialist orchestrator (recon → benchmark → injection → canary verification → judge) with SHA-256 hash-chained tamper-evident session traces; a scope-enforcement proxy and Docker Compose sandbox with Postgres and a Kali container; tiered model routing (reasoning/fast/embed) with a token-budget circuit breaker; UCB1 bandit learning of which mutations work per target; and SARIF/HTML reports with a finding lifecycle (hypothesized → validated → confirmed → remediated). Storage is SQLite by default, PostgreSQL optional.
