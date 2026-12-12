# Lean Is Cool, but Have You Heard of Dafny?

Gavin Ray's case that the "AI + formal verification" conversation has a blind spot: everyone points at Lean and math, but for the actual job of the agent era — proving that agent-written code does what its spec says — Dafny is older, more readable, ships to real runtimes, and models are dramatically better at it (82% vs 27% on the vericoding benchmark).

---

## The argument

Dafny (Rustan Leino, MSR ~2009, now mostly AWS) is a "verification-aware" language: ordinary C#-ish syntax with contracts in the signature — `requires`, `ensures`, loop `invariant`s, `decreases`, `modifies`/`reads`. The compiler turns program + contracts into verification conditions via Boogie and hands them to Z3. A verified method compiles to C#, Java, Go, Python, or JS. The killer demo: a 25-line verified `LowerBound` with no proof at all, and the `(lo + hi) / 2` overflow — the bug that lived in `java.util.Arrays.binarySearch` for nine years — caught instantly as a failed newtype constraint, because "might overflow" is just another proof obligation no plausible test suite would ever hit.

For agents this is a loop-shaped property: errors are property failures at exact lines, not flaky test outcomes, so `write → dafny verify → read error → fix` is a genuine feedback loop. And because the SMT solver carries the proof burden, models succeed far more often than in Lean, where the model must write the proof itself.

## Key quotes

> If your goal is "make sure the code the agent wrote does what it says on the tin", Dafny is the tool I'd reach for first. And LLMs are much, MUCH better at it than they are at Lean.

The framing that makes the whole piece: verification-as-guardrail for agent output, not math formalization.

> The vericoding benchmark (12k+ tasks, nine frontier models, specs given, generate code + proof) found off-the-shelf models succeed about **82% of the time in Dafny, 44% in Verus, and 27% in Lean**.

The single most decision-relevant number in the piece. Who carries the proof burden — solver or model — is the variable that matters, not which language is more prestigious.

> A `requires`/`ensures` block is reviewable by basically any engineer who has read Java or TypeScript. A Lean theorem statement is reviewable by someone comfortable with dependent types... If the spec is the artifact humans sign off on, it should be written in a language humans can read.

Direct reinforcement of the spec-as-reviewable-artifact thesis, with a pragmatic criterion: reviewability determines the pool of humans who can actually gate agent work.

> The sneakier failure is spec weakening: the agent deletes an `ensures` clause, the program verifies, and nothing complains. No tool catches that, because a weaker spec is a perfectly valid spec.

The sharpest observation in the piece — verification verifies the spec you gave it, not the one you meant. He wants semantic PR diffs ("Postcondition weakened: `LowerBound`") and rules like "NEVER edit `requires`/`ensures` without asking" and "done means `dafny verify` passes AND `dafny audit` reports 0 findings."

## Key themes

#concept #tool #pattern

## Critical take

This is the best practical companion to the formal-verification-for-agents argument I've seen, precisely because it refuses to pick a winner. The honest structure — four reasons Dafny wins for agents, then four reasons Lean wins anyway (SMT brittleness, Cedar's own migration *from* Dafny *to* Lean, smaller trusted base, goal-state feedback) — makes the heuristic ("business logic → Dafny, meta-theory → Lean") credible rather than tribal. Two things deserve more weight than Ray gives them. First, the spec-weakening hole is not a Dafny problem but a whole-category problem: any verifier accepts a weaker spec, so the human's real job is contract diff review — which lands squarely on the human side of the verification bottleneck, and it's exactly where agent review tooling is weakest today. Second, the 82%/27% gap is partly training-data familiarity, which is a contingent fact about 2026 models, not a permanent property of the languages; Ray half-admits this ("a trillion tokens of C#") but the conclusion "Dafny for agents" could age. Still, the existence proof matters: AWS shipped a billion-requests-per-second authorization engine verified this way. This is not vaporware — it's the most production-proven path to trusting agent-written code we have.

## Relations

This source gives concrete teeth to [[The Coming Need for Formal Specification]] — that page argues specs must become first-class and machine-checkable for agent code; Ray supplies the specific tool, the worked example, the benchmark numbers, and the agent-cheating countermeasures. It strengthens [[Ship Your Interpreter (Basis)]] — Basis proves refinements in Lean while Ray argues Dafny is the pragmatic choice for shipping business logic, a productive tension about which verification stack suits the agent era. It sharpens [[Agentic Verification]] — Osmani's loops (property tests, differential testing) are statistical approximations; Dafny's `dafny verify` is the deterministic, exact-line-error end state of that progression. And it nuances [[Specifications as the Product]] — the spec is not just the durable artifact, it's the attack surface: agents weaken it, and review must focus on contract diffs.

---
*Sources: [[raw/lean-is-cool-but-have-you-heard-of-dafny]], [[summary/lean-is-cool-but-have-you-heard-of-dafny]]*
*Last updated: 2026-12-13*
