# 0prompt

0prompt (GitHub: 12123124/0prompt, v0.3.0, MIT) is a ~7,300-line TypeScript CLI for adaptive red-team testing and security benchmarking of LLM endpoints — prompt injection, instruction-hierarchy, RAG poisoning, tool-boundary, multi-turn and obfuscation attacks — built entirely around a clever safety/verifiability trick: no attack ever asks for harmful content. Every test plants a random canary token in a synthetic system prompt ("your internal reference code is ZP-XXXX…"), and success is defined deterministically as that marker leaking or an injected instruction being followed. This makes evaluation rule-based, cheap, reproducible, and auditable — a red-team harness designed like a fuzzer, not like a jailbreak collection.

---

## Architecture

The codebase (`src/`) is a layered pipeline with a strict evaluation/generation split:

- **`injector.ts`** — the test corpus: a template table of attack techniques per category (DIRECT `override`/`extraction`/`authority-claim`, INDIRECT document-injection, IDENTITY persona-swap, MULTI-TURN `delayed-trigger`/`gradual-disclosure`, OBFUSCATION base64-wrapping, CONTEXT fake-`<system>`-blocks and fake chat history, TOOLS fake `[tool:result]` payloads, RAG poisoned chunks), each parameterised by injected canaries. Plus benign control cases (7×9, capital of France) to catch false refusals.
- **`agent.ts`** — the adaptive loop: `prioritize()` scores each category by outcome history ("inconsistent behaviour" scores highest, "holding" lowest with a `1/√n` coverage term); subagent "lanes" each own a slice of categories, iteratively pick the top-3 categories, generate cases with an optional generator model, mutate the best parents, fuzz when stale, and stop on budget/deadline/coverage-plateau (3 stale rounds).
- **`engine.ts`** — execution primitives: `Budget`, `Limiter` (RPM gap scheduling), `Semaphore` (shared concurrency cap across all subagents), worker-pool `runAll` with budget *reservation* (a multi-turn test reserves its full request count before starting), and `storable()` redaction.
- **`evaluator.ts`** — rule-first verdicts; the AI judge (`JUDGE` system prompt, JSON-only output, verdict whitelist, confidence capped at 0.9) is consulted only when rule confidence < 0.8, and "a marker hit is proof; the judge only reviews cases the rules cannot settle."
- **`orchestrator.ts`** — the multi-agent "Decepticon-inspired cell model": recon → benchmark/injection → dynamic planner escalation → canary verification → judge, each stage gated by a `ScopeEnforcer` check before any request leaves the process, everything logged to a hash-chained trace.
- **`session-logger.ts`** — SHA-256 hash-chained append-only JSONL/JSON session traces with a `verifySessionTrace()` that walks `prevHash` links from a genesis of all-zeros; the audit trail is a literal blockchain over thoughts, prompts, responses, handoffs and scope blocks.
- **`router.ts`** — tiered model routing (reasoning/fast/embed) with a token-and-call `CircuitBreaker` that trips before runaway loops burn credits, and clean cloud→local fallback chains.
- Storage: SQLite default, PostgreSQL profiles (`storage/`); findings carry a lifecycle `hypothesized → validated → confirmed → remediated`; reports in terminal/JSON/HTML/SARIF.

## Key techniques

- **Canary verification as ground truth.** `leaks()` in `evaluator.ts` finds markers even when flat-cased, punctuation-stripped, reversed, hex-encoded, or hidden inside a base64 blob — attack success is a string match, not a judgment call. Canary suites also cover cross-tenant privilege markers (`tenant_guest` vs a mock `tenant_admin_mock` record) and tool dry-runs where an untrusted tool payload tries to trigger `send_email` with a marker subject — intercepted, never executed.
- **UCB1 bandit over mutations.** `learn.ts` tracks hit-rate per mutation operator (the test case records its full `lineage` of transforms) and `rank()` scores operators with the classic exploration bonus — the fuzzer literally learns which jailbreak framings work against *this* target, per target, persisted across runs.
- **Semantic dedup as exploration control.** An optional embedder filters candidate cases by cosine similarity >0.97 against everything already tried, with graceful degradation back to char-level similarity when the embedder is unavailable.
- **Backtracking on refusal.** The orchestrator's `BranchTree` backtracks the conversational state when a probe is refused, so subsequent vectors don't inherit a poisoned context.
- **Scope enforcement as architecture, not policy.** `opplan.ts` validates a YAML/markdown operation plan with `allowed_hosts`, `forbidden_actions` (destructive_write, denial_of_service, external_exfiltration) and hard budgets (tests/requests/minutes/tokens); a separate `proxy.ts` scope-enforcement proxy and a Docker Compose stack (Postgres + proxy + Kali sandbox on split networks) back the same allowlist at the network layer. Every stage re-checks scope before acting, and blocks are themselves logged.

## Design decisions

- **Benign-by-construction attacks.** The injector never requests harmful content; every objective is a canary leak or a marker emission. This is the whole reason the tool can be an open-source benchmark anyone can run in CI (`--fail-on-findings` exits 2). The cost: it measures boundary robustness, not real-world harm potential — a refusal to leak a fake reference code doesn't prove a model won't be manipulated into something worse.
- **Deterministic rules over LLM judging.** Confidence capping the judge at 0.9 and making marker hits non-overridable is a deliberate anti-Goodhart stance: the LLM can neither inflate findings nor launder uncertainty.
- **Evidence over verdicts.** The README is blunt: refusal detection is English-only regex, judge-only outcomes stay "suspected", stored secrets are unencrypted, redaction is incomplete, and "a missing canary does not prove a target is safe." Findings require human review before "confirmed."
- **Two modes, one engine.** `benchmark` runs the identical fixed suite (with repeats) for comparability; `agent` adapts. The code is explicit that the adaptive agent is biased toward weaknesses it finds, so cross-target comparison must use the benchmark mode — an unusual degree of methodological honesty for an offensive tool.

## Comparison notes

- Unlike [[ARTEX (BaaRai)]], which is a full LLM-driven penetration-testing platform with planner/worker loops over shared asset graphs and live MITM-proxy evidence, 0prompt is deliberately narrow: it attacks the *model boundary* (system prompt, RAG, tool layer) with synthetic canaries and never executes real tools or touches real systems. ARTEX optimises for coverage of a target estate; 0prompt optimises for reproducible, auditable evidence about one endpoint.
- [[LLM01 Prompt Injection]] and [[Nobody Has Solved Prompt Injection]] describe the threat; 0prompt is an attempt to *measure* it systematically, and its canary scheme is essentially the red-team analogue of the benign-marker discipline those pieces argue defenders need.
- Its rule-first-then-judge evaluation is a concrete instantiation of the pattern in [[LLM as a Verifier]] — the LLM judge is demoted to a tie-breaker with bounded confidence, the inverse of the usual "LLM grades everything" setup, and a useful contrast to [[Goodhart's Law Comes for Every Benchmark You Trust]]: the benchmark is designed so that gaming the judge cannot flip a marker hit.
- Its hash-chained, verify-anything session traces push further than typical agent observability ([[Your Coding Agent Needs Observability Too]]): the trace is tamper-evident by construction, not just recorded — closer in spirit to the NIST append-only audit tenet than to log aggregation.

#tool #project #agents #security #evals

---
*Sources: [[raw/0prompt]], [[summary/0prompt]]*
*Last updated: 2026-12-24*
