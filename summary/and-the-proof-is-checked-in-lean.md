---
url: https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/
title: "And the Proof Is Checked in Lean"
author: Kevin Buzzard
date_fetched: 2026-12-06
date_published: 2026-11-12
topics:
  - guardrails-and-feedback-loops
  - ai-research-and-models
---

Kevin Buzzard (Imperial College Lean mathematician) explains what "this theorem is correct because it was checked in Lean" actually means, prompted by Alice Silverberg's questions and by OpenAI's theorem dump — 722 papers, ~45% with Lean code, three already retracted for a sign error. His thesis: Lean verification is a real signal, but with AI-generated code you must run four tests first, and for most of the OpenAI dump nobody has run them yet.

**Q1 — does the Lean statement match the informal one?** Lean separates statement from proof, and the statement can compile while being trivially false (his `FermatsLastTheorem` over `ℕ` admits the all-zeroes counterexample). Checking statements can require reading thousands to hundreds of thousands of lines of AI-generated definitions — Axiom's classification of finite simple groups sits on 250K+ unverified lines in "Tau Ceti"; the strongest evidence the statement is right is that the AI proved it. Of OpenAI's 290 Lean-carrying theorems, ~38 don't even state the paper's main theorem (paper 194 proves Corollary 5.4, not Lech's conjecture proper).

**Q2 — does it compile?** Anthropic's 13M-line Fermat formalization needed a 96-core, 500GB machine; OpenAI's 640K-line Navier–Stokes resolution compiles on a laptop. And sandbox it — AI-generated Lean code could delete your files.

**Q3 — does the proof prove the theorem as stated?** Millions of untrusted proof lines could redefine `x^n` to `37` or smuggle in an axiom. The one-line answer: `lake comparator`, which checks the trusted statement file and the untrusted proof agree and that only standard axioms are used.

**Q4 — kernel bugs?** Lean has had soundness bugs (one fixed four hours after discovery; OpenAI's audit found more). Buzzard's provocation: "this does not matter," because multiple independent kernels now exist, at least one formally verified down to assembly — `lake comparator --paranoid` requires a reward-hacker to exploit bugs in many systems at once.

Closing twist: even a fully verified Lean proof says nothing about the accompanying PDF — the Navier–Stokes write-up diverges from its own Lean proof, and some experts now AI-informalise the Lean proof to read it instead of the "slop" PDF. Commenters push back on "does not matter" (joint bugs across kernels, Gödel limits of self-verification) and Buzzard defers the kernel-consistency circularity question to experts.
