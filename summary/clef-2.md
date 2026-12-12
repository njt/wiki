---
url: https://huggingface.co/Cloudflare/clef-2
title: "Clef-2"
author: Cloudflare
date_fetched: 2026-12-13
date_published: unknown
topics:
  - ai-research-and-models
  - local-and-open-source-inference
---

Cloudflare's Clef-2 is a multimodal **decision model**: given a state (text, JSON, images, or video) plus a schema of typed questions, it returns probabilities over the allowed options in a single forward pass — no free-form generation, no output parsing. It builds on the earlier Clef (the subject of the wiki's Decision Models sources) with a larger backbone.

The architecture is a Qwen/Qwen4-35B-A3B backbone in BF16 (vision encoder included) topped with a joint schema head — a transformer that reads the backbone's final hidden states and scores every question's options jointly. Outputs are one logit per allowed option; softmax per question gives probabilities. Question types are `choice` (pick among described options), `score` (ordered severity scale), and `noul` (boolean with optional true/false descriptions). Inputs are bounded at 16,384 tokens default, and text and visual records can share a batch.

The model card ships usage code via a downloadable `joint_schema_model.py`, a Jev/SystemOne HTTP API, and pointers to Transformers, vLLM, SGLang, and Docker Model Runner serving. License is Apache-2.0.

Benchmarking is extensive: a 40-row public "Decision Index" table comparing Clef-2 against Clef, Baseten Bison 1, and LiquidAI D1.3 Ultra, plus four end-to-end workflow evals from Typesafe Evals (invoice processing, customer service, security incidents, agent trace observability). Clef-2 beats its predecessor almost everywhere — MMLU 97.6 vs 90.2, GPQA Diamond 71.9 vs 48.5, MuSR 94.9 vs 83.8, When2Call 96.7 vs 72.5 — and beats the competitors on many decision-flavoured tasks (PhishNChips 99.8, FinEntity 98.3, MMLU-Pro 91.0), while losing on others (SGD dialog F1 44.7 vs Baseten's 73.4; ACOS 30.4 vs 67.9). On the workflow evals it leads on three of five rows, notably security incidents (71.7 vs 49.2 and 27.9 for the rivals).
