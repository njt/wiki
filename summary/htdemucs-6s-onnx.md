---
url: https://huggingface.co/StemSplitio/htdemucs-6s-onnx
title: "HT-Demucs 6-stem — ONNX (with guitar + piano)"
author: StemSplitio
date_fetched: 2026-12-03
date_published: unknown
topics:
  - local-and-open-source-inference
  - developer-tools
---

StemSplitio's Hugging Face model card for the first ONNX export of Meta's 6-stem HT-Demucs variant (`htdemucs_6s`), which separates a song into drums, bass, other, vocals plus **guitar** and **piano** — two stems the standard 4-stem model doesn't offer.

The repo ships two weights variants (258 MB fp32 opset 17, and 136 MB fp16-stored weights with identical runtime cost), both parity-verified against PyTorch fp32 to ~2.4×10⁻⁴ max abs diff. Inference needs only `onnxruntime` + numpy + soundfile — no PyTorch — and runs on CPU out of the box (0.20 real-time factor, ~1.1 GB RAM on an M4 Pro), with one-line provider switches to CoreML, CUDA, or DirectML, plus Swift and onnxruntime-web snippets for iOS and browser use.

A ~200-line pure-numpy `infer.py` is included, and the companion `demucs-onnx` PyPI package wraps it with auto-download, CLI, and a re-export path for fine-tunes. The export pipeline applies four surgical patches to make the model ONNX-exportable (complex STFT outputs, Fraction timing, hardcoded positional shift, hand-rebuilt multi-head attention). SDR figures are informal: guitar and piano have no public MUSDB baseline, and the "other" stem drops to ~5.5 dB because the extra heads change what it learns to keep. MIT-licensed, crediting facebookresearch/demucs; sibling repos cover 4-stem and single-stem variants.
