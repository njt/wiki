---
url: https://shopify.engineering/rust
title: "Rust: Rewriting Shopify's Storefront Renderer"
author: Shopify Engineering
date_fetched: 2026-12-13
date_published: 2026-11 (approx.)
topics:
  - agent-coding-workflow
  - guardrails-and-feedback-loops
---

Shopify rebuilt its Ruby Storefront Renderer (the web app behind millions of storefronts, 5.5% of all websites) in Rust in twelve weeks, in time for Black Friday, using a fleet of AI agents organised into a "closed-loop software factory". By launch they had merged ~20,000 PRs (1.4M lines changed/week); Rust now serves 80 billion requests/day at half the CPU and half the median latency of the Ruby renderer.

The rewrite hinged on a fast, local verification loop. Since a spec written in advance would describe the renderer they *thought* they had, correctness was defined as byte-identical output with the Ruby renderer. They imported half their spec library from existing Ruby integration tests (via Prism AST parsing, each check keeping provenance) and discovered the other half by differential testing against production traffic via their shadow-traffic Verifier. Specs are declarative JSON Given-When-Then files run against a fixed database baseline, with `known_failure` marks (strict expected failures) so regressions block merges. This queue of failing specs was the agents' backlog: each agent implemented behavior until the spec passed, removed the mark, and opened a PR that ran all passing specs in CI plus an independent agent review. Coordination across machines used a shared "message board" (Usenet-style); a multi-phase code checker — deterministic lints plus a small classifier model for judgement calls — caught spec-green-but-wrong changes like re-implementing shared utilities.

Architecture was the "pit of success": data passed unidirectionally through typed stages (parse, don't validate), one IO client batching reads GraphQL-style with a preemptive plan loader, and Liquid moved entirely into a single Rust VM (SSA-based compiler with six optimisation passes, loop vectorisation eliminating N+1 reads). Resiliency was rebuilt for a multi-threaded process replacing Ruby's pre-fork workers: circuit breakers using a one-sided binomial test instead of fixed error counts, per-shop admission control with a Little's-law-derived `pressure` signal for the autoscaler, validated by 50M+ mirrored production requests, load tests, TLA+ models checked across nine million states, and fault injection. The ramp used Envoy Strangler Fig routing rules with a kill-switch, canaries first, a deliberate failover rehearsal in week 11, then all-in on Rust. Peak flash sale: 49x traffic spike in ten minutes, 18ms median, zero incidents across BFCM.
