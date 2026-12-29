---
url: https://xorvoid.com/lockfree_programming_a_mental_model.html
title: "Lockfree Programming: A Mental Model"
author: Chris Wellons (xorvoid)
date_fetched: 2026-12-29
date_published: 2023
topics:
  - software-engineering-craft
  - distributed-systems
---

Chris Wellons (xorvoid) builds a mental model for lockfree programming, aimed at replacing the "it's complex and scary, stay away" framing that dominates the literature. His move is a reframe he calls "The Great Lie of One Big Machine": a modern many-core CPU is not one computer with shared RAM but a supercomputer of many independent nodes (cores + caches) networked together over an interconnect (NOC mesh, QPI, Infinity Fabric). Every load and store is implicitly a `msg_recv` / `msg_send` whose packet is a cache line.

Under that mapping, the "bizarre" behaviors of concurrent code become intuitive network phenomena: loads are frequently stale (two receives are two different packets), stores take time to propagate (a posted packet is somewhere in flight), and operations reorder (different packets take different paths). Fences then appear as purchasable causality: `store_release` / `load_acquire` suppress the common reorderings cheaply, and a full `MEM_FENCE` (`mfence`, `dmb`, `hwsync`) buys total ordering at higher cost. He closes by noting most lockfree code needs only acquire/release, which is why x86-64 can act as if those barriers are everywhere.

The piece is deliberately jargon-free until the mapping is established — a pedagogical argument that the missing thing in lockfree education is a framing, not more reference-manual material.
