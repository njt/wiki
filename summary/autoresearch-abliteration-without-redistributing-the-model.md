---
url: https://www.msuiche.com/posts/autoresearch-abliteration-without-redistributing-the-model/
title: "Autoresearch: Abliteration Without Redistributing the Model"
author: Marc-Etienne M. Leval (msuiche)
date_fetched: 2026-12-06
date_published: 2026-09 (with corrections dated 2026-09-04)
topics:
  - local-and-open-source-inference
  - ai-research-and-models
---

# Abliteration Without Redistributing the Model

Marc-Etienne M. Leval (msuiche) argues that behaviour edits to open-weight models should ship as small overlay artifacts — a control vector or rank-1 LoRA — rather than as re-uploaded full checkpoints that differ from the original by a rounding error spread over hundreds of gigabytes. The math is a three-line proof: runtime projection of the residual stream and a rank-1 weight edit are the same operation. The engineering is where it gets interesting, and where the equivalence breaks.

Key points:

- **The arithmetic is trivial; the deployment is not.** The projection `h -= α(h·d̂)d̂` is self-limiting — activations orthogonal to the direction are untouched by the math itself, no classifier needed. But on MoE architectures (DeepSeek V4 Flash, 256 experts per layer) a complete weight edit is ~11,000 rank-1 updates, so runtime projection is the *only* affordable route; and on hyper-connected models there is no single W behind the folded residual, so the weight-edit identity doesn't apply at all.
- **Format as contract.** The author extended llama.cpp's GGUF control-vector format with a `dspark.*` namespace where `dspark.mode` is fatal-if-unrecognised — because an unpatched runtime silently applies the *additive* rule to a *projective* file, broadcasting the feature instead of removing it. Silent off-by-one layer-numbering bugs are catalogued too.
- **Two artifacts, two architectures.** Dense Qwen3.8-27B gets an 8.6 MB rank-1 LoRA that works on stock peft and, thanks to quantisation noise suppressing along one direction, covers every quantisation of the same checkpoint (at int4, weights 12% wrong, intervention 96% correct). MoE DeepSeek gets a 478 KB projective control vector.
- **Statistics lied three times.** Cosine similarity, separation scores and kurtosis repeatedly predicted the opposite of what ablation did; the only reliable measurement was ablating and reading the output. A "deflection" direction that looked better on every diagnostic turned out to encode under-specification, not refusal — ablating it destroys the model's ability to notice missing information, i.e. confabulation machinery.
- **Honest corrections.** The post corrects itself twice on its own hook-point table and admits its scorer reads surface form only — 1,210 "delivered" cyber answers survived falsification of every constant. The author's scrupulousness is part of the argument.

He also connects to the defensive "Fool's Gold" paper (arXiv:2608.17202), which trains models so stripped refusals return confident, fluent, falsified answers — defending in activation space against a weight-space attack, which works precisely because they are the same operation.
