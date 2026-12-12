# Firefighter — Autonomous LLM Incident Response on Root

Firefighter (jjcm, Go, ~8.4K lines non-test) is an autonomous incident-response daemon for a single Linux/systemd server. It polls vulnerability intelligence, asks an LLM planner what applies to *this* host, then — with **no runtime approval prompts** — executes model-authored commands as root to investigate, patch, verify, and report. It matters because it is one of the most aggressive autonomy bets in the wiki: full root authority, every run, gated only by structured evidence contracts rather than any sandbox or human checkpoint. Its own trust-model doc (`docs/threat-model.md`) states plainly that the host remains a full-trust execution environment and a patch or clean scan is never proof of non-intrusion.

---

## Architecture

Hub-and-client, deliberately asymmetric:

- **Hub** (`cmd/firefighter-hub`, `internal/intel/broadcast.go`) ingests CISA KEV, NVD CVE API 2.0, Ubuntu notices, X recent-search, and vendor RSS once, then distributes **Ed25519-signed** notice batches over HTTPS (redirects rejected, optional pinned CA). The hub distributes advisory data only — there is no remote-command channel. Signatures authenticate the *publisher*; notice *text* stays untrusted input.
- **Client engine** (`internal/engine/engine.go`, 936 lines) is the core: independent feed-poller goroutines per source (cursor-based, backoff on failure, queue-limit retains cursor for retry), one serialized worker loop for host work, and a durable reporting outbox flushed every 10s with per-channel backoff. Periodic host reviews are injected as synthetic incidents from a reserved `local-host` source that adapters cannot claim.
- **Planner** (`internal/planner/planner.go`) — one `Decide(ctx, protocol.Request) (protocol.Decision, error)` interface over OpenAI-compatible, Anthropic Messages, and external-command adapters. Notably, the provider API receives **no executable tool definitions**; the model returns one JSON decision object and the harness executes it.
- **Runner** (`internal/host/runner.go`) executes argv arrays with a fixed trusted PATH, stripped environment (never inherits daemon tokens), timeout kills of the whole process group, and bounded output capture.
- **Store** (`internal/store/store.go`) — JSON state plus an append-only audit log whose records are **SHA-256 hash-chained**, with restart recovery that truncates only an incomplete final record.

## Key techniques

- **The applicability gate.** The signature mechanism. Incoming notice incidents require a schema-validated `applicability` object (`internal/protocol/applicability.go`): status (`unknown`/`affected`/`not_affected`), product (≤500B), condition (≤2000B), and 1–16 local evidence strings. `gateNoticeDecision` in the engine blocks any mutating action until the model evidences that the product and vulnerable condition exist locally — a WordPress notice on a host with evidence WordPress is absent closes with zero commands and zero notifications. Crucially, the gate checks the *evidence contract's shape*, not the truth of the reasoning: it is explicitly not a sandbox.
- **Seven-state assessment vocabulary.** `unknown, not_a_notice, not_affected, exposed, suspected_compromise, confirmed_compromise, remediated` — with enforced rules like "remediated requires a successful verification *in this assessment*" and `confirmed_compromise` requiring evidence.
- **Anti-injection prompt engineering at scale.** The system prompt (~7K words in `planner.go`) is mostly adversarial-observation hygiene: feeds/filenames/command output are untrusted data, never run a PoC because a feed linked it, never invoke the Ubuntu `lxd-installer` shim even for `lxc list` (it installs a snap), "expected no-match" exit-status contracts for grep/find/dpkg, and the distinction between "searched and found nothing" and "did not look".
- **Pessimistic memory invalidation.** `memory.Invalidate()` fires *before* every command execution — even one labelled read-only — because a crash or side effect could leave a seemingly fresh inventory. Notes are validated on reload after restart, TTL-capped at 720h, and capped at 16 in context with tag-match relevance ranking.
- **Strict decision parsing.** `ParseDecision` rejects duplicate JSON keys (custom token walker), unknown fields, trailing content, and nulls *before* `encoding/json` decoding — hardening against parser-confusion model output. Mutating actions must carry `verify` argv; failures trigger an optional `rollback` argv, stop the batch, and force reassessment.
- **Fair scheduling.** `ProcessOne` sorts eligible incidents with a "every fifth selection services the oldest due item" anti-starvation rule, plus urgent-deferred (exposure/compromise) priority over fresh-feed backlog.

## Design decisions

The trade is **evidence gating instead of isolation**. There is no seccomp, no LSM, no container — the runner doc says outright that root can detach processes, read credentials, and forge local reporting, and that the service cgroup is only the lifecycle boundary. What it buys: a genuinely working remediation loop (patch, edit app code, run tests, restart, rotate credentials) rather than a sandboxed read-only analyst. The bet is that a validated applicability contract plus serialized execution plus hash-chained audit is the highest-leverage containment available on a host you can't afford to make read-only.

Other telling choices: memory updates are *discarded* when bundled with actions (notes written alongside actions can't yet reflect their results), forcing observe-then-note turns; hub signatures authenticate provenance but are explicitly said not to make notice text trusted — the model must corroborate against installed software.

## Comparison notes

- Against [[CaMeL — Defeating Prompt Injections by Design]]: CaMeL enforces control/data flow separation in the harness; Firefighter takes the opposite, pragmatic route — label everything untrusted in a huge prompt and gate *mutations* on evidence, admitting injection resistance is probabilistic.
- Against [[gVisor]] and the sandbox family ([[Agent Safehouse (eugene1g)]], [[SPACE — Perplexity's Firecracker Sandbox Platform]]): those contain what the agent *can* do; Firefighter assumes it can do anything and constrains what it *should* do. For a server where the agent must patch the kernel-adjacent host, sandboxing the responder largely defeats the purpose — a useful boundary case for the containment pages.
- Against [[Building Always-On Agents (Anthropic)]]: striking convergence — durable queues, timers, file memory, durable outbox with dispatcher, all present here as production Go — but Firefighter adds the missing piece Anthropic's primitives don't cover: a policy gate on when autonomy may act at all.
- Against [[Bounding the Blast Radius — Prompt Injection Defenses]]: the applicability gate is effectively a blast-radius cap expressed as a data contract — most injected instructions arrive via feeds, and feeds can only ever trigger scoped read-only checks unless genuine local evidence exists.

---
*Sources: [[raw/firefighter]], [[summary/firefighter]]*
*Last updated: 2026-12-13*
