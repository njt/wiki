# ARTEX (BaaRai)

ARTEX is a self-hosted, LLM-driven penetration-testing platform: a planner splits a goal into intents, sandboxed workers execute them with real offensive-security tooling, and every finding is bound to the captured HTTP traffic that proves it. It matters to this wiki because it is one of the most complete worked examples of a **non-coding agent factory** — the planner/worker/verify loop, guardrail stack, and memory compaction machinery mirror what coding-agent harnesses do, but pointed at networks instead of repositories, where the "tests" are captured requests and the merge gate is a human approval.

---
It is a single Go binary (~149k lines of non-test Go, ~1,240 files) with the Next.js UI embedded via `go:embed` and PostgreSQL as the only external dependency. The repo carries its own code-level architecture document (`docs/ARCHITECTURE.md`) — unusually good — plus a 1,686-line `db/schema.sql` with CHECK-constrained node states.

## Architecture

**Dual-graph design.** Two linked graphs in Postgres, deliberately separated:

- **Asset graph** (shared across tasks): `companies`, `assets` — the source of truth for what exists (`root_domain/subdomain/ip/service/app/endpoint`). The program computes parent-child relations and dedup keys; agents only submit raw observations. This is the key trust decision: agents never write structure directly.
- **Exploration graph** (per task): `exploration_nodes` (kinds `begin/goal/intent/fact/finding/hint/digest`, each with its own state machine enforced by CHECK constraints) and `exploration_edges` (`spawns/derived_from/yields/proves/covers`). One row per node with `priority`, `state`, `owner`, `blocked_reason`.
- **Anchors**: `exploration_anchors(node_id, asset_id)` ties intents, facts, findings to concrete assets — this is what makes "which intents tested this endpoint" a query rather than a reconstruction from transcripts.

**Engine loop.** The engine (`server/engine.go`, `server/orchestration.go`) is event-driven: any graph change wakes the planner through a debounce; the planner reads the graph and dispatches 0..N intents into a frontier queue (partial index `idx_expnodes_frontier` on `kind='intent' AND state='open'`); workers claim one intent via `claimNext`, execute it with real tools, write facts/assets/findings back, and stop. Most wake-ups dispatch zero intents — termination is the planner judging the goal met or unmet, not a turn counter.

**Role separation.** The planner (`agent/planner.go`, 783 lines) is the sole intent generator and keeps a per-task todolist that survives wake-ups, so a serial exploit chain (find injection → get credentials → move laterally) is recorded once and dispatched step-by-step as facts satisfy prerequisites. The worker (`agent/worker.go`, 905 lines) claims exactly one intent, executes, writes back, stops — it is explicitly forbidden from generating new directions. Workers run concurrently as goroutines.

## Key techniques

- **Cold-digest compaction** (`agent/coldgraph.go`, `agent/compaction.go`). The most interesting memory design in the repo: pure graph algorithms, deliberately free of DB and LLM dependencies so they unit-test in isolation, compute hot/cold over the exploration graph. A node cold for ≥R=6 planner rounds joins a connectivity block; blocks of ≥K=2 nodes are folded by an LLM into `digest` nodes with a `covers` edge. Minor compaction folds the not-yet-covered cold set; major re-derives everything and merges fragments, reusing bodies whose content signature (sha256) is unchanged. A commit-time liveness recheck drops any member that revived while the digest was being generated, so a digest never covers a hot node.
- **Argv-prefix approval rules** (`intercept/argv.go`). Approval rules match on a parsed argv prefix, not a string regex. It uses `mvdan.cc/sh/v3/syntax` to parse the command, refuses anything that isn't a single simple command (pipes, redirects, subshells, background jobs, prefix assignments all fail to match), and uses a code-owned arity table (a port of cyberstrike's BashArity — `git`=2, `docker compose`=3) to decide how many tokens form the prefix. So `["git","push"]` covers `git push --force` but matches nothing for `git -C /repo push`. Deliberately conservative: unmatched ≠ approved.
- **Untrusted-output boundary** (`agent/untrusted_boundary.go`, on by default): tool results framed between nonce-tagged markers so the model treats them as data, not instructions — ~154 bytes per result. Cheap prompt-injection framing rather than a full sandbox.
- **Claim leases with fencing tokens.** Intent claims carry `unclaim_token` and `last_heartbeat_at` in the schema; a running intent whose heartbeat is stale may be taken over. Distributed-systems hygiene applied to agent work queues.
- **Budget accounting with a wrap-up reserve.** Task and per-intent token/turn budgets; a worker is never started when remaining budget can't cover its estimated cost (average of finished workers, default 50k tokens/10 turns); past budget+reserve the final goal judgment is skipped so an over-budget task can't spend more. Spend is restored from `llm_usage` after a restart.
- **Sandboxing** (`sandbox/`, `egress/`, `cmd/artex-egress-proxy`): the runner instantiates a worker container and an egress proxy per task from the Docker socket; the egress proxy checks each request against task scope, then hands it to the recording MITM proxy (CA-pinned, SPKI-pinned in the browser) so evidence capture and network containment are the same path.
- **Tool RAG** (`agent/toolrag.go`): a lexical projection over the already-bound tool list that only removes tools (top-k=12 above a 20-tool catalog floor) — retrieval as subtraction, never injection, off by default.

## Design decisions

- **Agents propose, program disposes.** Every structural mutation (asset dedup, graph edges, finding verification) is computed by code; agents submit observations. This is the inversion that makes the audit trail trustworthy.
- **Evidence over chat logs.** Findings are `verified` only with a bound request/response plus verbatim quotes (gzip/deflate decoded before the quote check); a `retester` agent re-runs findings and can auto-move them to `Fixed`. The report shows proof strength next to status — the wiki's "verification over generation" principle applied to offense.
- **Brakes are default-on, escape hatches documented.** Untrusted boundary, target gate, and scope are on; turbo mode is per-task and off; and the README candidly documents residual risks (shared-browser CDP token readable by same-UID processes while a run is live; Linux Chromium `--no-sandbox` with no setuid helper). Honest threat modeling in a README is rare.
- **Everything env-tunable with safe defaults**: noise profiles (`quiet/balanced/aggressive` with per-host rate, jitter, 429/503 backoff, GET caching), DNS resolver allowlists, opt-in scanner User-Agent for defender correlation. The noise governor explicitly refuses to claim it's a security boundary and admits raw scanners like nmap aren't paced.

## Comparison notes

- Compared to [[VulnHunter]], which treats vulnerability hunting as an agent benchmark problem, ARTEX is the full operational platform: the graph, the approval gates, and the evidence chain are the product, not the eval score.
- It validates [[Goal is Perfect for Bug Bounties]]'s thesis that offensive-security agents need a persistent goal structure — but goes further by making that structure a durable, queried database graph with anchors rather than a prompt-side goal statement.
- Its containment story extends [[How We Contain Claude]]'s per-agent isolation into a multi-tenant, per-task form: worker containers plus a scoped egress proxy plus an approval gate in the same request path, with the trade-offs documented rather than hidden.
- Against [[Zero Trust for AI Agents]]'s identity-first framing, ARTEX argues capability-shape matters as much as identity: the argv-prefix grammar is a structural constraint on what a Bash approval can even mean, not just a per-agent permission check.
- The cold-digest compactor is a concrete answer to the memory-collapse problem in [[Three-Tier Memory]]: instead of summarizing on a schedule, it summarizes dead graph regions only, with liveness rechecks — memory compaction as a graph-reachability problem.

#tool #project #agents #security #memory #orchestration

---
*Sources: [[raw/artex]], [[summary/artex]]*
*Last updated: 2026-12-14*
