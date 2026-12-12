# A Reference of Formal Verification Tools (Quint)

Quint's living reference of formal verification tools, organised by approach — model checkers, proof assistants, verification-aware languages, and provers for code you already have — with the unusual feature of tracking which tools have official, community, or research AI tooling (MCP servers, agent skills, proof-writing agents). It is the most complete map available of where formal methods and coding agents are actually touching.

---

The page exists because of a shift in the guardrail conversation: "With AI writing more of the software we all rely on, many teams are working on improving the guardrails that keep software behaving correctly." Tests carry most of the load, but formal methods cover what tests miss — unusual interleavings, edge-case inputs, implicit assumptions. The guide's contribution is taxonomy, not argument: four families of tools, each with a different cost/guarantee/effort trade-off, plus an honest limitations section.

The most notable editorial choice is the "AI tooling" column in the comparison table. Roughly half the tools now have some agent integration, and the pattern is consistent: *official* MCP servers and skills where maintainers are investing (TLA+, Quint, Lean, F*, SPARK, Certora, Nagini), research prototypes where academics see agents writing specs and proofs (AProver for Kani/CBMC, Microsoft's Verus agents, dafny-annotator). This is formal methods doing something remarkable: instead of waiting for users, the discipline is meeting agents where they work — and crucially, "the output is still checked by a model checker or proof kernel, so what you need to review is whether the specification says what you meant."

## Key themes

- #concept — the verification ladder: model → theorem → verified language → property-on-code, each trading expressivity, effort, and closeness to the running code
- #pattern — agents write specs and proofs, kernels check them: the human's review job migrates to "does the spec say what we meant?"
- #tool — a comparison table of ~30 tools with AI-tooling status, making this a de facto market map for verification-facing agent infrastructure

## Key quotes

> "Models are great design documents and serve as a reference for how the software should behave (during testing and production too)."

This quietly makes the case that a model is the durable artifact — an executable specification that outlives implementation churn. It strengthens the argument in [[The Coming Need for Formal Specification]] that the spec, not the code, is what agents should be steered by.

> "A model does not tell you whether the code matches it, so that gap has to be closed separately, with conformance testing techniques."

The honest limitation most formal-methods evangelism skips. Verification buys confidence about a description of the system, not the system itself; the bridge to running code is a separate, continuous engineering problem.

> "Most check one program at a time, so bugs from interactions between services, often the costliest ones, are usually out of reach."

A sharp critique of the on-code verifier family from within its own section — the bugs that hurt most in distributed systems are exactly the cross-process interleavings only model checkers can reach.

> "What you need to review is whether the specification says what you meant."

The AI-era division of labour in one sentence, and the philosophical core of the page: agents can generate the mechanical artifacts, but intent remains the human check.

## Analysis

What makes this source valuable in this wiki is not the tool list itself but the meta-observation embedded in the comparison table: formal verification is being agentified faster than almost any other engineering discipline, and from the tool-maintainer side, not just the research side. Every entry with "Official" AI tooling is a maintainer betting that agents are the adoption path their discipline never had. The bus-factor problem Congdon quoted in [[The Coming Need for Formal Specification]] — every TLA+ expert fits in a schoolbus — is precisely what MCP servers and skills are designed to route around: the agent needs less human expertise to drive the checker, while the kernel keeps the guarantee honest.

The page also nuances the verification-as-guardrail story found in [[Agentic Verification]] and [[Slop into Gold (Lauren Tan)]]. Those sources argue for cheap, fast, deterministic loops (tests, lints, property checks) at the base of the quality pyramid. This reference is the map of what sits above that base: when the deterministic checks aren't enough — concurrent algorithms, protocols, cryptography, smart contracts — there is a graded ladder of heavier artillery, and the guide's "how to choose" section is a decent heuristic for when to climb it (stable code worth proving; fast-changing code gets testing).

One weakness: as a guide maintained by Quint's authors, it naturally foregrounds the TLA+/Quint ecosystem and marks its own tooling "Official" throughout. Read the table as a field guide, not a neutral benchmark.

## Related pages

- [[The Coming Need for Formal Specification]] — this reference supplies the concrete tooling landscape behind Congdon's economic argument; his "bus full of TLA+ experts" talent bottleneck is what the wave of official MCP servers and agent skills is built to bypass.
- [[Ship Your Interpreter (Basis)]] — the Lean end of this reference's proof-assistant family, taken to its limit: a refinement proof over a real compiled interpreter, showing what "verified code you run" looks like when done at full rigor.
- [[Agentic Verification]] — Osmani's cheap-loop verification philosophy is the base of the ladder this reference climbs; the two together give the full gradient from lint to kernel-checked proof.
- [[Specifications as the Product]] — the guide's claim that models are design documents and conformance testing bridges model to code is a tooling-grounded version of spec-as-durable-artifact.

---
*Sources: [[raw/formal-verification-tools]], [[summary/formal-verification-tools]]*
*Last updated: 2026-12-13*
