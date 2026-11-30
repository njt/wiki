---
url: https://entire.com/about
title: "The Git Forge for Agent-Human Collaboration"
author: Entire
date_fetched: 2026-12-01
date_published: unknown
topics:
  - coding-agents-and-frameworks
  - agent-memory-and-context
---

Entire's about page pitches a new, Git-compatible source-control forge built for the agentic era. The founding claim: traditional forges (GitHub et al.) store code but not the *why* — prompts, decisions, and agent sessions vanish, forcing agents to re-derive context every session and drowning human reviewers in agent throughput.

Four pillars, each mapped to a named failure of existing infrastructure: (1) **Intent capture** — prompts, decisions, and agent sessions (Claude Code, Codex) are kept alongside every commit, with checkpoints traceable to the session that produced the code; (2) **Review at agent scale** — custom evals flag errors so reviewers focus where it matters, replacing the PR with "Trails" where agents loop until evals go green; (3) **CI at agent speed** — builds and tests start the moment an agent pushes, no queues; (4) **Distributed scale** — a decentralized network for thousands of agents cloning and pushing at once, benchmarked by their open-source `forgemark` Git benchmark, hosted in EU, India, US, Singapore, Brazil.

The standout technical piece is **entire-brain**: prompts, model responses, and tool calls combined with a code graph to turn the repo into "a continuously updated multi-agent brain." Agents query the graph for relevant files, symbols, and decisions instead of reading whole repositories — claimed up to 71% token reduction, outperforming Graphify on retrieval benchmarks. Paired **entire-search** does symbol-aware code search beside semantic search over sessions and commits; in their benchmark, agents with search answered 81 of 90 history questions vs 70, using under half the tokens. Secrets are detected and redacted before storage, sensitive data claimed never to leave the machine. SOC 2 Type II audit in progress.
