---
url: https://gdb-engines.com/blog/how-neo4j-built-a-graph-database/
title: "How Neo4j built a graph database in 20 years and 10 weeks"
author: Marc (GDB-Engines maintainer)
date_fetched: 2026-12-03
date_published: 2026-11-xx (Nov 2026)
topics:
  - agent-coding-workflow
  - databases-and-data
---

A GDB-Engines write-up of Neo4j's Relate, an open-source embedded, in-memory Rust property graph database for AI agent memory and sandboxes, released in November 2026 as an experimental product — built in roughly ten weeks by a team leaning heavily on coding agents.

The piece frames Relate as a strategic response to swyx's Latent Space quip that graph memory "probably fits in a single file" and to the drift of developer first-contact away from installed servers toward whatever embedded database an agent tool ships as a default. Eifrem's platform-fit thesis — Oracle/client-server, MySQL/web, Neo4j+MongoDB/cloud, agents next — supplies the "why now": cannibalisation beats never being in the funnel at all.

The engineering story is the real payload. Of Relate's first 453 public commits, 365 (81%) list an AI co-author; ~560 Architecture Decision Records were written in under three months, with accepted records never edited and superseded by new ones; a 665-line AGENTS.md sets guidance while deterministic checks do enforcement. Test expectations are verified against a real Neo4j so a model-written implementation can't self-confirm against model-invented expectations. Design clearly borrows from neighbours (Kuzu's CSR adjacency and columnar Parquet snapshots, DuckDB's embedded feel, Memgraph's parallel index build), and model routing moved from pinned Kimi K3 to an open-weight GLM router on Fireworks. A proposed "night shift" would give agents 03:00–07:00 Berlin time for backlog autopilot, but it has never shipped. The author's conclusion: agents can rebuild what took Neo4j seven years of pre-open-source development in ten weeks, so what separates databases now is expertise, brand, and user base — and the long-term implication is task-scoped databases built just-in-time by agents.
