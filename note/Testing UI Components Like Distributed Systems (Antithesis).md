# Testing UI Components Like Distributed Systems (Antithesis)

Antithesis applies its deterministic, generative-testing methodology — built for databases and blockchains — to UI components, via a deliberately from-scratch component library (anta.design), exhaustive configuration coverage, and a scenario/interaction fuzzing pair (Hegel + Bombadil) that found the same real bug in 150+ open-source libraries.

---

## The Argument

The post starts from an uncomfortable observation: AI-generated code hasn't solved UI reliability, and may be making it worse. Antithesis's response is not a better linter but a better *coverage model*. Application tests check business workflows and assume the components underneath work; the component library's job is to make that assumption true, and nobody systematically tests it.

Two layers of correctness:

1. **Configuration coverage** — the finite space of prop combinations. A button alone had 53,760 valid configurations; they covered 100% of it and found broken visual combinations (e.g. `small` + `underlined` + `rounded`). They explicitly pitch this as a more comprehensive success metric than code coverage.
2. **Behavior over time** — the interaction space, which is unbounded. Here they shift from enumeration to generation: **Hegel** generates scenarios (mount/unmount, props changing over time), **Bombadil** performs interactions and checks invariants via snapshots — slider value stays in range, one radio selected, no memory leaks, disabled controls stay disabled.

The showcase bug is beautifully small: open a dropdown, set `disabled=true` while it's open, click an option — the selection changes anyway. Three actions, one interleaving, invisible to any test written from the happy path. And it turned out to be *everywhere*: they reproduced it across 150+ open-source libraries and filed PRs against essentially the entire ecosystem (Vuetify, Mantine, Ant Design, MUI, Radix, Grafana UI, Angular Material...). Roughly 40+ merged, many open, some closed with "not a bug."

## Key Quotes

> "As a web application developer, you shouldn't have to test whether a popup closes when you press 'Close'... The component library should take care of that."

A clean division of testing labor that the ecosystem has quietly failed to honour. Libraries ship with demo-driven tests, not invariant-driven ones.

> "Traditionally, measure of 'successful' testing comes from code coverage. But we think that aiming for configuration coverage is a more comprehensive approach."

The most transferable idea in the piece. Code coverage measures what lines executed; configuration coverage measures what states the system was *in* — the same insight antirez reached from the other direction in [[A New Era for Software Testing]] ("covering all the lines does not mean covering all the possible states").

> "Even LLMs analyzing source code can't reliably predict what will happen when software actually runs. Instead of trying to predict every possible scenario, we should generate scenarios and check whether our components behave as expected."

A pointed anti-static-analysis stance with direct relevance to the agentic-coding debate: verification must *run*, not read.

> The dropdown "was opened, but became disabled before the user finished interacting with it."

This is a race condition wearing a UI costume — the same interleaving pathology Jepsen hunts in databases, which is exactly why the Antithesis toolkit transfers.

## Themes

#concept #pattern #tool

## Opinionated Take

This is the most convincing UI-testing argument I've seen, precisely because it refuses to treat UI as a special snowflake. The DOM, browser APIs, and framework lifecycles *are* a chaotic concurrent environment; the disabled-dropdown bug is a genuine temporal-logic violation, not a styling nitpick. The 150-library PR campaign is the proof of work: one three-step interleaving, found mechanically, reproduced across the whole ecosystem — that's what invariant-driven testing buys that example-based testing never will.

The honest wrinkle, which the authors concede, is that **correctness itself is contested**: dozens of maintainers rejected the fix as intended behavior or the app's problem. An oracle problem hides inside every "obvious" invariant. That's not a flaw in the method — it's the method surfacing a specification disagreement that example-based testing never surfaces because nobody ever writes the test. The method's real product is the argument, not just the bug.

Also worth noting the honest self-awareness: they built a component library "something nobody should do" purely to stress their own tooling. That's a rare and healthy posture — a testing company eating its own dog food in a domain where it has no home advantage.

## Relations

This strengthens [[Computers Are Bad, Actually (Kyle Kingsbury, Jepsen)]]: Kingsbury's generative-testing and fault-injection doctrine, delivered *at Antithesis*, is here applied to a new domain — the disabled dropdown is a UI analogue of his indefinite-error interleavings. It sharpens [[A New Era for Software Testing]]'s "states, not lines" critique into a concrete, enumerable coverage metric (configuration coverage) with a production-grade implementation. And it nuances [[Agentic Property-Based Testing]]: Anthropic's agents infer *properties* for fuzzing in Python; Antithesis hard-codes invariants and generates *scenarios* in the browser — complementary halves of the same invariant-checking program, with Antithesis finding the ecosystem-wide bug class that property inference alone might miss.

---
*Sources: [[raw/reliable-ui]], [[summary/reliable-ui]]*
*Last updated: 2026-12-08*
