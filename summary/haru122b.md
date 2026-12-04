---
url: https://www.higurashi.ai/haru122b/
title: "Haru-122B-A10B-Preview — Scaling Speech AI toward Human-like Interaction"
author: higurashi
date_fetched: 2026-12-04
date_published: unknown (recent; V1 and API promised mid-December 2026)
topics:
  - ai-research-and-models
  - local-and-open-source-inference
---

higurashi released Haru-122B-A10B-Preview, a 122B-parameter full-duplex speech-to-speech foundation model with open weights under Apache 2.0, plus a browser web demo for real-time voice conversation. It is positioned as one of the largest open-weight full-duplex models, a ~30× scale-up from their earlier Haru-4B.

The model's pitch is expressiveness rather than raw capability: trained on large-scale real human-to-human conversation data (not synthetic speech), it does natural backchanneling, laughter, overlapping speech, and emotional expression, and can talk while listening. It supports nine languages, aiming to capture each language's conversational rhythm and intonation.

The framing is explicit: this is the "GPT-3 moment" for full-duplex speech AI. They trace a lineage from dGSLM (2022, 23M) through Moshi (2024, ~7B) to GPT-Live and their own 4B→122B jump, arguing scaling laws will do for speech what they did for text. The release is candidly an early-stage preview — response quality and stability vary — put out to seed open research.

Practically, it runs on a single RTX 4090 (24GB) with 64GB RAM using 2-bit quantization and CPU offloading. A fine-tuned V1 and a commercial API are promised mid-December; the roadmap adds further scaling, character consistency, real-time video in/out, and tool calling during conversation. Development was supported by Japan's GENIAC program (METI/NEDO).
