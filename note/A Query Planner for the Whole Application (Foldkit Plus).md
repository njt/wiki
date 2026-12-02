# A Query Planner for the Whole Application (Foldkit Plus)

An essay from the Foldkit Plus project arguing that the reactive dependency graph — the blueprint every frontend framework treats as the execution plan — should instead be treated as *semantics* from which a compiler derives cheaper programs. By representing computations and operations as data and applying finite differencing plus algebraic simplification, a whole-application planner can prove that some changes preserve some observations, collapse hundred-step chains to one step, and even invent indexes the developer never wrote.

---

## The argument

Open with a puzzle: a transfer between checking and savings preserves the total balance, and you knew that without computing anything. A reactive runtime, however, sees two changed fields, re-runs a million-account sum, and discovers nothing moved. The essay's thesis is that the information needed to skip that work already exists in the application's business logic — it's just destroyed when we compile everything down to opaque functions and a dependency graph.

The mechanism is a form of discrete differentiation: declare computations as typed expression trees, declare operations as change expressions over pre-operation state, then derive the change of every observation symbolically. A transfer differentiates to `+x` and `−x` which cancel; a hundred-layer affine chain normalizes to a single multiply-add; threshold classifications that overlap at exactly one point cancel downstream. Where the compiler can't prove preservation, it can still factor: differentiating customer exposure against a price change yields a grouped product/customer quantity summary — a relational query and an index "the developer never declared."

## Key quotes

> A dependency graph can tell us that the total might change. The semantics of an operation can tell us whether it does, and sometimes even by how much.

The hinge of the whole piece, and the sharpest one-sentence critique of fine-grained reactivity: dependency is the wrong abstraction for invalidation because it is a *possibility* relation, not a *necessity* one. Everything else in the essay follows from upgrading "might change" to "provably doesn't."

> The compiler's ability to perform a transformation depends on what it knows about the computational domain.

An honest admission most reactivity papers skip. The conservation proof dies with IEEE floats, so the framework must carry laws (exact integers here) alongside expressions. This quietly argues for a much more typed, much more declarative application layer than anything mainstream — the ergonomic cost is real and the essay mostly waves at it.

> In some circumstances, the fastest way to propagate a change through a dependency graph is to compile a program that doesn't traverse the graph.

The polemical close. The dependency graph is not a blueprint for execution but a description of meaning, of which many programs are translations. This is the database planner's lesson (describe the query, let the planner pick the join order) relocated to the entire application stack, including the client.

> Those are comparisons against particular algorithms, not universal performance bounds or measured speedups.

Where the essay earns trust: a worked break-even calculation (materializing the quantity summary wins under ~4,750 line mutations per price change), an explicit stale-cache counterexample where two individually-correct deltas compose incorrectly, and a companion TypeScript demo. It's a research direction staged as an argument, not a benchmark dressed as one.

## Themes

#concept #pattern #tool

## Opinion

This is the most interesting thing written about reactivity in a while precisely because it's not a framework pitch — it's a compiler pitch wearing a framework's clothes. The honest parts are the parts most frameworks omit: the failure mode where both deltas are locally correct and the materialization decision is globally wrong; the float problem; the cost model that says the derived algorithm is sometimes worse. The weakest point is authoring ergonomics: every computation becomes a "cumbersome object," and the essay's Effect-inspired factory API is sketched, not lived in. The bet is that planners will pay for what hand-written reactivity pays for in developer attention — a bet database people have been winning for fifty years, and which no one has yet collected at the application layer. Whether it survives contact with authorization, concurrency, and distributed ordering — which the essay itself flags as unsolved — is the actual test.

## Related pages

- Complements [[Databases and Data]] by importing incremental view maintenance (Paige–Koenig finite differencing, DBSP, Differential Dataflow) into the application layer and arguing the DB planner's abdication of hand-optimization should extend up the stack.
- Sharpens [[Event-Driven Does Not Mean Decoupled]]: instead of publishing raw change events for consumers to interpret, the planner emits *observation deltas* keyed to what each subscriber is authorized and able to maintain — semantics-preserving rather than schema-leaking.
- Nuances [[AI-Assisted Database Work — The Machine Reads, The Human Decides]] from the other direction: there the machine reads existing database artifacts; here the compiler *writes* new ones (queries, indexes) that no human declared.

---
*Sources: [[raw/a-query-planner-for-the-whole-application]], [[summary/a-query-planner-for-the-whole-application]]*
*Last updated: 2026-12-03*
