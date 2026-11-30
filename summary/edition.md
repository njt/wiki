---
url: https://github.com/obra/edition
title: "Edition — a self-hosted RSS reader as an attention firewall"
author: Jesse Vincent (obra)
date_fetched: 2026-12-01
date_published: 2026 (open-source project, MIT)
topics:
  - personal-agents
  - databases-and-data
---

Edition is a single-user, self-hosted RSS/Atom reader written by Jesse Vincent (obra) whose stated goal is to be an "attention firewall" rather than an engagement machine. It ships as one static Go binary with an embedded React/TypeScript SPA, backed entirely by pure-Go SQLite (`modernc.org/sqlite`, `CGO_ENABLED=0`) in WAL mode — one `edition.db` file, no external database server, backup by file copy.

The interesting machinery is a background AI pipeline that runs on a SQLite-backed job queue inside the server process. Incoming articles flow through readability hydration, embedding (Qwen3 embeddings via the LunaRoute gateway), story clustering, neutral multi-source overview generation, topic classification, and affinity ranking. Story clustering is a three-signal candidate funnel — shared/canonical link overlap, cluster-centroid vector similarity, and raw article-to-article vector search — with an LLM "decider" making calibrated yes/no merge calls above a cosine floor (0.72 similarity, 0.70 decide threshold). Clusters keep an incrementally merged centroid, and overviews regenerate on a throttled schedule (2, 4, 7, 12 articles, then every 5).

Instead of an engagement-optimizing feed, Edition ranks by affinity learned from explicit +/− feedback with a 90-day half-life, boosts multi-source corroboration and recency (36-hour age half-life), and soft-dims disliked items below a −0.35 threshold — dimmed items stay unread and visible in chronological mode, so nothing is ever hidden. Custom topic streams are defined by a name plus a natural-language clustering prompt, making prompts a user-editable product surface (overrides stored per key, default prompts restorable). Ops niceties include FTS5 full-text search, an in-process int8-quantized vector index with exact float32 reranking, a `cluster-eval` command that benchmarks embedder/decider model pairs against your own feeds, and FreshRSS/PostgreSQL migration tooling.
