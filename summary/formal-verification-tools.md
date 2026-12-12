---
url: https://quint.sh/guides/formal-verification-tools
title: "A Reference of Formal Verification Tools"
author: Quint (quint.sh)
date_fetched: 2026-12-13
date_published: 2026 (living reference, last updated at fetch)
topics:
  - guardrails-and-feedback-loops
  - software-engineering-craft
---

A curated reference page from Quint (the TLA+-flavoured spec language) cataloguing formal verification tools, grouped by approach: write a model and check properties (TLA+, Quint, PlusCal, FizzBee, P, Spin, Ivy, Veil, Alloy, PRISM); write theorems and prove them (Rocq, Isabelle/HOL, Lean 4, Agda); verification-aware languages (Dafny, F*, Why3, Idris); and tools that prove properties on existing mainstream code (Kani, Verus, Prusti, Creusot for Rust; Frama-C, CBMC for C; Gobra, Nagini, SPARK for Go/Python/Ada; Certora and K Framework for smart contracts). It closes with a comparison table, a "new and worth watching" section (Idris 2 successor-style languages, `//@` contract comments in TypeScript, a Lean-embedded Dafny-style verifier), and advice on choosing.

The organising premise is explicitly about the AI era: with agents writing more software, teams are looking for guardrails beyond testing, because formal methods cover unusual interleavings, edge-case inputs, and implicit assumptions that tests miss. Each tool card notes whether AI tooling exists — official MCP servers and agent skills (Quint, TLA+ VS Code, P/PeasyAI, Lean, F*, Nagini, SPARK, Certora), community MCP servers (Isabelle, Agda, Frama-C), or research agents that write specs and proofs (dafny-annotator, AProver for Kani and CBMC, Microsoft's Verus agents, Certora AutoProver).

The page's practical wisdom: models are great design documents but don't tell you the code matches them (conformance testing bridges that); proof assistants give full rigour at high effort; verification-aware languages keep spec and code in one place but require rewriting in a new language; property-on-existing-code tools avoid that but check bounded scopes and one program at a time, so cross-service bugs stay out of reach. Choosing means matching expressivity to the properties you care about, weighing cost of proofs against rate of change, and having a continuous strategy to bridge verified confidence to shipping code.
