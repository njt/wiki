# GenDB-V — AI-Generated and Formally Verified Database Systems

A VLDB paper showing AI agents synthesizing database engines that are simultaneously workload-specialized (5.7–61× faster than DuckDB/Umbra) and formally verified against a fixed SQL semantics — and using that verification machinery to expose wrong answers in human-built and testing-based systems alike.

---

GenDB-V's design insight is a trust separation. A deterministic pipeline translates SQL + schema into *fixed formal synthesis targets* derived from SQLSpec, a Verus formalization of SQL semantics that models the parts idealized relational algebra omits: NULLs, duplicate rows, three-valued logic, runtime errors, and the fact that SQL permits multiple valid results (tie orders, OFFSET/LIMIT). The agent never touches the spec. It co-designs storage layouts and execution code, proves them correct in three layers (storage reader contracts → loop invariants → bridge lemmas connecting physical loops back to SQLSpec), and an independent Verus/Z3 pipeline admits only fully proved code. Because proofs are expensive, agents prototype and profile unverified first, then prove only the fastest design. A robustness loop then has agents attack their own code with valid-but-adversarial databases and generalize it.

---

## Key quotes

> "GenDB-V generates the targets outside the agent's control, so agents cannot hallucinate or weaken them."

This is the whole ballgame. Every scheme where the LLM writes both code and its own acceptance criteria collapses to the model grading its homework; here the specification is deterministically compiled from SQL text and schema before the agent ever runs. Compare [[Reticle — The Proof Layer for AI Agents]] and [[LLM-as-a-Verifier]] — GenDB-V is the strongest version of that pattern: the verifier isn't a second model, it's Z3.

> "Passing tests does not prevent silent wrong answers on other valid inputs."

The paper's sharpest empirical finding. Bespoke OLAP (testing-based LLM synthesis) returns wrong results for 16 of 28 templates on valid databases the tests never covered — 32-bit price overflow in Q1/Q6/Q14/Q15, an order with 70 lines exceeding a hardcoded limit of 64, an empty result encoded as a large negative constant that real sums can fall below. And the human-built world isn't clean either: Umbra 26.08's group-join MIN/MAX returns 0 for all-positive groups, and the paper cites SQLancer++ finding 140 logic bugs across 18 systems. Testing finds bugs; only a proof covers every valid input.

> "The initial code does not generalize: 595 of its 750 runs on the attack databases and 1,215 of its 5,060 runs on the held-out databases are very slow. The robust code has no very slow run."

Robust code synthesis is agents red-teaming their own workload-specialized code. Specialization to one database state is exactly the failure mode of every "one-size-fits-one" generated-engine proposal; the attack/generalize loop turns that from a silent cliff into a measured, iterated margin. Note the honest cost: 8% slower on the given database, and still not fast on *all* valid databases (an empty-result query must scan everything without metadata).

> "Specifications, contracts, and proofs account for [70–77%] of the generated code."

The economics are inverted from ordinary code generation: the executable is the cheap part, the proof scaffolding is the product. At ~$3.2k for robust TPC-H synthesis and a seL4 baseline of ~20 person-years, the cost argument for machine-generated proofs is the paper's quiet headline.

---

## Themes

#concept #pattern — **Fixed targets, free implementation.** The spec constrains *what*, never *how*; the representation predicate φ is agent-defined but must be proved lossless (two different logical databases cannot map to the same storage — so a recovery function must exist). This is design-by-contract hardened into math, and it's what makes untrusted optimization safe.

#concept — **Three-layer proof decomposition.** Reader contract → loop invariant → bridge lemma keeps each verification step small enough for Z3 and small enough for an agent to actually construct. A direct proof against recursive SQLSpec definitions would be intractable; modularity is the enabling trick.

#pattern — **Prove the winner, not every candidate.** Performance-first exploration decouples cheap empirical search from expensive verification — the same economy that [[Loop Engineering Optimizing Code Generation and Verification]] advocates generally, here with a verifier as the final gate rather than a test suite.

#tool — **Verus + SQLSpec** as the substrate: proofs are erased at compile time, so verified code runs at native speed with zero runtime proof overhead.

---

## Opinion

This is one of the most consequential papers for the "agents write the software" thesis, because it attacks the two strongest objections at once. Performance: generated specialized code beating DuckDB and Umbra on both a memorized benchmark (TPC-H) and an unfamiliar one (SEC-EDGAR, built to defeat training-data leakage) suggests the speedups are real synthesis, not recall. Correctness: instead of shrugging at wrong-answer bugs, the paper makes them structurally impossible — and then uses its own rig to catch Umbra napping.

Caveats worth holding onto. The trusted foundation is genuinely large: SQLSpec, the deterministic translator, Verus, Z3, and the Rust toolchain are all trusted, and SQLSpec is verified against *PostgreSQL documentation*, not PostgreSQL. A bug in SQLSpec is a bug every generated engine shares, invisibly. The guarantees cover read-only analytical workloads; parallelism is fork-join over immutable storage; robust synthesis isn't yet applied to the general engine. And the storage policy (no materialized results) is what makes the comparison fair — engines like JetStream buy speed by precomputing, which GenDB-V forbids on principle. The right reading is not "synthesized engines beat engineered ones" but "the target-then-verify loop makes aggressive, fragile optimization *safe to ship*, which is precisely what allows it to be aggressive at all."

---

## Relations

This paper is the heavyweight existence proof for [[LLM-as-a-Verifier]] and [[Reticle — The Proof Layer for AI Agents]]: not an LLM judging output, but an SMT checker admitting nothing unproved, with the spec pinned outside the agent's reach — it strengthens their argument from "plausible pattern" to "measured 5–60× with correctness."

It complicates [[Full-Stack Verification Is the New Trend]] by showing what full-stack actually costs: 70% of the generated artifact is specification and proof, and the trusted base (SQLSpec's fidelity to real SQL) becomes the single point of semantic failure.

It nuances [[Loop Engineering Optimizing Code Generation and Verification]] with a discipline that ordinary loop engineering lacks: the verification target is fixed and adversarially insulated from the optimizer, and robustness against distribution drift is a first-class loop stage, not an afterthought.

It sits alongside [[ZIL — Relational Language Embedded in Lean 4]] and [[Lynx — Laws in Elixir, Proofs in Lean]] as evidence that language/proof-integrated systems are where agent-generated code becomes trustworthy, and against the testing-only mindset documented in [[Finding Bugs in DuckDB with Property-Based Testing]] — excellent for finding bugs, structurally incapable of proving their absence.

---
*Sources: [[raw/2611-02779v2]], [[summary/2611-02779v2]]*
*Last updated: 2026-12-25*
