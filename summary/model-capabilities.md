---
url: https://primeradiant.com/model-capabilities/
title: "Tiers, Confidence, and Grading Principles — Model Capabilities"
author: Prime Radiant
date_fetched: 2026-12-10
date_published: 2026 (undated; rolling daily calibration)
topics:
  - ai-research-and-models
  - guardrails-and-feedback-loops
---

Prime Radiant's model-capabilities page documents the methodology behind its S/A/B/C tiering of frontier models across 20 axes of real work — not one aggregate "intelligence" score, but graded capability per task domain (software engineering, terminal ops, code review, architecture, research synthesis, regulated domains, writing…), agentic execution axis (tool use, long context, long horizon, orchestration…), and behavioural profile (cost, speed, verbosity, ergonomics, calibration).

The tiering is calibrated against a **rolling 6-month frontier**: cutoffs are computed daily against models released in the trailing 180 days, so older models stay scored but naturally decay from S to C as new generations move the frontier. S means clearing the 90th percentile of the active cohort while staying within 0.4 SD of the frontier ceiling; C means "unsuitable as a primary pick for demanding work on this axis."

Several anti-gaming design choices stand out. IRT scopes calibrate **strictly on independent third-party benchmarks** (Epoch AI, Terminal-Bench, OpenRouter DesignArena), with vendor self-reports excluded and single-model or retired benchmarks aging out automatically. Qualitative cards (ergonomics like `tends_to_overengineer`, calibration traits like `sycophantic` or `hallucination_prone`) must be **validated by a model from a different vendor family** — an explicit cross-family anti-self-grading rule with SHA-256 digests. A `fast_grunt` operational tier is computed deterministically from frozen price/speed/floor CDFs rather than benchmark data, and verbosity can bump the compiled cost tier up a band.

The page also maps ~160 canonical benchmarks onto its axes, keying harness-sensitive evaluations separately by harness to prevent cross-harness confounding, and specifies a shared reasoning-effort enum (`none`…`max`) with `recommended_efforts` and notes on sweet spots and inverse-scaling traps where max effort adds latency without quality.

A methodological reference rather than a results page: its value is the grading discipline — rolling-frontier normalisation, independence requirements, provenance tags, and confidence markers (`established` vs `provisional`, thin-evidence `*`, cross-family-synthesis `~`) — that other capability rankings tend to omit.
