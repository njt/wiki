# Vibeproving for Bug Finding (Sarkar)

KC Sivaramakrishnan's IndiCS 2026 talk, written up 2 December 2026: a month of pointing coding agents at the OCaml 5 runtime (60k lines of multithreaded C) produced 124 filed bugs with deterministic reproducers, while agents built a proved Lean model of the garbage collector. The punchline is inverted from what you'd expect: the proofs found no bugs — the modelling *process* found almost all of them, and the proofs kept the agents honest while they did it.

---

## What happened

Between 5 and 20 November 2026, agents audited the OCaml 5 runtime C and built a GC model, first in Veil ("TLA+ in Lean"), then directly in Lean after Veil's elaboration times collapsed the agent feedback loop. 124 issues filed (83 public), 67 concurrency-related. The Veil model produced six real bugs while being built, including ocaml/ocaml#15304 — a lost `Weak.set` under a 10-step interleaving — reproduced on real hardware with controls.

The final Lean artifact: 256 actions each citing the lines of C it models, a 177-clause invariant, 45,312 preservation obligations all closed, 377k lines of Lean across 20 days and 1,297 commits — 26k of model, the rest proof. One theorem (`reachable_inv`), parametric in domains/blocks/threads, no `sorry`, no axioms. Vacuousness checked via per-bug switches: turn the fix off, Lean finds the violating run; turn it on, the run is refused.

## Key quotes

> "Although we used the model to prove properties of the collector, none of the 124 bugs was first found by a proof."

The central, almost embarrassing result. The value of formalism here wasn't theorem-proving; it was forcing a precise, checkable reading of the C.

> "Long check times are more of a problem for agents than for people. An agent works well when it can make a guess, get feedback from a check, and try again; what matters is the number of these feedback loops."

Why Veil died and plain Lean won. This is the agent-loop economics argument in miniature: tool choice for agents is really tool-*latency* choice.

> "Modelling forces the agents to read the code closely. Of the 50 defects found while modelling, 47 came from reading, 3 from running the model, and none from the proofs."

Direct auditing found bugs too, but mostly sequential ones — 5 of 22 public issues were concurrency bugs. The intersection-of-features concurrency bugs came from the discipline of modelling.

> "Whenever a proof failed, we found a discrepancy between the model and the C."

Failed proofs as a bug-finding signal in the *other* direction: the invariant acts as a falsifiable spec of the runtime's own assumptions (e.g. the runtime waits for empty minor heaps before marking roots; `caml_register_global_root` doesn't darken — so the clause was dropped because it was false in the runtime, not the model).

> "In my experience, Claude and Codex would often decline to do this kind of low-level bug hunting, or come back with very little. DeepSeek v4.1 Flash was effective for this sort of work."

Also on the BOOM hardware work: "For the attack search we used DeepSeek v4.1 Flash, since Codex and Claude stopped on their safeguards." Model differences here are willingness differences, not capability differences — a note that cuts against uniform model comparisons.

## Key themes

#concept #tool #pattern — verification as an agent guardrail; modelling as a forcing function for reading; feedback-loop latency as the binding constraint on agent tooling; reproducer-with-control as the standard of evidence for bug reports.

## Opinionated take

This is one of the most honest verification-and-agents reports imaginable, because it refuses the headline you'd want. The proofs didn't find the bugs. What they did was three less glamorous things: force total code coverage by an agent that would otherwise skim, catch model-vs-C discrepancies through proof failure, and certify non-vacuousness of the model. That's guardrail work, not oracle work — and it's worth naming that 47/50 defects came from *reading*, which raises the uncomfortable question of whether a cheaper "read the C exhaustively and write down every invariant you'd need" exercise, without Lean, would have found nearly as much. The author half-asks this himself in the closing question: was this worth it versus building the collector correct by construction (the F*-verified GC they already made)?

The feedback-loop-latency point deserves to outlive this talk. "One-action edits took 97 seconds" killing an agent's loop is the same shape as every other harness complaint in this wiki: the agent's unit of iteration is the unit of productivity, and toolchains built for patient humans are agent-hostile.

The faithfulness caveat is the real Achilles heel and the author says it plainly: sequential consistency assumed, relaxed memory reality, no theorem relating model to C, and one model bug found by trace replay. A proved model of an unfaithful model proves nothing about the machine. The bug-switches and recorded-trace replay are patches on this gap, not closures of it.

## Relations

- [[Ship Your Interpreter (Basis)]] — strengthens it: another case of agents producing formal artifacts (a Lean refinement proof) where the formalism, not the model's cleverness, is what makes agent output trustworthy; here the model is proved rather than the binary, and Sarkar's data shows what that discipline actually buys (reading, not theorems).
- [[The Coming Need for Formal Specification]] — strengthens and complicates it: that page argues specs become the durable artifact agents need; Sarkar shows the spec is most valuable *before* it's true — as a reading discipline and a discrepancy detector — and that a proved-but-unfaithful spec is a real hazard.
- [[Agentic Verification]] — nuances it: Osmani's loops (E2E, property tests, differential testing) are cheap-and-frequent; Sarkar's is expensive-and-rare, and the experiment of switching from Veil to Lean is exactly Osmani's loop-speed-as-incentive-design thesis proven at research scale.
- [[We Should Be More Ambitious (Dan Luu)]] — both a confirmation and a caveat: pgrust-style ambition is safe where self-checking verification exists, and 377k lines of proved Lean in 20 days is the strongest such evidence yet; but Sarkar's open question — proof-after vs correct-by-construction — is the cost side Luu's essay doesn't price.

---
*Sources: [[raw/vibeproving-for-bug-finding]], [[summary/vibeproving-for-bug-finding]]*
*Last updated: 2026-12-06*
