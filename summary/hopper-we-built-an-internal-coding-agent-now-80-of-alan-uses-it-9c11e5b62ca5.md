---
url: https://medium.com/alan/hopper-we-built-an-internal-coding-agent-now-80-of-alan-uses-it-9c11e5b62ca5
title: "Hopper: we built an internal coding agent. Now 80% of Alan uses it."
author: Tim Petricola
date_fetched: 2026-12-01
date_published: 2026-10-15
topics:
  - coding-agents-and-frameworks
  - mcp-and-tool-protocols
---

Alan built Hopper, an internal AI companion that started in spring 2026 as a codebase Q&A tool and grew into a company-wide agent platform. Sessions run in the cloud, continue from web, Slack, Linear or GitHub, and their outputs outlive the conversation. Today 80% of Alaners use it and 25% of merged pull requests come from it.

The key design bet is **one agent, not one per job**: a single agent loop whose jobs differ only in context, tools, skills and connectors. Hundreds of tool definitions would wreck tool selection, so the agent sees just two tools — one to search the catalog (filtered by permissions) and one to call what it finds. Everything goes through a single MCP Gateway that controls visibility, approval and credential choice per call.

Sessions are the unit of work, shared by default under Alan's radical-transparency norm. What they produce outlives them: PRs, issues, Notion pages, and two native artifacts — **sites** (hosted interactive pages with anchored comments; 1,700+ created, many replacing specs) and **dashboards** (saved SQL with visible queries, refreshed without a model in the loop).

Permissions are designed from day one: one model for everything, the agent acting as the *current* actor resolved by the Gateway (never the session owner), credentials kept server-side, and the whole execution path built toward French HDS health-data certification — which already restricts which models they can use. In October they moved the agent loop out of the sandbox into the backend, halving median time-to-first-response. Open problems: measuring value beyond PR share, organizing 1,000+ sites a month, and how far sharing should extend.
