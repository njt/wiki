# Linger (simplexai-labs/linger)

Linger is an unusually complete open-source personal agent: a Claude-class
brain running locally on a 12 GB GPU, wrapped in a full product — chat Rooms,
collaborative documents, a personal wiki, voice, mail/calendar connectors, and
a desktop app — where every layer from memory to inference lives on the user's
machine. It matters to this wiki as the most end-to-end "Another Me" build
yet: it treats local inference, memory architecture, delegation, and
proactive-behavior learning as one co-designed system rather than separate
features. (Note: the README's benchmark numbers are self-reported and the
model names like "Qwen3.8-Flash-Next" are unverifiable from the repo, so the
engineering structure is more trustworthy than the tok/s claims.)

---

## Architecture

A five-part monorepo (pnpm workspace + Go modules), documented precisely in
`docs/architecture.md`:

- **`apps/teamhub`** — Go/Gin server: Rooms, documents, permissions,
  PostgreSQL 17, River job queue, goose migrations. Owns admission,
  permission checks on every agent CLI call, and wiki-refresh state.
- **`apps/node-services`** — Node 26/Hono: the document runtime (Yjs +
  Hocuspocus), the memory pipeline (`src/memory/` with BM25 chunk indexing,
  graph edges, flashback retrieval), and the `llm-wiki` role that turns
  admitted "refreshes" of frozen source bytes into validated wiki page sets.
- **`apps/computer/local-daemon`** — the biggest piece (~978 Go files): a
  per-computer daemon that dials out over **one outbound WebSocket** (no
  inbound ports anywhere; local helpers use 127.0.0.1 or owner-only sockets),
  keeps a SQLite event ledger that saves every event before sending and
  replays after reconnect, and hosts agent runtimes as adapters — Codex
  app-server, Claude stream-json, Pi RPC, Antigravity ACP.
- **`apps/desktop`** — Electron shell that enrolls the computer and runs the
  Go daemon as a child process.
- **`contracts/`** — OpenAPI + AsyncAPI specs with generated Go and
  TypeScript clients and contract tests, so the TS/Go boundary is generated,
  not hand-written.

Agent topology per Room: a **Meta** agent talks to the user and spawns
**AlterEgo** background copies (up to 10 running per agent) for Tasks;
AlterEgos can never message or question the user — questions go into their
report and the Meta decides. For multi-agent work, the coordinator writes a
`team.md` protocol file (goal, lead, handoffs keyed by agent ID) that TeamHub
publishes and @mentions; each agent reads the same file and acts on its own
entry.

## Key techniques

- **Expert-tiered MoE serving (PolyStrata)**: busiest experts resident on
  GPU, warm ones in 64 GB RAM, cold ones on SSD, with promotion on repeated
  picks — the mechanism behind "125B on a 12 GB card". BasinKV does sparse
  long-context KV offload so 128K–256K context fits consumer VRAM.
- **Wiki edits as an app-enforced contract**: a model proposes changes
  section by section; summaries are kept or rewritten with a stated reason;
  list sections change one entry at a time by app-assigned ID; facts must
  carry citations to message or file versions, and a rewrite must keep every
  source the old text cited or say why it dropped one. The **Change Log is
  written by the app, not the model** — one dated line per rewrite, edit,
  retraction or merge. Bounded shapes (3,000-char summaries, 20-entry lists
  that merge oldest entries) keep pages from bloating.
- **Keyword-only retrieval, no embeddings**: PostgreSQL full-text search over
  wiki pages and raw originals as two separately ranked lists, fused by
  reciprocal rank fusion; agents pass up to six alternate wordings so a
  Chinese query finds an English page; time queries raise but never hide
  matches. A rule that agents "must search the originals before saying
  something was never recorded" is a nice honesty guard.
- **Proactive judgment loop**: app events poll on a shared 10-minute
  schedule; quiet-time gating (3 min chat silence, overnight events deferred
  to 08:00); and a nightly learning pass that reads each proactive message
  plus the next 20 user messages, extracting clues that pool into rules
  ("Vendor invoices → Tell now"). Two same-kind clues promote to a rule.
- **Model scheduling**: one queue per endpoint with adaptive concurrency —
  probes llama.cpp `/props` for slot counts, grows BYOK limits 1→8 via
  background TPS probes, and gates on rate-limit cooldowns. Codex runs with
  sub-agents off because unscheduled requests would bypass the queue.
- **Input arbitration**: one lane for the physical screen, one per agent
  browser; each input logged before it runs and an unknown result blocks its
  lane and is never replayed. Writes carry operation IDs so retries return
  stored results rather than re-sending.

## Design decisions

- **Outbound-only connectivity** is the security spine: no inbound ports,
  SHA-256-checked file drops, per-agent tokens renewed before 48-hour expiry,
  approval cards before any mail/send or GitLab/Notion/Sheets write. The
  trade-off is a dependency on the relay/gateway path staying alive.
- **A single CLI (155 commands) replaces per-tool MCP servers**, with help,
  `--schema` and the permission manifest generated from one definition list.
  Connector keys live in Composio; Linger never holds them (Feishu mail is
  the documented exception).
- **Structured ownership boundaries are enforced in AGENTS.md files per
  module**: the llm-wiki role may not call back into TeamHub, select
  sources, or expose a query API; TeamHub owns admission and publication.
  This is contract-as-documentation discipline rarely seen in agent repos.
- **Everything defaults local**: BYOK and subscription models are opt-in,
  the key stays in an owner-only file, and switching sources asks before
  killing in-flight work. What they sacrificed: simplicity — this is a
  large, many-moving-parts install for a personal agent.

## Comparison notes

- Compared with [[Hermes]] and [[Memento]], Linger is far more vertically
  integrated: where Memento builds a knowledge layer over email with
  deterministic-extraction-first discipline, Linger folds the same idea into
  a full product with its own inference engine underneath — and its
  app-writes-the-change-log rule echoes Memento's source-attributed living
  documents.
- Its two-level memory (shared wiki + per-agent memory) is a concrete answer
  to the architectural question in [[Personal Agents]], and its
  nightly-clue-to-rule proactive learning is a more mechanised version of
  the approach in [[Chief of Staff]].
- The OpenWiki-style OKF frontmatter and typed pages link it to
  [[OpenWiki]]; the Meta/AlterEgo delegation split is a stricter cousin of
  the subagent patterns described in [[Three-Tier Memory]]-style memory
  pages, since the wiki is deliberately read-only inside agent workspaces.
- Against [[A Home for Personal Context (Duncan Davidson)]], Linger is a
  build-it-yourself instantiation of the same thesis: the personal context
  store exists, is user-owned on local disk, and any agent the user runs can
  query it through `teamhub knowledge`.

---
*Sources: [[raw/linger]], [[summary/linger]]*
*Last updated: 2026-12-13*
