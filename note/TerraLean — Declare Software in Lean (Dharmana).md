# TerraLean: Declare Software in Lean (Dharmana)

Prudhvi Dharmana's write-up of TerraLean, HumpbackAI's platform where policy applications are declared as a DSL embedded in Lean, with every action a proved function and live migrations applied by the platform. It is the most concrete attempt yet to make "agents write the software, proofs write the reliability" into a product, complete with honest failure data.

---

The argument starts from a familiar pain: policy software (CI scheduling priorities, staged rollouts, agent decision registries) is boring to build and maintain but must never lose data. Wrapping their own Linear clone (Curvier) into service for these jobs worked badly — a one-line policy change took the whole PR/CI/release road. A plain YAML-style DSL fails for a sharper reason: nothing stops an agent defining `finish_issue` and `remove_evidence` and then running them in order, leaving a done issue with no evidence. The fix is to embed the DSL in Lean, so each invariant becomes a theorem ("A done issue always has evidence") that the model must prove, with Lean's kernel as the referee and installs denied for proofs with holes.

Two consequences follow from full declaration. First, performance: a data-flow DAG over views and actions lets the platform pick indexes and caches itself, "proved" equivalent to the naive approach — the agent writes plainly and the platform optimises. Second, schema evolution: version upgrades declare record conversions, the platform migrates live with dual-writes and a cutover, and there is no migration script. The author is candid about the boundary: proofs cover the rules, not the assumptions behind them — five proved CI rules still caused five incidents because "a new machine starts within a couple of minutes" was false.

> "I want to tokenmaxxxx on the hard problems, and keep my own attention for the decisions that matter."

The division of labour this implies — model writes proofs, kernel refuses bad ones, human owns the assumptions — is the same split formal-verification-for-agents sources keep arriving at. CurvierV2, rebuilt by Opus 5.5 medium in under an hour for under $20 of tokens against a month and $1,525+ for the original, is a striking data point; but the five failed checks (missing search, case-sensitive sort, no "not labelled" filter) are all specification-translation gaps, not proof failures — the model didn't misprove anything, it mis-expressed the requirements.

## Key themes

- #concept — proofs as the refusal mechanism for agent-written policy: the DSL only admits apps whose invariants compile and prove.
- #tool — TerraLean itself: declared apps, derived indexes/caches, dual-write live migrations, `terraleans apply`.
- #pattern — human attention reserved for assumptions about the world, not for code; the platform owns the SDLC underneath the policy.

## Analysis

The strongest part of the piece is intellectual honesty. Dharmana reports the benchmark results including the five check failures, names the incidents that proofs did not prevent, and admits the spec-to-TerraLean translation is the weak link — which is exactly where the risk lives in this architecture. The elegant claim, "some things hold for every app," does real work: proving action-atomicity and declared refusals once, at the DSL level, and letting every app inherit them is a much better economics of proof than proving each program.

The weakness is that the pitch leans on policy software chosen for being verifiable-by-construction. A Linear clone with search, filters and board ordering is precisely the kind of app where the proofs say nothing about whether the product behaves usefully — and it is where all five failures occurred. TerraLean is best read not as "we proved our app correct" but as "we moved the boring reliability floor into the platform and bought speed by giving up per-app optimisation." Whether Lean's proof burden scales to agents writing thousands of policy changes a day, or becomes a new bottleneck the model must satisfy, the post doesn't test.

This source strengthens [[Ship Your Interpreter (Basis)]] — both make the compiled/checked artifact itself the ground truth rather than tests — and nuances [[Lynx — Laws in Elixir, Proofs in Lean]] by embedding the DSL in Lean from the start rather than bolting proofs onto an existing language. It complicates [[Agentic Verification]]: verification here is not a loop the agent runs but a gate the platform enforces at install time. And it gives [[Lean Software Production]] a concrete instantiation of "the product is the system that produces software," with live migration as the part SDLC ceremony was always trying to do badly.

---
*Sources: [[raw/2129069043915346019]], [[summary/2129069043915346019]]*
*Last updated: 2026-12-06*
