---
url: https://www.fermionresearch.com/research/neutrino-2/
title: "Neutrino-2: A 26.4B Reasoning Model in 4.8 GB"
author: Fermion Research
date_fetched: 2026-12-25
date_published: 2026-12-25
topics:
  - local-and-open-source-inference
  - ai-research-and-models
---

Fermion Research releases Neutrino-2, a 26.4-billion-parameter reasoning model with a looped architecture (built on Thinking Machines Lab's Inkling-2-Mini), compressed to 4.8 GB — 11× smaller than 16-bit weights — while keeping 98.8% of the official release's accuracy across nine benchmarks. It ties the 19.5 GB official release on MATH-500 and beats it on HumanEval+, BFCL and MGSM, and ran all 11,689 evaluation prompts without a single repetition loop.

Looped models are the hardest to compress because the reasoning core runs repeatedly per token, compounding any error; standard low-bit formats fall back to 4/8-bit for large parts of the network and stall at 7–9 GB. Neutrino-2 keeps the full loop and claims the highest intelligence density of any open model: 16.8 points per GB, beating open models up to 142× its size, including 675B Mistral-Large-3 and 113.6 GB Qwen4-35B-A3B (87.0% vs 86.4% average on the same harness).

Speed comes from custom sub-2-bit kernels written from scratch for Apple Metal 4, ARM64 NEON and CUDA (Turing to Blackwell) that read packed weights directly into GPU registers without dequantising. On a fanless 16 GB M5 MacBook Air it runs 44.4 tok/s bare and up to 102.1 tok/s with a custom 131 MB speculative decoding head trained on 165M tokens of Neutrino-2's own output; CPU-only NEON hits 17.3 tok/s. A single H100 serves 2,073 tok/s at batch 288.

Fermion-KV, a new KV-cache compression algorithm shipping in the runtime, fits the full 131,072-token context in 6.3 GB of RAM on a 16 GB MacBook Air (cache itself 0.85 GB), and beats SealKV across four open model families and 32/32 H100 vLLM runs. The release ships via `pip install fermion-research` with a zero-dependency Apache-2.0 agent CLI, Fermion Collider (78.1% BFCL, local-only, MCP support, built-in thinking-loop circuit breaker). Weights are under the Fermion Community License 1.1 — free for research and small companies, commercial license above US$1M revenue/funding.
