# Lynx — Laws in Elixir, Proofs in Lean

José Valim announces Lynx, a tool for formally verifying Erlang/Elixir programs by writing properties ("laws") in the source language and proofs in Lean, with the translation done automatically against a Lean model of the Erlang runtime. Its thesis: coding agents change the economics of formal verification, making explicit proofs practical — humans own the specification, agents own the proof.

---

Valim's motivation is the familiar expressiveness gap: types prove too little (`List[Int] -> List[Int]` is satisfied by a sort that returns `[]`), property-based testing can only finitely sample infinite inputs. Laws close the gap — totality, roundtrip, equivalence, idempotence, algebraic laws — and each `expects:` law doubles as a proof of totality. But he is refreshingly unselling about what a law proves: a roundtripping JSON encoder says nothing about emitting spec-compliant JSON, and the `sum` algebraic law is also satisfied by `length`.

The verification story is mixed embedding: Erlang/Elixir functions become Lean functions (shallow), processes become an explicit transition system (deep), verified over all interleavings with sleep-set reduction. Whole-program analysis only — nothing touching sockets or ports. Proofs are checked by Lean's kernel with all axioms but `propext`, `Classical.choice`, `Quot.sound` rejected, and re-checkable by multiple independent kernels.

The part this wiki cares most about is the division of labour:

> Humans are responsible for specifying what correctness means, while coding agents can take care of proving it.

Laws are plain Erlang/Elixir so a human can review them with existing knowledge; proofs are delegated because the kernel makes an invalid proof impossible (barring kernel soundness bugs). That is a cleaner trust boundary than almost anything else in the agent-verification space: the artifact the human must judge is in a language they already read, and the artifact the agent produces is mechanically checkable.

He is equally candid about the cost side. SMT verifiers (Dafny, Why3) were rejected for solver instability and slow verification; proof assistants trade that for maintenance — hand-written proofs are tied to the shape of the translated code and must be updated when code, runtime, or Lean versions change. The bet, following Victor Taelin, is that agents absorb that maintenance burden.

---

## Key quotes

> "the proofs are written about the actual Erlang/Elixir code, instead of a model (which may drift) or a compilation artifact (which typically checks lower-level guarantees)"

The core design claim: verifying the source you wrote, not a model that can silently diverge from it. Worth contrasting with approaches that verify a separate formal model and hope the code matches.

> "Assumptions that are too strong make a law hold vacuously, while missing assumptions make it false, and therefore unprovable, so review `requires:` as carefully as `expects:`"

The specification-is-hard admission embedded in the tool itself. Vacuous truth is the classic formal-methods failure, and Lynx surfaces it as a review discipline rather than hiding it behind automation.

> "humans are responsible for specifying what correctness means, while coding agents can take care of proving it"

The thesis in one line, and arguably the sharpest statement of the post-agent division of labour anywhere in the wiki: the durable human artifact is the law, not the proof.

## Themes

#concept (mixed embedding; law/specification as artifact) #tool (Lynx, Lean) #pattern (human-specifies/agent-proves)

## Analysis

This is the most concrete realization yet in the wiki of the "specs as the durable artifact" argument: here the spec is not prose, not even a model — it is an executable property in the implementation language itself, so spec and code cannot drift apart by construction. That strengthens [[Rewrite All the Code All the Time]]'s claim that only formal specifications can support regeneration, and it gives [[The Coming Need for Formal Specification]] a shipping artifact rather than a forecast.

The honest counterweights matter. Laws underdetermine behaviour (the `length`-as-`sum` example is a gift to spec sceptics), the whole-program-analysis limitation fences off anything touching the outside world, and proof maintenance is a real recurring cost that the "agents will do it" answer assumes rather than demonstrates. Against [[Why Rocq Is Better Than Lean for Program Verification]], Valim's Lean choice is explicitly pragmatic — agent and model ecosystem momentum, not technical superiority — which is a data point that tool selection for formal methods is now being decided by AI ecosystems, not proof theory. And against [[Four Provers, One Theorem (blueberrywren)]], Lynx is a bet that proof UX problems can be routed around by delegating to agents, rather than solved in the proof assistant itself.

## Related

- [[Rewrite All the Code All the Time]] — strengthens its formal-specs-or-nothing argument with a working tool where the law is the durable artifact and the code is provable against it.
- [[The Coming Need for Formal Specification]] — turns that prediction into a shipped Hex package with a concrete human/agent division of labour.
- [[Why Rocq Is Better Than Lean for Program Verification]] — complicates its technical case: Valim picks Lean for agent-ecosystem reasons, implicitly conceding Korkut's technical points.
- [[Four Provers, One Theorem (blueberrywren)]] — nuances its automation-vs-interactivity finding: agents as proof writers change what "proof UX" even means.

---
*Sources: [[raw/formally-verifying-erlang-elixir-programs-with-lean]], [[summary/formally-verifying-erlang-elixir-programs-with-lean]]*
*Last updated: 2026-12-06*
