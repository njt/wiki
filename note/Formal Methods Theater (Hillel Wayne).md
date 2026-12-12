# Formal Methods Theater (Hillel Wayne)

Hillel Wayne, who built a career on TLA+, names the AI-era pathology of **formal methods theater**: performative verification that makes software no safer, the way security theater makes it no more secure. As agents make formalization cheap, everyone is claiming "proven correct," and Wayne responds with a diagnostic checklist of signs that the proof is decoration — from using the wrong tool, to specs the author can't read, to believing the AI when it says the proof passed.

---

## The checklist, compressed

Wayne's signs, grouped:

- **Tool and problem mismatch.** Defaulting to TLA+ or Lean because an AI or the public said so, without asking if they fit; or "proving" things FM can't help with — "laundering a unit test through formal methods."
- **No ownership of the spec.** You can't read the spec the AI wrote; you can't answer "what if the spec doesn't match the code?"; you don't know what properties you proved or the environmental assumptions the proof requires.
- **Weak properties, no testing.** Tons of trivially-refutable unit properties ("`IncCounter` never changes a counter by 2"), and skipping testing of proven-correct code — despite the four ways proofs fail in production (false assumptions, wrong spec, interaction bugs, unusability).
- **Credential and trust signals.** Name-dropping Curry-Howard for a language without dependent types; presenting proofs that don't even compile because nobody ran them.

## Key Quotes

> "Formal methods theater is performative verification without making software any safer."

The coinage itself, explicitly modeled on security theater. It names something the verification-adjacent world has been muttering about since agents started producing Lean repos on demand.

> "You have traded the problem of formalizing your software for the twin problems of AI correctness and AI alignment."

The amalgamation sign, and the essay's center of gravity. Trusting an AI's claim of proof is not verification — it's a new, harder trust problem stacked on the old one.

> "For all you know, the AI took a single function out from deep in your code, encoded a unit test of that function into Lean, proved that one unit test passes... Then you posted a 2,000-word puff piece online about how you solved message queueing forever."

Wayne at his most acerbic — and the reason the essay matters beyond formal methods: it's a field guide to auditable claims in an era where agents can produce impressive-looking artifacts nobody can read.

> "The fundamental equation of formal methods is `(Spec && Assumptions) => Properties`."

The one piece of theory the whole checklist rests on. If you can't state the assumptions, you don't know under what conditions your "provably correct" code is proven — his example is a once-only task that only works under no-concurrency and no-crash assumptions.

## Key Themes

#concept #pattern #tool

## Analysis

The essay is a mirror image of the current spec-verification optimism. [[The Coming Need for Formal Specification]] argues that when code is cheap and review is expensive, formal specification becomes the systematic answer; Wayne is the qa that keeps the answer honest — formalization is only the bottleneck-killer if *you* can read the spec, state the assumptions, and name the properties. Otherwise the review bottleneck hasn't moved upstream; it's been renamed.

It also sharpens [[Vibeproving for Bug Finding (Sarkar)]], which found that the proofs found no bugs but kept the agents honest while the modelling process found almost all of them. Wayne's checklist explains why the distinction is easy to get wrong from the outside: "we proved the GC model in Lean" and "the AI proved my code correct" sound identical in a press release, and only one of them involved anyone who could read the proof.

The trust-the-AI sign is the same failure [[Asking an LLM for Confidence Is Not a Measurement]] diagnoses in a different register: an agent's report about its own work is not evidence about the work. And the "didn't test the proven program" sign lands the classic point that proofs and tests answer different questions — [[A Contemporary Vocabulary for Testing (Keleş)]]'s oracle-and-hypothesis framing is exactly the skill Wayne says AI is "still really bad" at: writing good properties.

## Sources

*Sources: [[raw/formal-methods-theater]], [[summary/formal-methods-theater]]*
*Last updated: 2026-12-13*
