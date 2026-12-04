# Ephyra — Datadog's Agentic Property-Based Testing

Datadog Research's Ephyra is an open source property-based testing library where coding agents write and evolve the input generators rather than the properties: humans state the rules ("sorting preserves elements", "no memory violations", Ternary Logic Partitioning for SQL), agents hill-climb generator quality against coverage and test feedback. Across 26 heavily-tested open source systems it produced 535 novel upstream bug reports, 313 already fixed — including decade-scale fossils like a 24-year memory-safety hole in OCaml and a 21-year exponential parse blow-up in PostgreSQL.

---

## How it works

- **Division of labour**: engineers define *properties*; agents optimise *generators* (and mutators) in a feedback loop, e.g. BitsEvolve. A property is an abstract rule that applies to every database and query; the generator determines whether testing actually reaches a given code region.
- **Vocabulary accumulation**: when a new feature is added to the generated input space, it "becomes part of the generator's vocabulary" and can expose bugs in that feature *or in its interactions* with already-tested features. Coverage growth is cumulative and combinatorial, not just additive.
- **Optional full autonomy**: the engineer can stay outside the loop entirely — the agent selects new regions to cover and can triage, deduplicate, locate, "and perhaps even fix" bugs.
- **Not a Datadog product**: experimental, Rust, language-agnostic targets, with case studies and a CLI in the repo.

## The bugs, and what they prove

The bug lifetimes range from one day (DuckDB `LIMIT 1` returning three rows) to 24 years (OCaml). The showstoppers:

- **OCaml, 24 years**: a non-exhaustive match jumped through a wild pointer instead of raising `Match_failure` — a memory-safety violation in plain, *safe* OCaml. This is the most philosophically loaded find: property testing reaches through type-system guarantees into the runtime.
- **PostgreSQL, 21 years**: `a BETWEEN b AND c` rewritten as `a >= b AND a <= c` copies `a`, doubling work per nesting level — a 670-byte query needed ~100 GB to parse and could not be canceled.
- **SQLite, 13 years**: three `DELETE` statements made SQLite report its own database as malformed; the first bug Ephyra ever reported.
- **QED, 4 years**: a SQL equivalence prover read every decimal constant as a 32-bit float, so it "proved" `0.1` and `0.100000001` equal. A prover with a precision bug is a nice joke about verified systems — the formally verified systems in the corpus were not exempt either.
- **Lean 4, 4 months**: `5` and `5.0` treated as different float patterns, and both the compiler and the proof checker agreed on the wrong answer. Fixed the day after reporting.
- **LiteLLM, 11 months**: with `stream=True`, a tool call ended with `finish_reason: "stop"` and was silently skipped — an AI-tooling bug found by a testing agent, in the plumbing agents depend on.

## Key quotes

> "Coding agents are increasingly better at writing software. Verifying that the software behaves correctly is still difficult: Code review can miss subtle interactions, and traditional testing methods are overwhelmed with the volume of AI-written code."

The framing is exactly right: Ephyra is a response to the verification bottleneck, not to generation.

> "Once a feature is added to the generated input space, it becomes part of the generator's vocabulary. This can reveal bugs both in the feature's implementation and in its interactions with the features already under test."

Interaction bugs are the payoff of generator evolution — the reason a 13-year-old corruption bug survived extensive testing is that no generator ever composed the three `DELETE` statements in the right shape.

> "Finding novel bugs in well-tested systems such as SQLite and PostgreSQL is a traditional way to evaluate testing tools, but it leaves many questions unanswered."

Refreshingly honest: no reliability, cost, or generality numbers yet, and every bug was human-validated before submission. The autonomy claim is aspirational, not demonstrated.

## Themes

#concept (property as durable artifact, generator as optimisable) #tool (Ephyra) #pattern (agent-in-the-verification-loop, vocabulary accumulation) 

## Analysis

The design intuition is strong and, unlike most "AI does X" testing posts, it is grounded in a real research lineage: TLP had already found hundreds of production database bugs before anyone pointed an agent at it. What Ephyra adds is the thing property-based testing always lacked — the generator. Writing good generators is the expensive, expert-bounded part; agents are plausibly good at exactly that, because generator quality is cheap to measure (coverage, finds per run) and the loop can run unsupervised.

The weak point is the evaluation. "535 bugs" is impressive but is not a controlled measurement — the authors admit it themselves. The genuinely interesting science is ahead: does generator optimisation find bugs a fixed generator would not, at what token cost, and how much of the triage burden can be automated without dumping junk on maintainers? Also unresolved: the properties are still human-written. TLP is decades old. The claim that agents only need the properties, not the generators, is the load-bearing assumption, and this post gives evidence for it without testing its limits.

There is also a quiet irony worth noting: a testing agent found a bug in LiteLLM's streaming that silently drops tool calls — the very infrastructure agentic systems are built on. The verification loop is starting to test its own substrate.

## Relation to the wiki

- [[A Contemporary Vocabulary for Testing (Keleş)]] — by the same author (Alp Keleş); Ephyra is that paper's oracle/method split turned into a working system, and the vocabulary paper's insistence that methods are separable from oracles is what makes agents-writer-generators coherent.
- [[Agentic Property-Based Testing]] — the Anthropic workshop paper on LLM-mined property tests; Ephyra strengthens it by moving from Python packages to systems software (OCaml, SQLite, PostgreSQL) and by making generator *evolution*, not just test writing, the agent's job — while both share the same honest triage discipline.
- [[How SQLite Tests Software]] — SQLite's in-house deterministic, coverage-driven testing culture is exactly the "extensive testing" that failed to catch the 13-year corruption bug; Ephyra shows what a generator-evolution loop finds outside that harness.
- [[A New Era for Software Testing]] — antirez's agentic-QA checklist approach is the lightweight sibling; Ephyra complicates it by showing the high-formality end (properties + shrunk reproducers) is also automatable, not just exploratory QA.

---
*Sources: [[raw/agentic-property-based-testing-with-ephyra]], [[summary/agentic-property-based-testing-with-ephyra]]*
*Last updated: 2026-12-04*
