---
url: https://blog.jonudell.net/2026/12/24/cross-agent-components/
title: "Cross-Agent Components"
author: Jon Udell
date_fetched: 2026-12-29
date_published: 2026-12-24
topics:
  - agent-architecture
  - coding-agents-and-frameworks
---

Jon Udell extends his old loose definition of a software component — "a reusable wrapper for logic and behavior that's otherwise written from scratch" — to the agentic stack, arguing that coding-agent harnesses, sessions, subagents, and models have all become pluggable components. The vehicle is Bram, his GUI that wraps four harnesses (Claude Code, Codex, Antigravity, OpenCode) interchangeably, one click to switch when one provider runs out of quota or you want adversarial review from a different agent.

The mechanics he describes: a SQLite engine indexes four buckets of context (GitHub issues, git commits, Worklist items, and each agent's own session files), so any agent can search what any other has done before planning new work. Sessions belonging to different harnesses can be grouped so a successor agent inherits the spec, the changes so far, and the tail of the predecessor's transcript. Bram also pushes **intentional compaction** — proposing a new session before autocompaction, with a brief the user can edit and an ADR-mining pass ("Look for decisions") that turns the old session's judgment calls into architectural decision records carried forward as tasks.

Subagents get the component treatment too: Bram surfaces their transcripts in tabs so the operator can spot-check the subcontractors before a wrong approach hardens. He closes on models as the final pluggable layer, noting that the effective tool is a harness+model pairing — Antigravity+Sonnet is not Claude Code+Sonnet — and that harnesses, models, and now sessions have "joined the repertoire" of reusable components.
