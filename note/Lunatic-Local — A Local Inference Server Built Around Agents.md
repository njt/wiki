# Lunatic-Local — A Local Inference Server Built Around Agents

lunatic-local (LunaRoute, v0.6.2, Apache-2.0) is a ~300k-line Rust workspace that serves open-weight models to coding agents on consumer hardware — one binary for Metal (Apple Silicon), CUDA (Ampere→Blackwell, DGX Spark), and Vulkan (AMD RDNA, Intel Arc), plus pure-Rust CPU ASR. What makes it more than another llama.cpp fork is its thesis: the *agent* is the customer. It exposes OpenAI Responses and Anthropic Messages APIs with streaming tool calls, and — the genuinely novel part — exposes the same loaded weights as a **calibrated decision API** so an agent's routing, scoring, and yes/no judgments cost a forward pass, not a generation.

---

## Architecture

A 14-crate Cargo workspace, `crates/*`, with clean layering:

- **`crates/serve`** (~14k lines) — the HTTP layer: `http.rs` (7.4k lines) implements the OpenAI/Anthropic/Audio surface; `decisions.rs` implements `/v1/decisions` and `/v1/systemone`; per-model "chat dialect" modules (`qwen4_chat.rs`, `inkling_chat.rs`, `mistral_chat.rs`) render each model family's prompt protocol.
- **`crates/model`** (~70 files) — per-architecture engines: `qwen4_gpu.rs`, `nemotron_h_gpu.rs` (hybrid Mamba-2), `glimmer.rs`, `inkling.rs`, `whisper_cpu.rs`, `qwen3_tts.metal`, and so on. GPU code per backend lives in `crates/cuda` (hand-written `.cu` kernels, zero cuBLAS/NCCL) and `crates/vk` (Vulkan compute + Metal shaders kept in strict ABI lockstep).
- **`crates/prefix-cache`** — backend-agnostic, pure-deterministic cache *policy*: anchor placement, eviction, miss attribution. Every backend and TP rank runs the same policy code, so cache decisions never diverge.
- **`crates/moe-cache`** — the NVMe expert-streaming pool: W-TinyLFU admission via a 4-bit Count-Min Sketch, 20/80 window/protected segmentation, and cost-weighted GDSF victim selection over expert slots.
- **`crates/cli/src/proxy`** (~7.4k lines) — a process supervisor, not a router in the usual sense: `pool.rs` starts/stops/reaps `serve` children as groups, `registry.rs` merges cold metadata with live child state, `route.rs` validates a request *before* any expensive group switch.

Above all sits the `lunatic-local proxy` mode: one base URL, many configured model IDs (chat, decisions, transcription, translation, TTS), with `exclusive_pool` groups that drain, reap, and swap large models in and out of memory — a deliberate admission that a 128 GB machine cannot hold everything.

## Key techniques

- **Decisions from the same weights.** `eval_logits_batch` packs the suffixes of Q questions into one sub-batch activation buffer, runs shared dense GEMMs/MoE dedup together, but *isolates* attention and recurrent state per segment — prefix KV and SSM state are read-only initial conditions, physical KV slots are disjoint from logical RoPE positions, and only each segment's final token hits the LM head, so VRAM stays flat in Q. The AGENTS.md file enforces five GPU-test invariants (sequential parity < 1e-3, order invariance with exactly 0.0 logit delta, prefix immutability) — batched decisions are treated as a correctness problem, not a hack.
- **The `.qsc` sidecar invariant.** First load of a GGUF writes a lossless, page-aligned sibling `.qsc` file that separates quant codes from scales for zero-copy GPU import — a disk-format decision that makes every subsequent cold start cheap and is treated as a documented invariant agents operating the release must preserve.
- **Speculative decoding as a family.** MTP heads, DFlash-2 block drafters (auto-discovered as sibling GGUFs, verified with a 16-node best-first *tree* plus a 15-step exact Viterbi DP on Metal), and `BurstEdit` prompt-lookup via the OpenAI `prediction` field — with honest parity reporting: MTP is 64/64 bit-exact, DFlash-2 is *not* (near-tie argmax flips from GEMM reduction order), and the docs say so.
- **NVMe MoE streaming.** `--moe-stream` pages routed experts from disk through a W-TinyLFU/GDSF slot pool so NemoChonk-95B runs on 16–36 GB Macs — trading the FreeToken-style CPU-offload approach for demand-paged disk I/O on UMA hardware.
- **The proxy never replays inference.** It relays raw body bytes with a recomputed Content-Length, streams SSE/PCM with backpressure, and hard-codes the rule that a live response is never interrupted to meet a switch deadline. Everything is validated before eviction; a bad prompt that would fail anyway in the child is allowed to cause the switch — a deliberate simplicity trade.

## Design decisions

The dominant trade-off is **correctness over convenience**: batch-invariance thresholds (sub-batch caps of 512/511/383 tuned so dispatch never crosses a tile-shape boundary), strict Metal↔Vulkan shader lockstep, and mandatory sequential `eval_logits` fallbacks everywhere. The second is **honesty over marketing**: the README's benchmark table explicitly refuses head-to-head comparability, and DFlash-2's non-bit-exactness is documented in the contributor invariants. Third, the proxy **does not estimate memory or schedule groups** — the operator plans footprints with `info`/`probe`. That is a real usability gap: the failure mode (a group that doesn't fit) is discovered at request time, not config time. And there is no authentication layer; binding off loopback merely logs a warning, which is fine for a personal agent server and disqualifying for anything shared.

## Comparison notes

Against [[Jev's Architecture Unmasked]] and the System One decision-model thesis, lunatic-local is the strongest local-first implementation: instead of shipping a *separate* decision model (as Microsoft-Decision-1 or Grafana's Gavel-1 do), it runs decisions off the same resident weights with a shared prefix cache — "route a failed test without loading a second model" is exactly the Jev argument, embedded in an inference server. Compared with [[FreeToken — Edge-Native MoE Serving Engine]], it solves the same "frontier MoE on a small machine" problem with NVMe streaming rather than CPU-GPU co-execution, betting on UMA bandwidth over host-RAM pools. And it is the supply-side complement to [[GPU Self-Hosting for Coding Agents]]: that piece benchmarks what fleet GPUs cost to rent for agents; this project is what it looks like when the agent's model lives on the desk beside the agent — 140 ms warm TTFT across eight agent slots is the number that argument rests on. Its GGUF/quantization guidance pairs naturally with [[Choosing a GGUF Model]] and the Metal speculative-decoding work in [[mlx-dspark]].

---
*Sources: [[raw/lunatic-local]], [[summary/lunatic-local]]*
*Last updated: 2026-12-24*
