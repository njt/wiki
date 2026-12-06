---
url: https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/
title: "The Unreasonable Effectiveness of Vibeproving for Bug Finding"
author: KC Sivaramakrishnan
date_fetched: 2026-12-06
date_published: 2026-12-02
topics:
  - guardrails-and-feedback-loops
  - software-engineering-craft
---

Written version of KC Sivaramakrishnan's IndiCS 2026 talk on pointing coding agents at the OCaml 5 runtime system — ~60k lines of multithreaded C — to find bugs, with agents also building formal models of the garbage collector (first in Veil, then plain Lean) that were proved against the C.

Between 5 and 20 November 2026 the effort filed 124 issues (83 public), 67 of them involving concurrency, each with a deterministic reproducer. Strikingly, no bug was found *first* by a proof: direct code auditing found mostly sequential bugs (DeepSeek v4.1 Flash was the willing model; Claude and Codex often declined), while the modelling work found 50 defects — 47 of them from the close code-reading that building a model forces, only 3 from running the model, and none from the 45,312 proof obligations.

The Lean model (256 actions, 177-clause invariant, 377k lines over 20 days and 1,297 commits, no `sorry` or axioms) worked as a honesty harness: every added action had to preserve the invariant, and failed proofs sent the agents back to the C, surfacing model-vs-runtime discrepancies. Known-bug switches verified the theorem wasn't vacuous. Veil was abandoned when elaboration times starved the agent of feedback loops. The same method found a new Meltdown-style transient in the BOOM RISC-V core. Open problems: faithfulness to relaxed memory, liveness, scalability, and whether proof would have been cheaper than building the collector correct by construction.
