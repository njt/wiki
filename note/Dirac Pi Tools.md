# Dirac Pi Tools

A standalone Pi package that ports selected tools from the Dirac agent into Pi as extensions — anchored file editing, AST inspection, review skills — but whose real weight is a set of infrastructure subsystems the README mentions in passing: a durable memory archive with explicit-only recall, dream-mode knowledge extraction, a curated wiki, and a statechart-driven durable workflow engine where agents author the workflow definitions themselves. It is a snapshot of one person's full agentic stack, ~23k lines of TypeScript running on Node's built-in SQLite with four npm dependencies.

---

## Architecture

Three layers, increasingly ambitious:

**Tool layer** (`extensions/`, thin wrappers over `src/`): `list_files` (breadth-first, mtime-ordered, 200-entry cap), `read_file`, `edit_file`, `search_files` (ripgrep), and `inspect_ast` (ts-morph-based `outline`/`implementation` for JS/TS only, reporting qualified names and refusing to resolve ambiguity arbitrarily). Each extension file is 30–400 lines; the logic lives in `src/`.

**Review layer**: the `code-review` skill fans a diff out to three isolated headless Pi processes (Standards, Spec, Adversarial Bugs), reports findings side by side and never merges them, requires a citation on every finding, and runs a lint/typecheck/test pre-pass first. `fresh_review` (`src/fresh-review.ts`) is the same idea as an extension tool: up to three parallel read-only workers spawned as `pi --mode json --print --no-session --no-extensions --no-skills --no-context-files --tools read,grep,find,ls`, with the prompt piped over stdin "to avoid exposing sensitive context in process arguments."

**Infrastructure layer**: `src/memory/` (ingest, store, semantic, hub, push, blobs), `src/wiki/`, `src/dream/`, and `src/jobs/` (daemon, controller, statechart, workflow engine), deployed as systemd units via `deploy/`. A hand-rolled statechart kernel (`src/statechart/core.ts`) — atomic/compound/parallel/final states, guards, assignments, effects — underpins both the job pipeline and the generic workflow engine.

## Key techniques

- **Stable line anchors** (`src/line-anchors.ts`): each file line gets a random 6-char ID (`A` + 5 lowercase, from `randomInt`, collision-checked). On re-read, `diffArrays` reconciles: unchanged lines keep their anchors, added lines get fresh ones. An LRU caps tracked files at 128. `edit_file` then requires every edit to address `ANCHOR§exact-current-line` — it validates ID uniqueness, exact line content, and non-overlap before splicing, renders a diff for interactive approval, and refuses to write in non-interactive modes. This kills the classic stale-line-number edit failure mode at the tool-contract level.
- **Chart pinning** (ADR 0001): agent-authored workflow charts are TypeScript modules with a fixed export contract (`eventTypes` JSON Schemas validated with ajv). The controller imports the chart once at launch and hashes the source (SHA-256); a hash mismatch after restart dead-letters the workflow rather than silently stepping a different graph. Workflow context must survive a JSON round trip — no closures, no Sets.
- **Closed effect vocabulary**: workflow charts can only emit `job.launch`, `job.stop`, `workflow.spawn`, `wake.deliver`, `notify.dead_letter`. Child workflows report terminal states via controller-generated `child.terminal` events. This keeps agent-authored graphs steppable by a deterministic daemon.
- **Deterministic dream extraction** (`src/dream/worker.ts`): transcripts are chunked at 12k chars (max 40 chunks), each chunk gets one tool-less model call returning a JSON array of extractions; code validates entry IDs exist in the chunk, kinds are enumerated, counts bounded, and retries once with the error fed back before persisting itself. The model proposes; the harness disposes.
- **Hybrid retrieval with generation-swap** (`src/memory/semantic.ts`): 1400-char chunks, 200 overlap, RRF fusion (k=60) over FTS5 + a local 384-dim embedder into Qdrant. Vector rebuilds run under a flock on a twice-daily systemd timer; a successful refresh deletes every superseded same-namespace collection, and a changed embedder identity forces a rebuild. The sidecar config file is validated hard (0600 perms, ≤64 KiB, model revision hash, dimension) — fail-closed, not best-effort.
- **Ingest as reconciliation** (`src/memory/ingest.ts`): session logs (Pi v3, Claude, Grok JSONL) are ingested with per-file SHA-256 fingerprints, duplicate-entry detection, symlink refusal, and strict size caps; a malformed record aborts the snapshot unchanged rather than partially committing.

## Design decisions

The through-line is **determinism around the model**. Anchors, chart pinning, dream validation, and sidecar checks all embody the same bet: let the model propose freely, but make every consequential write pass a mechanical contract. The cost is friction — edits must copy anchor-qualified lines verbatim, workflows dead-letter on source drift, and memory never recalls anything automatically (the human or agent must call `memory_search`, staleness is surfaced as a visible note rather than hidden).

Second bet: **fresh processes over shared context**. Review quality comes from isolated headless sessions that cannot see the parent's reasoning — an anti-contamination design that spends tokens (the README notes prompts and results "consume model tokens") to buy independence. And it is honest about limits: `fresh_review` documents that its worker restriction is a tool allowlist, not an OS sandbox.

Third: **boring infrastructure**. `node:sqlite` + FTS5 instead of a database server, systemd timers instead of a scheduler, git + `make install-workflows` instead of a registry — fitting for a personal stack, and consistent with the wiki's durable-workflows-on-SQLite pattern.

## Comparison notes

- [[pi-multiloop]] also runs multiple isolated Pi loops, but its isolation is about worktree lanes and revert-on-failed-verification; Dirac Pi Tools' isolation is about *independent judgment* — fresh contexts so reviewers can't be anchored by the author's framing. The two are complementary: one for doing, one for checking.
- [[Dynamic Workflows in Claude Code]] has agents author orchestration logic at runtime, like this repo's workflow charts — but Anthropic's version compiles JavaScript harnesses on the fly, while ADR 0001 explicitly pins the chart at launch and dead-letters on drift, trading in-flight flexibility for replayability.
- [[Three-Tier Memory]] and [[pi-subagents]] describe memory architectures with richer recall machinery; Dirac Pi Tools goes the other way — no automatic recall at all, ingestion and retrieval fully explicit, with dream-mode extraction as the only automatic knowledge distillation. It's the minimal-memory-end of the spectrum.
- The anchored-edit contract pairs naturally with [[Steering Claude Code]]'s theme of making instruction mechanisms explicit; here the *tool protocol itself* carries the safety, rather than prompts or hooks.

#tool #project #agents #memory #workflow-engine

---
*Sources: [[raw/pi-tools]], [[summary/pi-tools]]*
*Last updated: 2026-12-24*
