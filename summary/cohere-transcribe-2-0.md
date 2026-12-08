---
url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
title: "Cohere Transcribe 2"
author: Cohere / Cohere Labs
date_fetched: 2026-12-08
date_published: 2026-12-07
topics:
  - ai-research-and-models
  - local-and-open-source-inference
---

Cohere Transcribe 2 is an open-weight (Apache 2.0) 2B-parameter speech recognition model for 14 languages, with a 450M sibling (Transcribe 2 Nano). It's a Conformer-style FastConformer encoder with a lightweight Transformer decoder (grouped-query attention), trained from scratch, with two small encoder heads that time words at 10 ms resolution and support standalone forced alignment.

Key capabilities: verbatim or clean transcript modes, automatic language detection, batched inference, and word timestamps from the same encoder pass that transcribes — no separate alignment model. Long audio is auto-chunked at quiet points and rejoined. Native `transformers` support plus serving paths via vLLM (4,310 RTFx on one H100 for long audio) and fast-gpu-asr; also mlx-audio, GGUF via CrispASR, and a Rust port.

Results: most accurate open model on the Open ASR Leaderboard (4.97 WER across all nine sets, third overall behind two commercial APIs), leader of the Far-field ASR Leaderboard, top two places on FA-Bench forced alignment, and near-zero hallucination on non-speech audio (0.00% HushBench vs 48.71% for its predecessor). Human raters preferred it over its predecessor in 70.8% of comparisons.

Limitations, candidly listed: no native streaming (VAD-segmented streaming over WebSockets only), no free-form prompting or custom vocabulary, no speaker diarization, word-timestamp evaluation only on English/French/Dutch, and auto language detection degrades on clips under 4 seconds.
