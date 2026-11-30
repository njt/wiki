# Edition (obra)

Jesse Vincent's Edition is a single-user, self-hosted RSS/Atom reader built as an "attention firewall": it clusters every news event's coverage into one story card with a neutral multi-source briefing, learns what you want more or less of, and dims — but never hides — what you don't. It matters to this wiki as a case study in how to build an honest AI pipeline on top of a one-file SQLite database, where every probabilistic step (clustering, topic assignment, ranking) is gated, throttled, and reversible rather than autonomous.

---

## Architecture

One static Go binary with an embedded React/TypeScript SPA, ~19K lines of Go under `internal/`. No external services except the LunaRoute LLM gateway. Everything else lives in one `edition.db` SQLite file (pure-Go `modernc.org/sqlite`, `CGO_ENABLED=0`) in WAL mode with a serialized single writer and concurrent readers.

- **`internal/jobs/queue.go`** — a durable job queue *inside* SQLite. Claiming is a single `UPDATE ... RETURNING` that runs on the write pool, whose one connection serializes claims, so multiple workers can never grab the same job. Dedupe keys make enqueues idempotent via `ON CONFLICT DO NOTHING`; failures retry with exponential backoff (1s base, 1h cap) and dead-letter after 5 attempts. Nine job kinds form the pipeline: hydrate → embed → story_cluster → cluster_overview, plus topic_assign/topic_discover/topic_backfill, rank_refresh, edition_generate.
- **`internal/clustering/story.go`** — the heart of the product. For each new article it gathers up to 10 candidates from three sources (link overlap, cluster centroids, raw vector search), presents them to a small "decider" model with a calibrated yes/no question per candidate ("would a reader treat this as another take on the same item, not merely the same broad industry?"), and merges above a probability floor. Candidate slots are reserved per source (4/4/2) so noisy link overlap can't starve vector matches.
- **`internal/db/vectors.go`** — a hand-rolled in-process vector index. Embeddings live as little-endian float32 BLOBs in SQLite; the index keeps each (model, dims) bucket in memory as a contiguous **int8-quantized slab**, scans it for top candidates, then **reranks those candidates against the exact float32 blobs** pulled back from SQLite. Database truth always wins on reconciliation — an in-memory upsert never bypasses the DB check.
- **`internal/ranking/ranker.go`** — the attention firewall's score: `2.0*affinity + exp(-age/36h) + 0.35*log(distinct_feed_count)`, with affinity built from explicit +/− votes (90-day half-life), topic votes, and embedding similarity to previously rated articles.
- **`internal/clustering/overview.go`** — neutral overviews are generated as Markdown, rendered via goldmark, and sanitized with a bluemonday UGC allowlist before persisting. `internal/service/prompts.go` stores per-key user prompt overrides; a saved override identical to the default is deleted, and empty overrides fall through.

## Key techniques

- **Incremental centroid merging.** Each cluster's centroid is updated as `old*count + new / (count+1)` then renormalized, inside the same transaction that attaches the article — no re-embedding, no batch reclustering for growth.
- **Two-stage thresholding instead of one.** Cosine similarity (0.72) is only a cheap *recall* filter; a small calibrated model (`pplx-decider-v1.3`) makes the actual merge *decision* at 0.70 probability. Precision comes from the LLM; recall from vectors.
- **Overview refresh throttling** (`ShouldRefreshOverview`): regenerate at 2, 4, 7, 12 articles, then every 5 more — a cost curve that keeps briefing quality roughly logarithmic in coverage without burning LLM calls on every join.
- **Single-writer-as-mutex.** Rather than fighting SQLite concurrency, Edition leans into it: the one write connection serializes both queue claims and cluster mutations, which makes the clustering code trivially correct without application-level locks.
- **A benchmark CLI for your own data.** `cluster-eval` runs embedding/decider model combinations against your real imported feeds and writes an HTML comparison report — the project treats its own thresholds as tunable hypotheses, not constants of nature.
- **Everything's thresholds are env-configurable** (`EDITION_STORY_SIM_THRESHOLD`, `EDITION_DIM_THRESHOLD`, …), and all AI jobs pause cleanly when no API key is set — the deterministic reader still works offline.

## Design decisions

- **SQLite-only, no pgvector.** The int8-quantized in-memory slab plus exact reranking is what a ~10K-article personal corpus needs; it sacrifices the distributed-scale story entirely for one-file backup and a CGO-free build. Notably it stores *full float32* in the DB and quantizes only the index — approximate search but exact final scoring.
- **Dim, never hide.** Soft-dimming sets a rank state without touching `read` status or removing rows; chronological mode shows dimmed items muted. This is the product's core stance against algorithmic feeds: the model may reorder, never delete.
- **Prompts as configuration, not code.** Every pipeline prompt is user-editable through the settings UI with defaults recoverable — treating prompt text as a durable, versionable product surface rather than a hidden constant.
- **Neutral overview as the artifact.** Instead of an AI "summary of your reading," the LLM's job is synthesis across *competing sources* of one event, sanitized and attributed — an editorial rather than personalizing role for the model.

Weak spots worth naming: clustering is append-only (wrong merges are never revisited except by a manual `recluster` run), and quality hinges entirely on one third-party gateway (LunaRoute) staying up and its model names staying valid.

## Comparison notes

- This is a direct build of **[[The GUS Stack — Go, Unix, SQLite]]** philosophy: one binary, one file, backup by `cp`, and it shows the pattern working when the app adds a real AI pipeline on top. Compare [[SQLite Is All You Need]].
- Its hand-rolled quantized-slab-plus-rerank index is a working counterexample to [[RIP Vector Database]] and [[Just Brute-Force Embeddings]] — at personal-corpus scale, brute force over an in-process slab *is* the vector database, and [[Binary Vector Embeddings Are So Cool]] points the same direction.
- Versus [[Timetattle]] and other [[Personal Agents]] tools: Edition applies agent-style intelligence to *consumption* rather than action — small calibrated yes/no models doing triage at scale, echoing the "cheap decision model" pattern in [[Introducing System One Models and Jev]], but constrained so no AI step can destroy user data (dimming never marks read; job failures leave rows untouched).

---
*Sources: [[raw/edition]], [[summary/edition]]*
*Last updated: 2026-12-01*
