---
url: https://blog.railway.com/p/railway-express-release
title: "Railway Express: Give the Agents the Whole Cloud"
author: Railway (company blog)
date_fetched: 2026-12-25
date_published: 2026-12 (December 2026)
topics:
  - coding-agents-and-frameworks
  - security-and-sandboxing
---

Railway launches Express, a platform release built around giving each coding agent a **Virtual Production Environment (VPE)** — an isolated, running fork of the services in a Railway project (web server, worker, Redis, Postgres) where the agent can build, test, ship, observe and fix changes across the whole stack, not just a code sandbox or a repo checkout.

The framing argument: agents are bottlenecked by infrastructure "made for humans working at human speed" — sandboxes for code, single staging environments contended over by coworkers. Railway's answer is per-agent forks of production plus a five-stage loop (Build and Test, Preview and Review, Rollout and Rollback, Observe and Scale, Secure and Automate) wrapped in the Railway Agent, callable from the dashboard, Slack/Discord, or from coding agents like Claude Code and Codex.

Supporting pieces: prepared dev environments with hot caches for each repo, in-product review surfaces (browser preview, diffs, CI status, Autofix), progressive rollouts with feature flags and health checks, RailQL (a telemetry query language for agents needing "high-definition data"), scheduled Railway Automations, Guardrails policies, expanded SSO/SCIM, and an agent-driven red team ("Railway Lockpick powered by Claude Mythos").

Economics are a headline: per-minute compute billing with a 20-minute, 1 GB, 30%-CPU task priced at ~1.5 cents — "a hundred tasks for $1.50" — with model tokens billed at provider rates, no markup. Data-volume forking is not yet supported (databases start empty), and environment forking is in beta with existing users migrating by early 2027. The essay closes with the thesis that every knowledge worker becomes a "Citizen Developer" working safely on real production systems.
