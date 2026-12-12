# Crush (Charmbracelet)

Crush is Charmbracelet's open-source terminal coding agent — a ~155,000-line Go application that puts an agentic coding loop in any terminal, on any model provider, on every platform from macOS to FreeBSD to Android. It matters to this wiki because it is one of the few fully-readable, production-grade agent harnesses: where Claude Code is a black box, Crush's whole control loop, compaction policy, permission model, and subagent machinery are in the repo, comment-laden and test-covered.

---

## Architecture

- **Entry and UI**: `main.go` is trivial (pprof flag + `cmd.Execute`); the real TUI lives in `internal/ui` (bubbletea v2), with the chat rendering split into per-concern files (`assistant.go`, `tool_result`, `unified_diff.go`, `subagent.go`). The UI is a client, not the brain.
- **Client/server split**: `internal/server`, `internal/client`, and `internal/proto` implement a client/server mode with an HTTP API — the terminal is one frontend among possible ones, and sessions survive the TUI.
- **The coordinator**: `internal/agent/coordinator.go` is the heart. It builds session agents, wires models from Catwalk (the community model catalog), manages readiness via `errgroup` groups, and runs turns over Charm's own LLM SDK, `charm.land/fantasy` (providers: anthropic, openai, google, bedrock, openrouter, azure, vercel).
- **Tools**: `internal/agent/tools/` holds a fixed, rich toolset — bash, edit/multiedit, grep/rg, glob, fetch/websearch, background jobs (`job_*.go`), and a full LSP family (`lsp_definition`, `lsp_references`, `lsp_call_hierarchy`, `lsp_rename`, `lsp_replace_symbol`, diagnostics), each with its own markdown prompt file (`*.md.tpl`). LSP support is a manager (`internal/lsp/manager.go`) feeding tools, not just hover decoration.
- **Persistence**: `internal/db` is sqlc-generated queries over SQLite; sessions, messages, files, and a token ledger (`internal/ledger`) all live in the database, which is what makes mid-session model switching and session resume cheap.

## Key techniques

- **Checkpoint compaction** (`internal/compaction`): the interesting part. Rather than "summarise everything," a `Policy` bounds what a compaction may discard — a `KeepRecentTokens` budget kept *verbatim*, `MinTailTurns` as a *preference not a guarantee* (their comment: one agentic turn can run to a hundred tool calls, so an unconditional floor lets one turn swallow the whole budget), and a `MaxTailTokens` cap. Reserve sizing distinguishes large windows (fixed 20k above 200k context) from small ones (20% ratio), and caps a single pending completion's output reserve at 25% of the window so a generous `max_tokens` doesn't trigger perpetual compaction.
- **Loop detection** (`internal/agent/loop_detection.go`): hashes tool-call signatures over a 10-step window and trips at 5 repeats — cheap, deterministic guardrail against the classic spinning-agent failure.
- **Subagent access levels**: `agent_tool.go` derives read/write variants of the task agent; a read-only parent (plan mode) *never builds* the write variant rather than building and withholding it — the promise that plan mode can't change files covers the work it delegates, not just its own actions. Subagents are stripped of delegation tools, so no recursive spawning.
- **Hook-based permission pre-approval** (`internal/permission`): a `PreToolUse` hook can mark a specific tool-call ID as pre-approved via a context value, keyed by call ID so an approval can't be replayed for a different call. Permissions are per-call, per-session, published over pubsub to the UI.
- **Channels**: MCP servers can push real-time events into a running session (`internal/agent/channel.go`, `channelreply.go`) — CI failures or webhooks acting on the agent without the user typing. Context tagging (`WithChannel`) tracks which channel originated a turn.

## Design decisions

- **Fixed tools, not dynamic tool selection**: the toolset is compiled in, each with an embedded markdown description template. Contrast with skill/plugin marketplaces elsewhere; Crush's answer to extensibility is MCP plus Bash-script plugins (`internal/plugins`), keeping the core auditable.
- **Portable everywhere**: first-class Windows (PowerShell and WSL), BSDs, Android. That's a deliberate bet that agents belong in whatever terminal you have, and it explains heavy abstractions like `internal/shellconfig` and `internal/terminal`.
- **Business model in the open**: FSL-1.1-MIT license, Catwalk as a community model registry, and Hyper (Charm's own provider, open-weight models, ZDR) as the recommended default. The harness is free; the inference is the product — a different shape from Anthropic selling Claude Code end-to-end.
- **Honest engineering comments**: the compaction code documents its own failure modes in comments. That's rare and worth imitating.

## Comparison notes

- Unlike [[Building an Advanced Agentic Harness]]-style writeups that describe a harness in prose, Crush *is* the harness, readable line by line — the compaction `Policy` type is a concrete counterpoint to the vague "summarise old messages" advice in [[Agentic Context Management]]: keep a verbatim tail, cap what summarisation may discard.
- Its read/write subagent variants and delegation stripping speak directly to [[Pi Subagents]] and [[Orchestrator Worker Skill]]: Crush enforces the plan-mode promise structurally (never build the write variant) rather than by prompt.
- Compared to [[The Log Is the Agent]]-style persistence arguments, Crush lands on the pragmatic middle: sqlc/SQLite for sessions and ledger — the same [[SQLite Is All You Need]] bet.
- Its MCP-over-channels push model (servers injecting events into a live session) is a concrete instance of the async-agent direction in [[All Your Agents Are Going Async]].

---
*Sources: [[raw/crush]], [[summary/crush]]*
*Last updated: 2026-12-13*
