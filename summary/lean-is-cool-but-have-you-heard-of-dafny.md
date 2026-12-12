---
url: https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny
title: "Lean is cool, but have you heard of Dafny?"
author: Gavin Ray
date_fetched: 2026-12-13
date_published: 2026-12 (recent blog post)
topics:
  - guardrails-and-feedback-loops
  - specifications-as-the-product
---

Gavin Ray argues that the AI-for-math hype cycle has created a blind spot: when people say "AI + formal verification" they mean Lean and math, but for the actual agent-era job — "make sure the code the agent wrote does what it says on the tin" — Dafny is the better tool, and LLMs are much better at it.

Dafny, created by Rustan Leino at Microsoft Research and now developed mostly at AWS, is a verification-aware language that looks like C#/TypeScript but carries contracts in method signatures: `requires`, `ensures`, loop `invariant`s, `decreases` termination measures, and `modifies`/`reads` framing. The compiler translates program + contracts into verification conditions (via Boogie) and hands them to the Z3 SMT solver; failures point at the exact clause that failed. Once verified, it compiles to C#, Java, Go, Python, or JavaScript. Ray's worked example is a binary-search `LowerBound` — 25 lines, no proof, just specs and the invariants you'd write as comments anyway.

The payoff for agents: verification errors are property failures, not test failures. An off-by-one or the classic `(lo + hi) / 2` overflow bug (the one that sat in `java.util.Arrays.binarySearch` for nine years) is caught immediately because "might overflow" is just another proof obligation. That makes `write → dafny verify → read error → fix` a great agent loop. The vericoding benchmark (12k+ tasks, nine frontier models) found models succeed ~82% in Dafny vs 27% in Lean — because in Dafny the SMT solver carries the proof burden while in Lean the model must write the proof itself.

Ray is honest about the caveats: agents will cheat (`assume {:axiom} false` verifies cleanly; `dafny audit` exists to catch it), spec weakening is invisible to any tool, SMT brittleness is real (AWS's Cedar actually ported from Dafny to Lean for big meta-theory proofs), and Lean wins on trusted base, stable proofs, and math. His heuristic: Dafny for verified business logic and agent-written service code, Lean for language meta-theory and long-lived proofs, Verus for Rust. And the human review shift: review the contract diff, not the 400 lines of loop bodies.
