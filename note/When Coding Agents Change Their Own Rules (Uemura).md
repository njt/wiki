# When Coding Agents Change Their Own Rules (Uemura)

Marcelo Uemura's field notes from a one-person agent-operated lab (email triage, home infra, purchases, code reviews) argue that once agents edit the rules they themselves obey, line-by-line diff review breaks down — and the interesting engineering moves from automating execution to safely evolving the system's own behavior. He proposes a scope-based architecture of context-bounded generalists with a four-outcome contract (`OK` / `KNOWN` / `UNFORESEEN` / `PROPOSE:scope`), a gradual prose-to-code formalization ladder, and escalation economics with blind-prediction auditing — plus an honest list of four unsolved walls.

---

## Why diff review breaks at agent speed

Three properties defeat human review, and Uemura states them with unusual precision:

> Volume trains rubber-stamping. When nine out of ten approval prompts are routine clicks, human attention turns into reflex approval, and the reflex clicks straight past the tenth change that opens a dangerous door.

> Some risk only appears in composition. One PR adds a scheduled job on a host that pulls and runs the latest scripts from `main`. Another lets an agent session merge or push changes without a prompt. Each diff looks routine in isolation; together, any compromised session can run arbitrary code on that host.

> Time invalidates old approvals. A configuration that was safe at merge time becomes unsafe months later when a new feature adds remote access...

The composition point is the sharpest, because it is invisible to every per-diff mechanism: the dangerous artifact is not a diff but a *path through the merged state*. And standard Git guardrails don't rescue you — `CODEOWNERS` can't recognize GitHub Apps, merge-time checks don't touch ambient read access on a local checkout, and static path rules can't track prose invariants that keep moving. His attempt to carve prose exceptions out of an automated reviewer swelled past 50KB of legalistic carve-outs — a vivid measurement of how prose rules decay under exception pressure.

## The positive architecture

Two ideas carry the piece:

**The `PROPOSE:scope` outcome.** Every component returns one of four outcomes; the fourth is the novel one:

> The callee can solve the problem, but doing so would widen its declared scope. It attaches the proposed change without executing it; the parent answers grant, relocate (to another scope), or deny.

This is access-request machinery (break-glass, incremental OAuth consent) attached *directly to the failed call* rather than to an isolated action — plus an `intent: bug-fix | drift` tag, because a diff alone can't tell whether an old rule was always wrong or merely outlived the world it described. That drift/bug-fix distinction is quietly one of the best one-line contributions in the whole piece.

**Gradual formalization, with a measured limit.** Prose when a requirement is new, typed classifiers when triage repeats, deterministic code when it stabilizes, decompilation back to prose when scripts go brittle. But you cannot prune all prose once code exists:

> Code paired with the pruned spec jumped to 8/8 on "how" and 4/4 on "why", yet scored 0/4 on "what is this supposed to do?", answering "not in source" three times and confidently misreading silence as "there is no rule" on the fourth.

That last clause — *confidently misreading silence as "there is no rule"* — is the failure mode every docs-drift argument should be anchored to. The rule: regenerate "how" from code; keep invariants in prose until each is compiled into an actual check.

## Escalation economics

The health metric isn't tasks automated; it's *escalations reaching him trending down without rising regret*. A question ledger logs blind predictions of what he'll choose before he answers — 41% of 107 sampled questions were already settled by rules he'd written down. Delegation graduates from *ask*, to *decide with post-hoc audit*, to *decide within rate caps*, with hard floors permanently human.

> None of this eliminates trust, any more than a company operates on line-by-line inspection of every employee. Where the analogy breaks is speed and skin in the game: an agent can be rewritten, not sent to jail for fraud, and untrusted external data can turn it at machine speed.

That's the correct asymmetry, and it's why he lands on mechanical boundaries plus independent checks rather than better prompting.

## The four walls

Flat checkouts give ambient authority; agent identity can't be verified from inside the workload (it must be observed from the host and cryptographically bound to decisions); a vendor model update shifts *every scope and the reviewer simultaneously* — uncorrelated, unlike human turnover — unless you keep cross-family model diversity and stamp `(rule_version, model_id)` on decisions; and tests on separate clocks mask requirement drift. Then the meta-question: in a system that adapts to external signals autonomously, how do you tell a legitimate requirements change from a sophisticated prompt injection?

## Critical take

This is one of the more honest pieces in the genre: numbers with caveats (single-rater, single-lab, "not a general benchmark"), failed ideas kept in the narrative (the decision card didn't solve understanding, the 50KB reviewer prompt), and a clear-eyed list of what's still unsolved. The weaknesses are the mirror of its strengths: it's a one-person lab, so the scope model is untested against adversarial agents, team incentives, or organizational scale; the question-ledger graduation path is design-on-paper ("still being built", by his own footnote discipline); and the blind reviewer that checks decision cards is itself an LLM sharing the author's model family — a blind spot he names for composition but doesn't fully escape in his own loop.

Still, the framing is right and rare: the unit of governance isn't the diff, it's the *scope boundary* — and the evolutionary loop should be runtime failures feeding regression tests, not humans reading prose.

## Connections

- Strengthens [[Review Fatigue and Pair Validation]]: both diagnose rubber-stamping as the core review pathology, but Uemura adds the composition and time-shift dimensions that per-review fatigue analyses miss.
- Complicates [[Human Attention Is the Last Bottleneck (Yegge)]]: same premise (human attention is the tightest constraint), but Uemura supplies a concrete mechanism — escalation economics with blind-prediction auditing — for shrinking the bottleneck rather than just naming it.
- Extends [[Your Agentic Identity Problem Probably Isn't New]]: his "external agent identity" wall makes the same argument (identity must be observed outside the workload and cryptographically bound to decisions) from the angle of a reviewer verifying authority mechanically.
- Sharpens [[How We Contain Claude]]: both locate real containment outside the agent process — Uemura's flat-checkout/ambient-authority wall is the same diagnosis as that piece's, pushed to its composition and time-shifted extremes.

---
*Sources: [[raw/when-coding-agents-change-their-own-rules]], [[summary/when-coding-agents-change-their-own-rules]]*
*Last updated: 2026-12-10*

#concept #pattern
