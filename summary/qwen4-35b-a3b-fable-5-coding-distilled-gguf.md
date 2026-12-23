---
url: https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF
title: "Qwen4-35B-A3B · Fable-5 Coding Distill (GGUF)"
author: Muzaffer Mahi Can (banyohavlusu23)
date_fetched: 2026-12-24
date_published: 2026-12 (added 2026-12-13 quants)
topics:
  - local-and-open-source-inference
  - ai-research-and-models
---

# Qwen4-35B-A3B · Fable-5 Coding Distill (GGUF)

A Hugging Face model card for a hobbyist distillation: a 1-epoch native BF16 LoRA fine-tune of Qwen4-35B-A3B (a 35B-total / 3B-active mixture-of-experts) on 400 curated Fable-5 coding-and-debugging trajectories, merged in FP32 and exported to seven ready-to-run GGUF quants (Q8_0 at 39.6 GB down to IQ2_XXS at 13.7 GB), plus the raw rank-32 BF16 LoRA adapter so others can merge it into their own builds.

The card's most distinctive technical detail is the engram/PLE table: Qwen4-35B-A3B carries a 20.5B-value per-layer n-gram embedding table that the fine-tune leaves untouched, so the quants omit it (saving ~22 GB per download) and it must be supplied separately via `--ple`. This makes the model unusually fiddly to serve — llama.cpp needs a two-file invocation, Ollama and LM Studio have no `--ple` at all and require a helper script that pairs quant and table into one importable bundle. A hardware-fit table runs from 48 GB+ VRAM (Q8_0) down to an 8 GB laptop GPU running Q4_K_M with `--n-cpu-moe 99`, experts parked in system RAM and the engram table kept off VRAM entirely.

Training is deliberately small: 400 trajectories, max sequence 4096, one epoch at lr 5e-5 (50 optimizer steps), loss 0.6559→0.4947, MoE routers and the engram table frozen — only attention, GatedDeltaNet and the shared expert adapt. The card positions the model in a "Frontier Distills" family (Fable 5, DeepSeek-V4.1-Flash, GLM-5.2, Kimi K3 teachers on the same base) and, unusually for a model card, includes full setup snippets for coding agents: OpenCode, Cline, Roo, Ollama, LM Studio, Docker Model Runner, and even the Pi coding agent and Hermes, via native Qwen4 tool calling through `llama-server --jinja`. Downloads: ~792k last month.
