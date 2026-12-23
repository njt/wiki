---
url: https://github.com/lunaroute/lunatic-local
title: "lunatic-local — Run AI agents locally"
author: LunaRoute, Inc.
date_fetched: 2026-12-24
date_published: 2026 (repo, v0.6.2)
topics:
  - local-and-open-source-inference
  - coding-agents-and-frameworks
---

lunatic-local is a single-binary Rust inference server (~300k lines, 14 crates) from LunaRoute that runs the model *behind* a coding agent on your own hardware — Apple Silicon (Metal 3/4), NVIDIA CUDA (Ampere through Blackwell, DGX Spark GB10), and AMD/Intel Vulkan — with native tool-calling APIs (`/v1/responses`, `/v1/messages`, `/v1/chat/completions`) that Claude Code, Codex, and Pi connect to directly.

Its differentiating claim is "one model, two inference modes": the same loaded weights serve both *generation* and *calibrated decisions* — `/v1/decisions` and `/v1/systemone` return yes/no probabilities, choices, and scores without parsing prose — so an agent can route a failed test or score a proposed fix with the small model already resident. On supported backends both modes share one GPU prefix cache; measured warm multi-turn time-to-first-token is 140 ms median across 8 agent slots on a 128 GB M4 Max.

The engine is unusually deep: it reads GGUF plus native HF/NVFP4 checkpoints, builds a lossless `.qsc` weight sidecar beside each GGUF on first load for zero-copy GPU import, implements DFlash-2/MTP/DSpark speculative decoding (including a Viterbi-DP draft-tree verifier on Metal), streams MoE experts from NVMe so a 95B model runs on 16 GB machines, and serves speech (Cohere Transcribe, Whisper, Nemotron diarisation, Qwen3-TTS) from the same binary. A `proxy` subcommand fronts several `serve` children at one URL with group-based memory swapping (`exclusive_pool`), so large models take turns instead of coexisting. Extensive per-hardware benchmark recipes accompany the code.
