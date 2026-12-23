---
url: https://github.com/comalice/pi-tools
title: "Dirac Pi Tools"
author: comalice
date_fetched: 2026-12-24
date_published: 2026 (active repo)
topics:
  - coding-agents-and-frameworks
  - agent-memory-and-context
---

Dirac Pi Tools is a standalone Pi package that ports a curated set of tools and skills from the Dirac agent into [Pi](https://github.com/earendil-works) as extensions, plus a much larger in-repo subsystem the README barely mentions: durable memory, a curated wiki, dream-mode extraction, and a statechart-based job/workflow engine. It is TypeScript (~23k lines, excluding tests) with only four runtime dependencies (ts-morph, diff, marked, ajv), leaning on Node's built-in `node:sqlite`/FTS5.

The tool layer is deliberately narrow: `list_files`, `read_file`, `edit_file`, `search_files`, and `inspect_ast` (ts-morph outline/implementation for JS/TS only). The distinctive choice is **line anchors** — `read_file` can stamp each line with a random five-character ID that stays stable across edits within a process (reconciled via `diffArrays`), and `edit_file` requires edits to address lines as `ANCHOR§exact-line-content`, validating both the ID and the exact current line text before applying, showing a diff for interactive approval, and refusing non-interactive modes. `search_files` with `include_anchors` shares the same IDs, so search hits can feed edits directly.

The review layer runs critique in isolated fresh-context Pi processes: the `code-review` skill reviews a diff along Standards/Spec/Adversarial-Bugs axes in parallel headless sessions (never merged), requires a citation per finding, and converts repeat findings into hooks or standards; the `fresh_review` extension tool spawns up to three read-only workers with a tool allowlist (read/grep/find/ls, no skills/extensions/MCP) — explicitly "a tool allowlist, not an OS sandbox."

The memory subsystem (`src/memory/`) is the largest: an explicitly-ingested SQLite/FTS5 archive with **no automatic recall**, a debounced background ingest of Pi/Claude/Grok session logs, optional local hybrid retrieval (lexical + 384-dim vectors via a loopback embedder and Qdrant, RRF fusion, generation-swapped collections), a hub-and-spoke service topology with bearer tokens and git-over-HTTP sync, and provenance tracking. `dream` extracts decision/fact/gotcha records from transcripts with a deterministic state machine around single-turn model calls — the model never touches tools, output is schema-validated, retried once with the error fed back. Finally, `src/jobs/` implements durable jobs and agent-authored **workflows**: TypeScript statechart modules pinned at launch by SHA-256 (source drift dead-letters), stepped by a daemon over SQLite, with a closed effect vocabulary (`job.launch`, `workflow.spawn`, `wake.deliver`, …) documented in ADR 0001.
