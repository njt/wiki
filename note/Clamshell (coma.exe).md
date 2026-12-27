# Clamshell (coma.exe)

Clamshell is a ~13k-line Go program for Windows that keeps a coding agent running with the laptop lid shut: when the lid closes on battery and an agent is detected, it suspends the desktop apps you left open, throttles browsers, caps the CPU, holds the phone hotspot alive, and hibernates at 10% — so the agent finishes the job on battery instead of the laptop dying or the bag getting hot. It matters as the first serious piece of *physical-world infrastructure for agentic coding*: the machine, not the model, is what it manages.

---

## Architecture

Single binary, layered as `main.go` (CLI dispatch + TUI) over a `core/` package tree, with an unusual two-process runtime:

- **`core/host/`** — one long-lived hidden helper process owns all state transitions. Its loop ticks every 5s, but re-lists processes only every 15s ("listing processes costs too much to do on every tick") and re-reads config on every use so edits apply without restart (`core/host/host.go`).
- **`core/lid/`** — lid, power, display, sleep and session-end events arrive through *one hidden Win32 window* pumping messages (`core/lid/watcher.go`); a simulated watcher variant drives the tests.
- **`core/auto/policy.go`** — a pure function of a 14-field `Input` struct (lid, AC, battery, external display, agent running, hand-thaw exemptions, hysteresis flags) deciding enter/thaw/deep/critical. Triggers are named constants (`TriggerLidClosed`, `TriggerAgent`, …) and a `RecoverMargin = 3` stops a battery gauge hovering at the critical threshold from flapping.
- **`core/session/`** — the journaled enter/thaw engine (see below); **`core/state/store.go`** is the undo record; **`core/autostart/`** handles install, hidden spawn, and IPC for the at-login helper.
- **`tui/`** — a Bubbletea app with a demo mode (`--demo`) that fabricates data and touches nothing.

## Key techniques

- **Write-ahead undo journal.** Every suspension, throttle and power-plan change is recorded to `state.json` *before* being made, batched 8 records per write (`core/session/session.go`). Any later `coma` process can thaw; a watchdog sibling repairs after crash/kill; boot-time recovery handles power loss. This is WAL thinking applied to OS-level mutation.
- **PID identity is (PID, creation FILETIME).** `core/freeze/ident.go` refuses to treat a reused PID as the original process — the classic Unix kill-script bug, solved properly. Protected processes that refuse handles fall back to system-snapshot enumeration.
- **`NtSuspendProcess` with nesting awareness.** `core/freeze/suspend.go` checks the oldest thread's suspend count first (a debugger may have suspended it first) and `Resume` loops up to MAXIMUM_SUSPEND_COUNT+1, since `NtResumeProcess` may not clear nested suspensions in one call.
- **Three-tier throttling, not binary freeze.** Browsers are never frozen (a frozen Chrome breaks the next link click: the second instance kills the unresponsive first — `core/freeze/eligibility.go`); instead they get EcoQoS via `SetProcessInformation` (`core/freeze/ecoqos.go`) plus priority/affinity pinning, captured in an undoable `Throttled` record with an `EcoOnly` mode because Chromium sets EcoQoS itself and an agent driving the browser would time out under full throttle.
- **Per-*tree* classification.** `core/proc/classify.go` builds parent-linked trees up to shell borders and decides per tree, because "half a frozen tree hangs the other half." Traits are layered: kindApp / kindFragile / kindBrowser / kindNeutral / kindUnsure / kindGuard, with `locked` traits that not even the user's `alwaysFreeze` may touch. "When in doubt it skips."
- **Agent detection by conversation mtime.** `core/proc/agent.go` can't distinguish a thinking agent from one waiting at its prompt, so it counts both — except Antigravity, whose conversations live under `.gemini\` and which stops counting after 30 minutes of unchanged files. A genuinely clever heuristic: use the agent's own on-disk output as a liveness signal.
- **Agent→harness feedback loop.** `core/prompt/writer.go` installs a `<!-- coma:start/end -->` managed block into a dozen instruction files (CLAUDE.md, AGENTS.md, Cline rules, …) with careful block-parsing that only claims unmarked text it recognizes as its own snippet, and a `.bak` of each file. `coma check` then answers the agent with JSON: mode, battery, frozen count, and how to behave (deep-coma = text-only, no dev servers, never wait for the user).
- **Zombie reaper.** `core/reaper/` kills headless browsers agents orphaned, judging idleness by accumulated CPU time across the browser's tree, with a `maxGap` guard so sleep-induced clock jumps don't count as idle time.

## Design decisions

The dominant trade-off is **reversibility over coverage**: anything ambiguous (VPNs, password managers, anything outside standard install folders) is left running, and browsers are slowed rather than frozen, because a wrongly-frozen browser or sync client costs more user trust than a few extra watts. Failure modes are designed for explicitly — `coma thaw` works "even if the helper hangs or no record is left."

It also accepts **coarse detection**: an agent waiting at a prompt still counts as running (battery spent on nothing), and agents inside WSL are invisible. Rather than fake precision, it documents the limitation.

The stance is the interesting one: Clamshell treats the agent as the *protected workload* and the human's leftover desktop as the thing to shut down — an inversion of every prior Windows power tool, which assumed the user is present.

## Comparison notes

- Compared with [[Domenic Denicola's Agentic Coding Setup]], which solves the same "agent must run unattended" problem by moving to a disposable always-on Ubuntu VM, Clamshell refuses to change where the work runs and instead bends the physical laptop around the agent — a local-first answer where Denicola's is a remote one.
- It complements [[How I Actually Use Agents]]: that piece argues the bottleneck moved from execution to judgment; Clamshell quietly removes one of the last hard execution ceilings — the laptop going to sleep — with no cloud dependency at all.
- The `install-prompt` managed block is a steering-file variant of the patterns in [[Claude Code]] (CLAUDE.md), but written *by the infrastructure* rather than the user, and conditioned on live machine state via `coma check` — environment-aware instructions rather than static ones.
- It fits the "year of the human harness" framing of [[2027 Is the Year of the Human Harness (Obie Fernandez)]] from below: harnesses aren't only prompts and skills; they include the power policy keeping the agent's host alive.

---
*Sources: [[raw/clamshell]], [[summary/clamshell]]*
*Last updated: 2026-12-27*
