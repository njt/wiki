---
url: https://caveman.so/news/introducing-caveling-2-mini
title: "Introducing Caveling-2-Mini"
author: Caveman (caveman.so)
date_fetched: 2026-12-03
date_published: 2026-12-02
topics:
  - ai-research-and-models
  - local-and-open-source-inference
---

Caveman's launch post for **Caveling-2-Mini**, an Apache-2.0 post-training of Thinking Machines' Inkling-2-Mini (a 26B-total / 3.4B-active looped mixture-of-experts model with 1M context and native NVFP4/MXFP8 weights). The base model was accurate but over-thought — re-checking answered problems and circling dead ends, using 74% more tokens than average on Artificial Analysis. The post-train removes those verification loops: at `xhigh` effort it keeps 100.5% of base accuracy across 9 text benchmarks with 43.1% fewer reasoning tokens, an estimated 1.71× speedup in time-to-finished-answer (TTFA).

The method is unusually disciplined. Step 1 is on-policy self-distillation with a reverse-KL anchor, with concise-reasoning rules given to the base teacher only on easy/medium problems so hard-problem tokens are untouched (~20% token cut). Step 2 is verified preference optimization on 534 pairs where *both* answers were verified correct and the shorter was preferred — the authors stress that an unverified short answer teaches premature stopping. Only the 168 BF16 attention projection tensors were trained, in served precision; the other 1,130 tensors, the vision encoder, and the speculative-drafting MTP head are byte-identical to base. Because the looped middle layers share weights across three passes, a small update has outsized effect — in both directions, as they admit.

Benchmarks are reported with unusual honesty: TTFA speedup is an estimate from token ratios, not wall clock (the Cave City 2D→3D game-building side-by-side is the exception — 167,655 tokens/19.5 min vs 336,715/41.3 min, wall-clock measured on one seed and flagged as an illustration, not a measurement). At `low` effort the gains shrink to 26.4% fewer tokens and 95.6% accuracy retained, with competition math and hard coding taking the losses (AIME 2025 at 84.5%). Serving is a drop-in vLLM config; SWE-bench and GGUF/MLX conversions are unmeasured.
