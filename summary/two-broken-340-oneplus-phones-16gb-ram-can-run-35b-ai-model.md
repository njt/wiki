---
url: https://wccftech.com/two-broken-340-oneplus-phones-16gb-ram-can-run-35b-ai-model/
title: "Two Broken $340 OnePlus Phones With 16GB RAM Can Run a 35B AI Model"
author: wccftech staff
date_fetched: 2026-12-25
date_published: unknown (2026, reports a Reddit deployment)
topics:
  - local-and-open-source-inference
  - ai-infrastructure-and-hardware
---

A Reddit user (u/Ok-Breadfruit-3523) bought two broken OnePlus Open foldables for $340 total — units that would otherwise be landfill because their foldable replacement screens cost more than the phones are worth — and turned them into a two-node local LLM cluster. Connected over 2.5Gb Ethernet adapters and running llama.cpp with RPC (one phone as host running the llama server), the pair runs Alibaba's Qwen4-35B-A3B Q4 model: 115 tok/s prefill, 25 tok/s generation.

Each phone contributes 14GB of usable LPDDR5X memory from its 16GB, pooling to enough to materialise a 250K context window. The piece attributes the snappy generation to the Mixture of Experts architecture — 35B total parameters but only ~3B active per token — so splitting the memory footprint across two devices leaves the active parameter working set fast even on the aging Snapdragon 8 Gen 2. Rear covers were removed for heat dissipation to sustain the token rates.

The framing is e-waste redemption: phones with damaged displays are uneconomical to repair, OnePlus never shipped a successor to its first foldable, so repurposing them as inference nodes "is the right move." The source of record is Reddit; the article is a write-up of a community deployment rather than a benchmark study.
