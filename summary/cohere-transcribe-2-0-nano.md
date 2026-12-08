---
url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
title: "Cohere Transcribe 2 Nano"
author: Cohere / Cohere Labs
date_fetched: 2026-12-08
date_published: 2026-12-07
topics:
  - local-and-open-source-inference
  - ai-research-and-models
---

Cohere Transcribe 2 Nano is an open-weight (Apache 2.0) 450M-parameter ASR model for 14 languages, built on a FastConformer encoder with rotary embeddings, QK norm, SwiGLU and RMSNorm, plus a lightweight grouped-query-attention decoder. Two small heads on the encoder time words to 10 ms, and the same single encoder pass doubles as a standalone forced aligner. It supports verbatim vs clean transcript modes, automatic language detection, and batching, and is natively supported in `transformers`, vLLM, `fast-gpu-asr`, mlx-audio and GGUF builds.

The headline claims are efficiency with retained quality: it beats the previous 2B cohere-transcribe-03-2026 across the benchmark suite with a quarter of the parameters (4.51% vs 5.33% FLEURS average WER, 0.61% vs 48.71% hallucination rate on non-speech audio on HushBench), and reaches 8,120 RTFx on one H100 under vLLM — 6,115 RTFx even with word timestamps. The 2B sibling tops the Open ASR Leaderboard among open models, third overall behind two commercial APIs. Limitations are clearly enumerated: no native streaming, no free-form prompting or custom vocabulary, no speaker diarisation, word-timestamp evaluation limited to English/French/Dutch, weaker auto language detection under 4 s, and a 2× error-rate penalty over the 2B model on code-switched speech.

Notable context: HushBench results — the prior release hallucinated output on nearly half of non-speech clips — show the actual change is robustness, not just WER. An ecosystem table lists a dozen dictation and voice-memo apps already shipping the model, mostly on Apple silicon.
