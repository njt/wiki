# Two Broken OnePlus Phones Run Qwen4-35B-A3B

Two cracked-screen OnePlus Open foldables, bought for $340 total and destined for landfill, were networked over 2.5Gb Ethernet with llama.cpp RPC into a two-node inference cluster running Qwen4-35B-A3B Q4 at 25 tok/s generation with a 250K context window — a demonstration that MoE sparsity plus pooled phone memory makes junk hardware a legitimate local-inference platform.

---

## The setup

A Reddit user (u/Ok-Breadfruit-3523) bought two OnePlus Open units with broken displays — uneconomical to repair, since foldable replacement screens cost more than the phone is worth. Each has a Snapdragon 8 Gen 2 and 16GB LPDDR5X, of which 14GB is usable. The phones are linked via 2.5Gb Ethernet adapters; one acts as host running the llama server, with llama.cpp's RPC layer pooling both devices' memory. Rear covers removed for heat dissipation.

## Key numbers

- **Model**: Qwen4-35B-A3B, Q4 quantisation — 35B total parameters, ~3B active per token (MoE)
- **Speed**: 115 tok/s prefill, 25 tok/s generation
- **Context**: 250K tokens, from ~28GB of pooled phone RAM
- **Cost**: $340 for the hardware

## Key quotes

> "Two damaged OnePlus Open smartphones would typically belong in a landfill since it would be too expensive to find replacement screens."

The premise is worth dwelling on: the economics of repair failed these devices, but the economics of inference rescued them. A phone is a well-engineered SoC + fast LPDDR5X + thermals in a $340 package — the exact profile a memory-bound MoE inference node wants.

> "Since Qwen4-35B-A3B uses a Mixture of Experts architecture featuring 35 billion total parameters with only 3 billion active per token, distributing the memory footprint across two devices allows the active parameter count to keep generation speeds surprisingly snappy."

The crucial technical point: MoE is what makes distributed-over-Ethernet tolerable. Only the active experts need to be near the compute at any moment, so a slow 2.5Gb link between nodes doesn't kill throughput the way it would for a dense 35B. Sparsity is quietly becoming the enabler of scrap-hardware inference.

> "Each device has 14GB of usable memory, which materializes a 250K context window."

250K context from two phones is a serious number — matching what takes a 32GB GPU in the desktop world (see [[Qwen3.8 27B Hardware Tests]]).

## Themes

#concept — MoE sparsity as the enabler of slow-link distributed inference
#pattern — e-waste redemption: dead consumer devices as inference nodes
#tool — llama.cpp RPC as the poor-man's tensor-parallel layer

## Opinion

This is the most legible illustration yet of a trend the wiki's local-inference sources keep circling: the floor of "hardware that can run a useful model" has collapsed to approximately anything with 16GB of fast RAM. What's clever here isn't the performance — 25 tok/s is unremarkable — but the *structure* of the trick. MoE models decouple model size from per-token compute, and that decoupling happens to map perfectly onto heterogeneous, slow-interconnect, memory-rich nodes. A dense 35B on two phones over Ethernet would crawl; an A3B barely notices the link.

The e-waste angle deserves more attention than the article gives it. There is a vast stock of discarded 12–16GB-RAM phones and tablets whose screens are broken but whose SoCs, RAM and thermals are fine. If MoE models keep scaling in total parameters while holding active parameters low, the junk drawer becomes a viable home-inference fleet. The counterpoint: this is a single anecdote from Reddit, no sustained thermal or reliability data, and phone SoCs throttle hard under sustained load — a week of uptime might tell a different story than a demo. Still, as a proof of direction it's convincing, and $340 for a 250K-context 35B is a price no GPU rig touches.

---

Related: [[Qwen3.8 27B Hardware Tests]] gives the desktop-side benchmark baseline this experiment cheaply mirrors. [[Wall-Clock Time and the Qwen3.8-27B Daily Driver]] argues tokens-per-second is the wrong metric for local rigs — a nuance that defends this cluster's modest 25 tok/s. [[FreeToken — Edge-Native MoE Serving Engine]] is the engineered version of the same MoE-on-weak-hardware insight. [[Local Inference with Large Language Models (Mattheij)]] is the $25k professional rig at the opposite end of the same spectrum.

---
*Sources: [[raw/two-broken-340-oneplus-phones-16gb-ram-can-run-35b-ai-model]], [[summary/two-broken-340-oneplus-phones-16gb-ram-can-run-35b-ai-model]]*
*Last updated: 2026-12-25*
