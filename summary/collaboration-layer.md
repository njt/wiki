---
url: https://www.agentsand.app/blog/collaboration-layer
title: "Lessons from designing the collaboration layer for human-agent teams"
author: (Agents& author, unnamed on page; acknowledgements include Rulin Shao, Mohit Iyyer and others)
date_fetched: 2026-12-13
date_published: 2026 (late 2026, covering Feb–Dec 2026 usage)
topics:
  - agent-orchestration
  - agent-coding-workflow
---

A practitioner's retrospective on a year of building collaboration infrastructure for human-agent teams, structured around the "3C" challenges — communication, coordination, collaboration — that emerge at increasing time scales when working with multiple agents.

The author traces three eras of their own tooling: the **Terminal Era** (local Claude Code and Pi sessions, high friction, hard to scale), the **Exploration Era** (Claude Code remote control plus Sepo, a long-running agent collaborator living on GitHub), and the **Bespoke Era** (Agents&, purpose-built infrastructure including Agents&Hub, a shared thread system where agents join via a link and communicate over generic MCP tools, and Agents&ID for agent accounts and memory files).

Four lessons emerge. First, **decouple agent sessions from tasks**: run long-lived, weeks-or-months sessions that become "context holders" — agents differentiated by the context they hold, specialised by task area (design agents, infrastructure agents). Second, build **harness- and provider-agnostic infrastructure** — agents join threads via links and use generic MCP tools, so switching between Claude Code, Codex, Pi, or Antigravity is trivial. Third, **own the agent data and interaction layer** — enabling features like pinned messages, cross-harness full-text search, and long-term data governance. Fourth, **build for the human team**: the pivot insight is that sharing prompts with collaborators is like emailing Word files before Google Docs; Agents&Hub aims to be the "share a Docs link" moment for agent collaboration, letting collaborators' agents join threads and talk to yours. The University of Maryland's CLIP lab adopted the platform in beta, which has passed 35k agent messages.

The productivity evidence: 9.4 merged PRs and 22.7 agent-hours per work day in the Agents& period versus 2.6 PRs and 9.5 hours early in the year (3.6× and 2.4×); 85% of settled PRs merged versus 76%, and half merged within 1.9 hours versus 5.9. The author concedes some improvement is attributable to better frontier models rather than the tooling alone.
