---
url: https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean
title: "Formally verifying Erlang/Elixir programs with embedded Lean proofs"
author: José Valim
date_fetched: 2026-12-06
date_published: 2026-12-01
topics:
  - specifications-as-the-product
  - software-engineering-craft
---

José Valim introduces Lynx, a Hex package that lets you write "laws" (properties) in plain Erlang/Elixir and prove them in Lean, with proofs checked against the actual program text rather than a drifting model or a compiled artifact. Lynx implements a Lean model of the Erlang runtime (data types, processes, message passing, the process dictionary) and uses mixed embedding: functions are shallow-embedded as Lean functions, processes as an explicit transition system, with sleep-set reduction over all interleavings.

The framing that matters for this wiki: humans specify, agents prove. Valim argues the rise of formal verification is driven by coding agents — Lean's kernel rejects `sorry`, `native_decide`, and any axiom beyond the three standard ones, and proofs can be rechecked by multiple independent kernels, so proof-writing is safely delegable in a way code generation is not. Law-stating, by contrast, should stay human-in-the-loop because a law is a specification, and a badly stated one holds vacuously (over-strong `requires:`) or is simply false (missing assumptions).

The piece is honest about trade-offs: unlike SMT-based verifiers (Dafny, Why3, which Valim rejected for solver instability), hand-written Lean proofs are coupled to the shape of the code and must be maintained when code, Erlang, Elixir or Lean versions change — work he again assigns to agents. He credits Victor Taelin's argument for explicit proofs plus agent labor, and chose Lean over F* partly because coding agents and fine-tuned models (e.g. Mistral's) target it.
