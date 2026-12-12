---
url: https://buttondown.com/hillelwayne/archive/formal-methods-theater/
title: "Formal Methods Theater"
author: Hillel Wayne
date_fetched: 2026-12-13
date_published: 2026-12
topics:
  - software-engineering-craft
  - guardrails-and-feedback-loops
---

Hillel Wayne (TLA+ practitioner and author) coins "formal methods theater": performative verification that makes software no safer, exactly as security theater is performative security. His trigger is the current wave of AI labs and startups claiming to "prove code correct" now that agents can handle the boring parts of formalization.

The piece is a diagnostic checklist of tell-tale signs. The core ones: using TLA+ or Lean without evaluating whether they're the right tools; "proving" things formal methods can't help with (laundering a unit test through Lean); having an AI write a spec you can't read; being unable to answer "what if the spec doesn't match the code?"; not knowing what properties you proved; piling up weak unit properties; not knowing the environmental assumptions your proof depends on (`(Spec && Assumptions) => Properties`); name-dropping Curry-Howard for a language without dependent types; not testing code you've proven correct; and — the amalgamation — believing the code is proven because the AI told you so.

Wayne's sharpest point is that blindly trusting an AI's claim of proof trades the problem of formalizing software for "the twin problems of AI correctness and AI alignment": the AI may have proved a trivial unit property of one function and you'd never know. He closes by warning against overfitting to the list — some of these are fine when done by people who actually know formal methods — and appends newsletter items (an Antithesis webinar on property-based testing, a puzzle hunt, a charity drive).
