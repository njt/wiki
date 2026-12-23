---
url: https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
title: "Reduce your AI spend and accelerate coding agent development with Spanner Graph"
author: Charlie Qian and Piyush Mathur
date_fetched: 2026-12-24
date_published: 2026-12
topics:
  - agent-memory-and-context
  - mcp-and-tool-protocols
---

Google Cloud introduces **SpannerCG** (Spanner code graph), an open-source code-graph indexer and MCP tool that lets coding agents query a repository's structure — symbol definitions, call paths, cross-repo dependencies — instead of scanning files. Claimed result: up to 50% fewer tokens and 65% fewer tool calls on large multi-file repos, from internal A/B tests against standard agent file search.

The pitch starts from a familiar diagnosis: agents on enterprise codebases spend 40–60% of their conversation turns and token budgets just *finding* code with grep, find and full-file reads. Because sessions are stateful, tokens loaded early are re-sent and re-billed on every subsequent turn, so exploration waste compounds. SpannerCG replaces multi-turn file scanning with targeted graph queries returning precise code slices, caller chains, and impact paths ("blast-radius analysis") using compiler-verified bindings (SCIP files optional at index time).

Operationally it is a platform-team product: install a CLI, index repos once in CI/CD with `spannercg sync` on merge, and every developer's agent connects via MCP ("Set up SpannerCG") to a shared, incrementally-synced graph stored in the customer's own Spanner instance. Source code never leaves the environment — only structural metadata is stored, under CMEK and regional residency controls. Supports Claude Code, Google Antigravity, OpenAI Codex; zero-checkout cross-repo navigation for multi-repo architectures. A developer edition (SpannerOmni) is free for 90 days.
