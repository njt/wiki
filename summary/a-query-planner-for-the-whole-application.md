---
url: https://foldkit-plus.pages.dev/blog/a-query-planner-for-the-whole-application
title: "A Query Planner for the Whole Application"
author: Foldkit Plus
date_fetched: 2026-12-03
date_published: unknown
topics:
  - databases-and-data
  - software-engineering-craft
---

A 45-minute technical essay from the Foldkit Plus project proposing that application-level derived state should be maintained by a compiler, not by a hand-built reactive dependency graph. Through a banking example (transfer preserves total balance without recomputing a million accounts), it develops semantic invalidation: represent computations and operations as data, differentiate them (a discrete form of finite differencing from Paige & Koenig 1982), simplify the resulting change expressions, and let cancellation collapse work that naive reactivity would still perform.

Key moves: dependency graphs say *what might change*; operation semantics say *what actually does*. Differentiation plus algebraic simplification can prove a total is unchanged by a transfer — zero maintenance work where fine-grained reactivity would touch a million accounts. Chains of affine transformations collapse to O(1) updates; overlapping threshold classifications cancel downstream; and differentiating a customer-exposure observation against a price change *derives* a product/customer quantity summary — a query and an index the developer never declared — with an explicit cost model for when materializing that summary beats traversing lines.

The architectural proposal: a semantic environment (entities, relationships, operations, observations, laws) from which a compiler emits cooperating execution partitions across database, server, sync, and client — including choosing per-client whether an observation is maintained locally or derived server-side, gated by authorization. Correctness is pinned to an incremental maintenance law `Q(T(s,u)) ≡ applyDelta(Q(s), ΔQ(s,u))`. A companion dependency-free TypeScript demo validates the examples. Closes by situating the work against finite differencing, incremental lambda calculus, Differential Dataflow, and DBSP.
