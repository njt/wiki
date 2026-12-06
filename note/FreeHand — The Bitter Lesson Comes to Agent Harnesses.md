# FreeHand — The Bitter Lesson Comes to Agent Harnesses

Freehand is Microsoft Research's argument, in code, that the modern agent harness has over-fitted: its 20+ pre-built tools, prescriptive system prompts and threshold-triggered compaction are crutches for weak models and cages for strong ones. The implementation removes almost everything and keeps three things — a ~200-word descriptive prompt (`src/freehand/prompt.md`, 7 lines), one `bash` tool, and a transcript the model itself may edit between turns. On the paper's benchmarks it beats every major harness on score, cost *and* wall-clock time with frontier models, and loses to them with mid-tier ones. It matters to this wiki because it is the strongest evidence yet for the "trust the model" end of the harness-design spectrum, and because its context mechanism is genuinely novel.

Tags: #tool #project #agents #harness #memory

---

## Architecture

A ~20k-line Python monorepo, MIT, published as `freehand-ai`. Three layers:

- **`src/freehand/runtime/`** — the actual harness, deliberately **stdlib-only and Python 3.9-compatible** so it can be copied into task containers that have nothing but a system python3. `agent.py` (~1,900 lines) is the ReAct loop; `providers.py` (~1,800 lines) handles OpenAI/Anthropic/chat-completions/gateways; `compaction.py` is the opt-in, off-by-default summariser, explicitly adapted from pi-mono.
- **Interfaces** — `tui.py`/`ui.py` (terminal), `server.py` + `web/` (browser), a Node/Electron desktop app under `desktop/`, all driven through `control.py`, a `Controller` that owns one Agent per session, runs each turn in a thread, and reports plain dicts. Multiple front-ends share one session via an fcntl advisory lock and journal-watching (`Agent.sync()` adopts another process's transcript by comparing sha256s in `meta.json` — a human edit leaves meta.json stale, which is how edits are distinguished from sync).
- **Session state** — `$FREEHAND_SESSION` (default `/freehand`): `prompt.md`, `transcript.json`, `log/journal.jsonl`, `outputs/`, and a `.state/` dir with `transcript.last_good.json` kept outside the model's reach.

## Key techniques

- **Editable transcript as memory.** After every turn the harness serialises the exact input items to `transcript.json`. The model may edit the file — delete, shorten, reorganise — and `load_transcript_if_edited()` (agent.py) adopts it: items appended since the write (the current turn's output and tool results) are re-appended *after* the edited items, so a mid-turn edit made via bash doesn't lose the turn. An edit only becomes "last good" once the API has accepted it; a rejected or crashed edit is reverted with an error shown to the model. This is memory as a flat, self-curated file — not hierarchical, not retrieved, just owned.
- **Counter as feedback loop.** `status_line()` appends one line after each turn: turn number, context tokens against the model's window, input/cached/output tokens, cost in USD (from a large hard-coded per-model pricing table in agent.py), elapsed minutes. The model budgets itself; nothing forces it to.
- **Call trace kept out of the model's reach.** `runtime/calltrace.py` stores every request/response losslessly as content-addressed JSON blobs (`blobs.jsonl` keyed by sha256, with `keep`/`add` deltas so append-only growth costs a few hashes per call) — placed in a directory the model won't look in, precisely because it contains the context the model deleted. Observability for humans, invisibility by design for the agent.
- **Snapshot-based undo.** `snapshots.py` maintains one private git repo per worked folder under `~/.freehand/snapshots/`, committed before every turn; in a git project it borrows the project's object store via `objects/info/alternates` so nothing is stored twice, and never touches the project's own repo. `/undo` diffs checkpoint against now. The bash tool waits on a `tools_gate` event so no command runs before its undo point exists.
- **One tool, but not a thin one.** `tool_specs()` returns a single bash spec, yet the tool contract is carefully engineered: model-supplied `timeout_s` (1–86400s), process-group kill on timeout, output streamed to a file with head-and-tail truncation past 4MB, environment filtering via `shellenv.py`, and a richly-specified `description` parameter so the human watching can follow along.

## Design decisions

The trade is explicit and priced: everything a harness normally decides is handed to the model, and the harness shrinks to a loop, a lock, and bookkeeping. That buys the benchmark wins (5.1 points over official harnesses at 49% lower cost) but costs: (1) **capability floor** — with GPT-6 Sol or Sonnet 5.5 the official harness wins by 5–7 points, so Freehand is a frontier-model product; (2) **safety** — no sandbox, no approval gate, commands run as you; the docs route containment to the user (`docs/container.md`). The stdlib-only runtime constraint is itself a decision: the harness must be deployable into untrusted containers it cannot assume anything about, which is also why the safety boundary is the container, not the harness.

The irony worth naming: a project whose thesis is "the model decides" ships a 50-model pricing table, a meticulously specified tool-description prompt, and carefully engineered transcript-merge semantics. The harness is minimal at the policy layer and extremely invested at the plumbing layer — consistent with [[The Bitter Lesson Ate Your AI Factory (Zmievsa)]]: generality wins, but only on top of excellent infrastructure.

## Comparison notes

- [[Pi Coding Agent]] — the compaction module is adapted from pi-mono, and Pi is cited as a comparison harness; Freehand pushes Pi's minimalism much further, replacing Pi's tool suite with bash and Pi's compaction with self-edited transcripts (the compaction remains available, off by default).
- [[Give Your Model a Computer, Not a Toolbox (Philipp Schmid)]] — Schmid's talk reached the same one-tool conclusion from eval data; Freehand is the production-grade proof at harness scale, adding self-managed context and self-chosen timeouts on top of bash-only.
- [[Harness Engineering — Anatomy of Eleven Coding Agents]] — that audit found 29 shared design patterns across production harnesses; Freehand is essentially a controlled ablation that deletes most of them and measures the result, making it a key data point for the harness-design debate.
- [[Exploring Super-agent Design (DeepSeek Harness)]] — DeepSeek's answer is more structure (Router/Worker, watchdogs); Freehand's is none. They bracket the design space from opposite ends.

---
*Sources: [[raw/freehand]], [[summary/freehand]]*
*Last updated: 2026-12-06*
