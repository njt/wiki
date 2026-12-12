# Shopify's Closed-Loop Rust Rewrite

Shopify rebuilt the web app behind millions of storefronts — twenty years of Ruby and Liquid, 5.5% of all websites — in Rust in twelve weeks using a fleet of AI agents behind a "closed-loop software factory", and put it through Black Friday serving 80 billion requests/day at half the CPU and half the median latency. The interesting part is not Rust; it is that the verification loop was built first, and the agents were almost a detail of it.

---

The story's spine is the loop. Shopify refused to write a spec up front because it would have described "the renderer we *believed* we had"; instead correctness meant byte-identical HTML to the Ruby renderer. Half the spec library was mined from existing Ruby integration tests (Prism AST parsing, every check carrying provenance to its original file and line), the other half discovered by differential testing against shadowed production traffic. That backlog of failing specs *was* the agents' work queue — each agent closed specs, removed `known_failure` marks, opened a PR that ran the whole suite plus an independent agent review.

> "Every change needed fast, automatic verification that the new renderer matched the vetted behavior of the old one... So we built the **closed-loop software factory** first."

The ordering matters: the factory existed before the fleet could be useful. An earlier attempt proved it — a slow loop through their shadow-traffic Verifier cost 40+ minutes per guess, which they explicitly credit with teaching them the need for a laptop-fast local loop.

> "Guardrails, however, run only after the code is written. Our architecture gave agents a **pit of success** to fall into in advance."

This is the second lever, and it nuances the pure-loop story: specs judge correctness, but typed stages ("parse, don't validate"), a single batching IO client, and a lint-plus-classifier code checker made wrong code *fail to compile* rather than fail a review. Human engineers drifted from writing code to tuning the guardrails and owning the riskiest tradeoffs.

> "In week 11, during our second company-wide scale test, we failed Rust's traffic over to Ruby and back on purpose. In week 12, with that rehearsal behind us, our largest shops moved."

The infrastructure half is a serious distributed-systems paper in disguise: a binomial-test circuit breaker replacing fixed error-count windows (because one Rust process now carried many former Ruby workers' traffic), Little's-law-derived `pressure` for autoscaling, TLA+ models checked across nine million states, 50M mirrored requests. The Strangler Fig ramp with a validated kill-switch is textbook — until they conclude going all-in was *safer* than running two renderers side by side.

## Take

This is the strongest field report yet that agent fleets reward infrastructure, not prompting. Notably, what made the fleet safe had nothing to do with the agents: a specification format, a strict-expected-failure runner, a coordination message board, and a compiler-enforced architecture. The agents sped up implementation; the loop guaranteed correctness. The article quietly undermines the "rewrite is always a mistake" dogma — but only because a rewrite of byte-for-byte-verified behavior is the one rewrite where the oracle already exists. The Hyrum's Law inventory (Liquid quirks like `a and b or c` parsing right-to-left since 2006) is a sobering appendix: every observable byte was load-bearing for someone.

## Related pages

This is the most complete public account yet of a [[Self-Improving Software Factories]]-style factory running at industrial scale — it strengthens that page's claim that specs and verification, not agent cleverness, are the bottleneck, with the receipts of 20,000 merged PRs to back it. It also complicates [[Rewrite All the Code All the Time]]: normally an anti-pattern, the rewrite becomes tractable when an execution oracle (the old renderer) can judge every byte. Its "specs as the work queue" design is a vindication of the pattern in [[AI Agents Need Clear Specs]] — here the specs are not prose plans but machine-checkable Given-When-Then JSON with strict expected failures. And its differential-testing discovery loop extends [[The Coming Need for Formal Specification]]'s argument that production traffic, not human-authored specs, should be the source of behavioral truth.

---
*Sources: [[raw/rust]], [[summary/rust]]*
*Last updated: 2026-12-13*
