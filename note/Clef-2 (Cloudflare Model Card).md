# Clef-2 — Cloudflare's Multimodal Decision Model

Cloudflare's Clef-2 is a release, not an essay: an Apache-2.0 multimodal **decision model** that takes a state (text, JSON, images, video) plus a schema of typed questions and returns option probabilities in one forward pass — no free-form generation, no output parsing. The card documents the architecture (a Qwen4-35B-A3B backbone with a joint schema head scoring all questions at once), usage code, serving options, and a 40-benchmark "Decision Index" plus Typesafe workflow evals where it beats its predecessor Clef almost everywhere.

---

## Key quotes

> "There is no free-form text generation or output parsing."

This is the whole design thesis. Every token a generative model spends composing an answer, and every parser waiting to fail on malformed output, is deleted by construction. A decision model is a classifier with a schema — probabilities per allowed option, softmax per question.

> **Backbone:** Qwen/Qwen4-35B-A3B in BF16, including its vision encoder. **Joint schema head:** a transformer head that reads the backbone's final hidden states and scores the options for all questions jointly.

A reusable open-weight backbone with one task-specific head bolted on. The joint scoring is what lets multiple questions share one pass — batching decisions, not turns. That matters for cost: the wiki's decision-model sources all circle the same economics, and "one forward pass for the whole questionnaire" is a strong answer.

> "The replay scores below are not a measurement of multimodal quality."

A candid caveat buried under the image/video section: the multimodal capability is shipped but not claimed as measured. Most model cards would not volunteer this. It also matters practically — the Decision Index is text-only, so vision is an unverified extra.

## Themes

- #concept — the decision model as a category: generation replaced by scored classification over a typed schema (`choice`, `score`, `noul`)
- #tool — open-weight release, Apache-2.0, servable via Transformers, vLLM, SGLang, Docker Model Runner
- #pattern — joint scoring of a question batch in a single forward pass
- #comparison — the 40-row Decision Index against Clef, Baseten Bison 1, LiquidAI D1.3 Ultra

## Analysis

The headline numbers are real and large: MMLU 97.6 vs 90.2 for Clef, GPQA Diamond 71.9 vs 48.5, When2Call 96.7 vs 72.5, and on the workflow evals a striking 71.7 vs 49.2/27.9 on security-incident triage. But the card is honest about the shape of the wins: Clef-2 loses badly to Baseten Bison 1 on SGD dialogue F1 (44.7 vs 73.4) and ACOS (30.4 vs 67.9), and nDCG on ToolRet and BRIGHT barely moved or slipped from Clef. This is a model tuned for *decision-shaped* tasks — routing, triage, classification, boolean calls — not a general retrieval or dialogue engine, and the score spread says so plainly. Anyone picking it up should read the table column-by-column against their own workload, exactly the advice [[Decision Models for Evals (Hamel)]] gives: benchmark on your own traces, not the vendor's.

The deeper claim embedded in the design is architectural, not just performance: agents' hot-path decisions (route this ticket, is this an outage, which action next) are a *classification* workload pretending to be a *generation* workload. If a 35B-A3B sparse model scores your whole decision schema in one pass at Apache-2.0 weights, a large slice of agent plumbing that currently runs through a chat-completions call plus JSON parsing is running the wrong shape of computation. That strengthens the argument in [[Bag of Decisions (Doug Turnbull)]] and complicates [[Decision Models (PostHog)]] — PostHog's survey treated decision models as cheap judge alternatives; Clef-2 pushes them toward being the primary decision engine, multimodal, with workflow-level evals rather than just judge F1.

The caveat applies: vendor benchmarks on vendor-picked benchmarks, "replay scores," and no pricing or latency numbers in the card. Thewiki should treat Clef-2 as a claim to be tested against the calibration discipline Hamel preaches, not as settled fact.

## Related pages

- [[Decision Models for Evals (Hamel)]] — Hamel benchmarks Clef Flash among six decision models and prescribes tuning thresholds on your own data; Clef-2 is exactly the kind of release that discipline should be applied to, and its large jumps from Clef make re-testing non-optional.
- [[Decision Models (PostHog)]] — PostHog's survey of decision models as cheap LLM-judge alternatives; Clef-2 extends the category toward multimodal, schema-native decision engines rather than judges.
- [[Which Decision Model Should You Use]] — a comparison guide that this card's 40-row Decision Index both feeds and exemplifies the vendor-benchmark caution it should carry.
- [[Bag of Decisions (Doug Turnbull)]] — Turnbull's framing of agent execution as a bag of decisions gets a concrete new artefact: a model whose entire interface *is* the bag-of-decisions schema.

---
*Sources: [[raw/clef-2]], [[summary/clef-2]]*
*Last updated: 2026-12-13*
