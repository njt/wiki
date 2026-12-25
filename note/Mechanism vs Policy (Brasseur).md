# Mechanism vs Policy (Brasseur)

Arne Brasseur's 2022 Lambda Island essay argues that code improves when you rigorously separate *mechanism* (primitive, unopinionated, context-free functionality) from *policy* (opinionated, contextual business logic) — a distinction he traces to the "Rule of Separation" in The Art of UNIX Programming, and which he extends into a full contrast table covering simplicity, testing, reuse, and rate of change.

---

The core move is qualitative, not functional: mechanism code (parse JSON, send an email, render a widget) makes no assumptions about its caller and takes everything explicitly; policy code (a checkout flow, an S3 pipeline) is "just a bunch of opinions" about how things currently work, and should expect constant change. Most real code sits in the muddy middle, and Brasseur's prescription is to push toward the edges of the spectrum.

> "Mechanism are things like parsing JSON, sending an email, or GUI rendering primitives; policy are things like a checkout flow, or a bulk data processing task that reads and writes from an S3 bucket."

The distinction is in *how* the code is written, not *what* it does. This is what makes it a design discipline rather than a layering diagram.

> "It is truly 'Simple' code (in the Simple Made Easy sense), but is often not 'Easy'."

Mechanism is simple in Hickey's sense — few entangled concerns — but requires the caller to spell everything out. Policy is easy but procedural and hard-coded. The trade is explicit: you pay in ceremony at call sites to buy stability underneath.

> "Good mechanism code can live on for years with hardly any changes… Policy code on the other hand is really just a bunch of opinions. This is how we decided that things should currently work. Expect to be tweaking and changing this almost constantly."

The rate-of-change asymmetry is the essay's most durable insight and its strongest test: if code changes constantly, it's policy, and demanding of it the reuse and abstraction you'd want from mechanism is a category error. Policy "reuse" is copy-paste-edit, and that's fine.

> "a lot of code ends up somewhere in the muddy middle ground, being somewhat generic and abstracted, but still making a lot of assumptions that might be true for the library author, but not necessarily for other library consumers."

This doubles as a library-evaluation rubric: most libraries fail the purity test, which explains the familiar experience of fighting a dependency's baked-in opinions.

## Key themes

#concept #pattern

## Analysis

The essay's honesty about the middle ground is its strength. Brasseur doesn't pretend defaults and pragmatism don't exist — he concedes that default parameters "let policy trickle into mechanism" and calls it pragmatic anyway. That nuance separates this from the usual purity sermon: the spectrum is real, and the skill is knowing which direction to push a given piece of code, not achieving purity everywhere.

Two extensions deserve more attention than the essay gives them. First, the testing split maps almost exactly onto the property-based-testing literature: mechanism's explicit input domains are exactly what property tests feed on, while policy's integrated, stateful, churning nature is what makes such tests flaky. Second — and this is where the essay ages *better* than its author could have expected — the mechanism/policy split is arguably the single most important decomposition principle for agent-written code. Agents are excellent at generating mechanism (bounded, verifiable, training-data-dense) and unreliable at policy (which encodes opinions nobody stated). A codebase that keeps the boundary crisp is one where agent work can be confined to mechanism and verified mechanically, while humans own the thin, opinionated policy layer.

Critically, the essay is thin on *how* to find the boundary in practice — the table describes endpoints, not the extraction method. It also leans on a source (TAoUP) whose author Brasseur himself flags as disqualifying, an awkward but honest disclosure.

## Related pages

This refines the simplicity vocabulary that [[Grug Brain Developer]] renders as folk wisdom — both argue for deferring entanglement, though grug's "wait for cut points" is the method Brasseur's essay lacks. The mechanism/policy boundary is the same structural distinction behind [[Libraries over Frameworks]]: a framework is policy masquerading as mechanism, owning control flow the caller should own. Its testing split is the direct ancestor of the property-testing argument in [[Finding Bugs with Property-Based Testing]] — explicit-parameter, context-free code is precisely what generators thrive on. And it quietly complicates [[LLMs Are Not Tools (Rich Hickey)]]: Hickey's own simple/easy dichotomy, which Brasseur cites, turns out to be the sharpest available knife for deciding what to delegate to models and what to keep human.

---
*Sources: [[raw/2022-03-10-mechanism-vs-policy]], [[summary/2022-03-10-mechanism-vs-policy]]*
*Last updated: 2026-12-25*
