---
url: https://www.paradigm.xyz/writing/swarm-scaling-laws
title: "Swarm Scaling Laws"
author: Paradigm
date_fetched: 2026-12-29
date_published: 2026-12-29
topics:
  - agent-orchestration
  - agent-memory-and-context
---

Paradigm ran ~$75,000 of experiments with swarms of up to 128 agents (mostly Opus 5.5 on the Anthropic Take-Home Challenge) to answer whether agent swarms actually work. They compare four scaling configurations: **solos** (one long-running agent), **fleets** (many independent agents, best-of-K), **swarms** (communicating agents), and a new one they call **relays** — short-lived agents that inherit only the current best solution, not its context or tooling.

The headline findings: relays beat solos, and swarms of relays beat ordinary swarms. The reason is **lock-in** — across 1,027 solo transcripts, agents found virtually all their architectural ideas in the first $20 and then produced zero major breakthroughs despite $6,490 of further spend, instead polishing locally optimal designs. Relays fix this by wiping context between legs, though "plasticity decay" still sets in (discovery odds for a given idea fall from 17% to 0% by leg 25). For sufficiently hard targets, swarms showed **superlinear scaling** — cheaper *and* faster than long-running agents, countering the usual speed-vs-cost tradeoff. Surprisingly, swarms performed best when agents could *not* communicate directly; passing only the best solution was the optimal coordination.

They also fit a scaling law (log-cost ≈ 0.98) combining swarm overhead with lock-in/diminishing-returns effects, and release an open-source harness, **nanoclimb** (built on nanocode), plus all experiment transcripts. A striking practical result: a single $400 4-agent nanoclimb swarm beat a $3,481 128-agent vanilla Claude Code swarm. Their conclusion on prompting: "skills don't work, harnesses do" — behaviours they couldn't elicit via prompts emerged spontaneously once context was wiped between legs.
