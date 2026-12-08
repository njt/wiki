---
url: https://antithesis.com/blog/2026/reliable-ui/
title: "Reliable UI: Testing Components Like Distributed Systems"
author: Antithesis team
date_fetched: 2026-12-08
date_published: 2026-12 (2026 series)
topics:
  - guardrails-and-feedback-loops
  - software-engineering-craft
---

Antithesis — the deterministic-testing company best known for stress-testing distributed systems — turns its generative-testing approach on UI components. They built **anta.design**, a framework-agnostic component library nobody should build ("given how many good, customizable libraries are already out there"), specifically to challenge their own testing technology against a new domain.

Their core reframing: application developers shouldn't have to test whether a popup closes; the component library should. And the right coverage metric for a component library isn't code coverage but **configuration coverage** — every valid combination of props must pass the correctness rules. Even a button had 53,760 configurations, and exhaustive enumeration found visually broken combinations like `small` + `underlined` + `rounded`.

But components aren't pure functions. They live in changing DOM trees, register event listeners, hold internal state, and interact with browser APIs that differ across browsers. So exhaustive configuration coverage is only half the story; the interaction-over-time space is too large to enumerate. Their answer is generative testing with two open-source libraries: **Hegel** generates scenarios (mounting/unmounting, changing props over time) and **Bombadil** interacts with the components (click, drag, type) while checking invariants via before/after snapshots — e.g. a slider stays within min/max, a disabled dropdown cannot change its value, a plot doesn't leak memory across mount/unmount cycles.

That last invariant found a real bug class: a dropdown opened, then disabled, still accepted a selection — a three-step interleaving no test author would think to write. They found the same bug in **150+ open-source component libraries** and submitted fixes: 40+ merged, many still open or closed as "not a bug," revealing genuine disagreement about what UI correctness even means.

The closing argument generalizes beyond UI: most software is a state machine whose state space outstrips both human brains and LLMs reading source code. Instead of predicting scenarios, generate them and check invariants.
