# Qwen4-35B-A3B Fable-5 Coding Distill (Model Card)

A hobbyist model card for a frontier-distillation of Qwen4-35B-A3B — a 35B-total/3B-active MoE fine-tuned for one epoch on 400 curated Fable-5 coding-and-debugging trajectories — shipped as seven GGUF quants from 39.6 GB down to 13.7 GB, with the twist that its per-layer n-gram "engram" table is shipped separately and must be reattached at inference time.

---

The interesting thing about this model card is not the model — 400 samples and 50 optimizer steps is a demonstration, not a training run — but what it documents about the current state of local inference plumbing. The Qwen4-35B-A3B architecture splits into a quantizable backbone and a 20.5B-value per-layer n-gram embedding table (PLE, "engram") that the fine-tune never touches, so the author ships quants *without* it and makes every user re-download the table and pass it with `--ple`. The result is a two-file model, and the card spends most of its length working around tools that assume one file: llama.cpp needs explicit flags, Ollama and LM Studio fail outright on the missing tensor and need a helper script that fuses quant and table into an importable bundle. Meanwhile the hardware-fit table shows the MoE payoff in full: an 8 GB laptop GPU can run the Q4_K_M quant with `--n-cpu-moe 99`, attention on GPU and 35B of experts parked in system RAM.

## Key Quotes

> "Fable 5's coding & debugging workflow distilled into a local 35B-A3B MoE — only 3B active parameters per token."

The pitch in one line: distillation is now how frontier *style* — the read-reason-fix-explain loop — moves into open weights, and MoE sparsity is how it fits on consumer hardware. The card claims the distillation targets a workflow, not just capability, which is a different and more interesting claim than "as good as Fable 5."

> "1-epoch native BF16 LoRA fine-tune … on `DSFFGFG456/fable-5-coding-and-debugging-traces` … Samples: 400 curated trajectories (`max_seq=4096`, assistant-only loss masking)."

The honesty here is disarming and slightly damning. 400 trajectories is a whisker of data; loss 0.6559→0.4947 tells you nothing about coding competence; there are no benchmarks anywhere in the card. This is vibes-plus-plumbing distillation: the value proposition is "it codes in Fable 5's manner locally," and the evidence offered is the teacher's name and a setup guide. Whether that holds up is entirely untested in this document.

> "Because the fine-tune leaves it untouched, the GGUFs here omit it to save you ~22 GB per download. Download the engram table once and pass it with `--ple` — without it, `llama.cpp` will not start."

A genuinely clever engineering trade — freeze and dedupe the invariant 22 GB component across a whole model family — that pushes complexity onto every downstream user and breaks two major runtimes (Ollama, LM Studio) outright. The card even ships a `make_ollama.py` to paper over the gap. This is the friction cost of cutting-edge open architectures arriving faster than tooling can absorb them.

> "**Coding agents (OpenCode / Cline / Roo):** `--jinja` enables Qwen4's native `!<function=...>` XML tool calling."

The remarkable part is what this card assumes: that the consumer of a local GGUF is, by default, a coding agent harness. The card includes copy-paste configs for OpenCode, Cline, Roo, Pi, and Hermes Agent before it ever shows a plain chat example. Local coding models are now sold agent-first.

## Key Themes

#concept #tool #pattern

- **Distillation as style transfer** — a frontier teacher's *workflow* (not just answers) moved into open weights via 400 trajectories and assistant-only loss masking.
- **Architecture as packaging problem** — the PLE/engram split shows how novel architectures create novel distribution failures; the model works everywhere only via a community glue script.
- **MoE offload as the consumer enabler** — `--n-cpu-moe` plus a RAM-resident engram table turn a 35B model into an 8 GB-VRAM workload.
- **Agent-first distribution** — model cards now ship harness configs as first-class content.

## Analysis

Take the capability claims with a shaker of salt. There is no benchmark, no eval table, no head-to-head against the base model — the entire case for quality is "the teacher was Fable 5" and a falling training loss. A 1-epoch LoRA on 400 examples can plausibly teach a model a *format* and a *manner*; whether it teaches judgment is exactly the question the card never asks. Compare [[Self-Distillation]], where a model improving on its own outputs shows measurable benchmark movement — here the measurement is simply absent. That said, the recipe's restraint is also its defense: freezing routers and the engram table means the author can't have broken the base model's routing, and shipping the raw BF16 adapter invites others to check.

The more durable value is as a snapshot of the local-inference stack's maturity problem. The wiki's [[Local and Open Source Inference]] topic records that memory, not compute, is the binding constraint — this card is a case study in that thesis taken to its logical extreme, where a 22 GB table is *deduplicated out of the artifact* and reattached at load time. That's real systems thinking, and it's also why the model won't "just run": [[Qwen3.8 27B Hardware Tests]] shows how much of local-model practice is already VRAM arithmetic, and this adds a second file to the equation. The honest framing is [[Local Qwen Is Not a Worse Opus]]'s: a different tool — here, a style-distilled coding companion for an 8 GB laptop — not a frontier replacement, and with zero published evidence of how close it actually gets.

Finally, the family framing is the subtle story. "Frontier Distills" — Fable 5, DeepSeek-V4.1-Flash, GLM-5.2, Kimi K3, all on one open base — is the open-weights world's answer to the frontier's release cadence: one base model, many teacher flavors, switched like cartridges. [[Proxy-KD — Knowledge Distillation of Black-Box LLMs]] formalizes the technique; this card shows its folk practice, with the teacher's brand as the product's entire marketing. And the teacher itself is documented from the other side in [[Prompting Claude Fable 5.1]] — the model whose manner is being compressed here, including the same effort-dial and tool-call behaviors the card's flags tune.

---
*Sources: [[raw/qwen4-35b-a3b-fable-5-coding-distilled-gguf]], [[summary/qwen4-35b-a3b-fable-5-coding-distilled-gguf]]*
*Last updated: 2026-12-24*
