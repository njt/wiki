---
url: https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/
title: "Agentic Property-Based Testing with Ephyra"
author: Alp Keles
date_fetched: 2026-12-04
date_published: 2026-12 (approx; paper appears at POPL 27 FTfP workshop, January 2027)
topics:
  - guardrails-and-feedback-loops
  - software-engineering-craft
---

Datadog Research's post introduces Ephyra, an open source (Rust) property-based testing library in which coding agents write and improve the input generators. Engineers define the properties — from "no memory violations" to domain-specific ones like Ternary Logic Partitioning for SQL — and the agent optimises generators in a loop, guided by test feedback and coverage, potentially with the engineer entirely outside the loop.

The results are the headline: 535 unique, previously unknown bugs reported upstream across 26 well-tested open source systems, with 313 already fixed by maintainers. Standouts include a 24-year-old memory-safety bug in OCaml (a wild jump instead of `Match_failure` in safe code), a 21-year-old exponential parsing blow-up in PostgreSQL (`BETWEEN` rewriting, ~100 GB of memory at 26 nesting levels), and a 13-year-old database-corruption bug in SQLite triggered by three `DELETE` statements. Other finds hit Lean 4, DuckDB, FoundationDB, DataFusion, the QED SQL prover, and LiteLLM (streaming silently dropping a tool call).

The method builds on a long research lineage — TLP alone found hundreds of production database bugs before LLMs — but adds agentic generator evolution: each feature added to the generator becomes part of its "vocabulary" and can expose bugs both in that feature and in its interactions with already-tested ones. The authors are notably honest about the limits: they personally validated every bug, and they call for clean-room experiments measuring reliability, cost, and generality rather than treating novel-bug counts as the evaluation.
