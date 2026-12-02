# Caveling-2-Mini — Trimming the Thinking

Caveman's Caveling-2-Mini post-trains Thinking Machines' open Inkling-2-Mini to stop over-thinking: on-policy self-distillation plus verified preference optimization (trained only on the 168 attention tensors, everything else byte-identical) cuts reasoning tokens 43.1% at `xhigh` while *raising* accuracy to 100.5% of base — with open weights under Apache-2.0 and a drop-in vLLM serving path.

---

## What the source argues

Inkling-2-Mini gets hard answers right but pays for them in redundant self-checks and dead-end loops (74% more tokens than the Artificial Analysis average). Caveling-2-Mini is a post-training that surgically removes exactly those loops. The side-by-side that sells it: on a trivial grid-counting competitive-programming prompt at `xhigh`, the base spends 778 reasoning tokens second-guessing an example and drafting the script in its head before writing it out; the tuned model plans in 48 tokens and writes it once. Identical answers, 93.8% fewer thinking tokens.

## Key quotes

> "On easy and medium problems, the base model it learns from is given rules for concise reasoning, so the redundant verification loops get trimmed. On hard problems, it learns from the plain base model, which keeps those tokens where they already were."

The most interesting engineering decision in the post: conciseness is *difficulty-gated*. Rather than teaching blanket brevity, the pipeline preserves long reasoning exactly where it pays. That is a deliberate answer to the known failure mode of "make it think less" trainings — precision loss on hard problems (visible here at `low` effort, where AIME 2025 retains only 84.5%).

> "Verifying both answers matters: a pair where the short answer is wrong teaches the model to stop early."

A crisp statement of why preference optimization fails quietly: length preference without correctness verification is literally training premature termination.

> "Because the looped middle layers share weights, anything they learn applies on all three passes, so a small update has a large effect, in both directions."

They name their own double-edged sword. The looped MoE architecture that makes training 168 tensors sufficient also means the update is a global lever with no per-pass fine control. The vision transfer result (99.3% retained on never-trained benchmarks) suggests the effect was mostly in the beneficial direction, but this is the part of the story the benchmarks are least equipped to verify.

## Key themes

#model-release #open-weights #distillation #preference-optimization #overthinking #effort-control

## Opinionated analysis

The genuinely novel thing here is not "we made a model faster" — it is the *granularity of the diff*. Byte-identical non-attention tensors, a frozen vision encoder that nevertheless inherits shorter reasoning, and a byte-identical speculative-drafting head mean this is less a new model than a behavioral patch shipped at weight level. That has real operational value: drop-in serving, unchanged tokenizer and chat template, speculative decoding intact. It is the open-weights equivalent of a well-scoped PR.

The honesty of the methodology section is a model for the genre. TTFA speedup is labelled an estimate from token ratios, not wall clock; the Cave City game-building demo is labelled one-seed illustration; every single-run benchmark is flagged as within run-to-run noise; SWE-bench and GGUF/MLX are declared unmeasured. Compare this to the usual launch-post habit of leading with the cherry-picked headline number. Note also what the headline hides: 100.5% accuracy retention at 43% fewer tokens is at `xhigh`, the setting where the base was most profligate — the cut shrinks to 26.4% at `low`, and MRCR actually reasons *more* than base there (0.87× TTFA). The gains are largest where waste was largest, which is the correct and expected result, but the framing invites reading it as free speed everywhere.

Open question the post doesn't answer: is trimming verification loops universally safe, or does it degrade the *calibration* that made the base model reliable? The truncation/loop rates reported are excellent (≤2.3%, 0.2%), but "stops re-checking" and "knows when to re-check" are adjacent behaviors. The difficulty-gated distillation is the right hedge; long-horizon agentic benchmarks — which they haven't run — are the real test.

## Relation to the wiki

- Strengthens [[Self-Distillation]] with a production instance of the same family: on-policy self-distillation from the model's own outputs, here anchored with reverse-KL and difficulty-gated rather than the paper's plain sample-and-SFT — and combined with a second verification-based stage the SSD paper explicitly leaves open.
- Complicates [[Making Agents Fast]]'s claim that halving inference time only buys ~20% of task time: a 2.12× token-and-wall-clock cut on agent-style build tasks is a direct counterexample, though Alderson's provisioning/tool-call overhead terms still apply to any single-model serving setup.
- Sharpens [[Open Source AI Gap Map (Willison)]]'s catalog picture of open models: this is the post-frontier open-weights niche in action — not tracking the frontier, but trimming a frontier-adjacent model's inefficiency and releasing it under Apache-2.0 the same week.
- Nuances [[Self-Hosted LLMs]]' hardware story: a model whose entire behavioral change lives in BF16 attention tensors served in native NVFP4/MXFP8 is close to the ideal self-hosting target — but the authors' own caveat that Hopper GPUs serving dequantized experts "may differ from these numbers" is exactly the portability tax self-hosters should expect.

---
*Sources: [[raw/introducing-caveling-2-mini]], [[summary/introducing-caveling-2-mini]]*
*Last updated: 2026-12-03*
