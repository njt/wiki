---
url: https://martinalderson.com/posts/inference-economics-overview/
title: "An overview of inference economics"
author: Martin Alderson
date_fetched: 2026-12-25
date_published: ~2026-12 (December 2026)
topics:
  - ai-infrastructure-and-hardware
  - ai-product-and-business
---

Martin Alderson's consolidated overview of what it actually costs to serve a token, and why estimates vary so wildly. The answer reduces to three levers: the hardware (memory bandwidth above all), the model's active parameter count (A16B), and utilisation.

On hardware, Nvidia leads with AMD, Google and Amazon behind; the Hopper→Blackwell→Vera Rubin table shows memory growth slowing (80→180→288 GB) while compute explodes (2→4.5→17.5 FP8 PFLOP/s). Yet a four-year-old H100 still rents for about half a B200's price with nearly half its compute — so depreciation warnings in the financial press are overstated, because chip manufacturing itself is the hard part (~20% generation-over-generation efficiency gains now, most headline gains coming from bigger chips, more power, and lower precision).

On models, the number that matters is active parameters per token. Prefill is compute-bound; decode is memory-bandwidth-bound (reading weights out of HBM). OpenRouter price data shows active params tracking output-token price closely across open-weight models. Batching is the multiplier: one user on a B200 gets ~1,000 tok/s while compute could serve ~281,000 — over 99% idle; 64 concurrent users share one weight read, and a tuned 4×B200 setup sustains 256 agentic sessions at ~119 tok/s each. Providers sell a "fast tier" at a 2–3x premium precisely because it destroys batching efficiency.

The synthesis is a worked cost model: a full B200 yields ~9M output tokens/hour, costing $0.77/1M on demand, $0.41 on a 3-year deal, $0.19 owned at hyperscaler scale — break-even utilisation of 41%, 22% and 10% respectively at DeepSeek's prices. Agentic traffic skews heavily toward cached input (142k input per 1k output in the benchmark, ~96% cached), so revenue is mostly input. Conclusion: inference is structurally the electricity industry — peaky, unstorable demand forcing build-for-peak, with most providers lucky to hit 50% utilisation. Whoever first solves the "3am problem" (dynamic, electricity-market-style pricing or load shaping) gains a serious cost advantage.
