---
url: https://news.ycombinator.com/item?id=50941287
title: "Show HN: Whiteboard – Turn PRs into Interactive RFCs"
author: devdotfast co-founders (Whiteboard)
date_fetched: 2026-12-24
date_published: 2026-12-24
topics:
  - ai-code-review
  - specifications-as-the-product
---

A Show HN launch by the co-founders of Whiteboard (whiteboard.build), a cloud tool that turns pull requests into "visually rich, interactive RFCs" — diagrams and videos of software architecture that zoom down to the line-by-line diff. They position it as similar to internal review tooling at Anthropic, and cite Mitchell Hashimoto's "whiteboard test" (could you whiteboard your system and defend its design decisions?) as the motivation.

The tool is a rebuild of their earlier open-source desktop app: they found people used it to understand coworkers' changes — including code shipped by less technical teammates like FDEs and PMs — so they moved it to a multiplayer cloud product. Agents integrate via a CLI or MCP to push traces and verification evidence alongside the code, then sketch an interactive walkthrough (or a hosted agent builds it). Two governance rules: diagrams must link to the code underneath, and claims about requirements or design decisions must link to evidence sources, like the instructions given in the session.

Use cases they cite from early users (Brilliant, Fieldguide): connecting user impact to code by scrubbing a user-session video against the codepath, reviewing contributions from non-engineers, and digest-style living documentation of fast-moving codebases. The lone comment quoted in the raw source asks the sharp question: how does a tool like this let you judge correctness of a large PR, and what happens to decades of software principles designed to prevent costly mistakes?
