# Granite Docling V2 2B

IBM's Docling team ships a 2.2B Apache-2.0 vision-language model that turns any page image into **DocLang** — a single-token-per-element markup carrying type, bounding box, reading order and content — at 95.8% pooled accuracy over 20,502 pages, beating systems twice its size while running at ~10 pages/second on one H100. The model card is equal parts model release, format spec, and serving manual (Transformers, vLLM with MTP speculative decoding, MLX with an 8-bit quant).

---

## What it is

One generation gives you headings, paragraphs, lists, tables with merged and header cells, LaTeX formulas, code, pictures with captions and text inside them, and headers/footers. Output converts losslessly to Markdown, HTML or JSON through `docling-core`. It is a successor to SmolDocling and Granite-Docling 258M, and like them it is a **converter, not a chat model**: it only accepts `<doclang>` plus task prompts (`<table>`, `<formula>`, `<ocr>`, `<layout>`, `<detailed>`), not free-form questions.

## Key quotes

> "Lean on compute, rich in structure: any page becomes DocLang, with text, tables, formulas, layout and every picture described."

The tagline is the thesis. The bet isn't scale — it's that a document's structure is worth encoding as a first-class format, and a small model can learn it well.

> "Every tag and every coordinate is a **single token**, so a page's full structure costs far fewer tokens than HTML. The format is strict enough to validate mechanically."

This is the design insight the whole release rests on. A structured output format is cheaper to *generate*, cheaper to *verify*, and cheaper to *store* than prose-that-looks-like-structure. Bounding boxes on a 512×512 grid as four location tokens; OTSL cell tokens for tables. Compare with agents emit-JSON-and-pray.

> "We score every system against ground truth that we converted to DocLang and revised by hand, with one scorer and one conversion path for all models. These numbers are **not comparable** with scores published on the original benchmarks."

Unusually honest evaluation framing: pooled over 20,502 pages, all systems mapped through one conversion path, outputs that can't parse as DocLang score 0 — and an explicit warning not to compare with leaderboard numbers. The Benchmark Explorer publishes per-page predictions so you can check.

> "The model only takes `<doclang>` and these task prompts; it does not follow free-form instructions or answer questions."

A deliberate narrowing that most model releases would hide. "Prompt for only what you need" — and prompt *exactly*, since "other spacing or punctuation lowers quality." Prompt-sensitivity as a documented interface contract rather than a bug.

## Key themes

#concept — structured output as a token budget: DocLang's one-token-per-tag-and-coordinate design makes full-page structure cheaper than HTML, the same economics that make DSLs win over verbose encodings
#tool — a document-to-structure converter you can self-host: Apache 2.0, ~6 GB in bf16, ~4 GB at 8-bit, vLLM or MLX, no conversion needed on Apple silicon
#pattern — self-drafting speculative decoding: the model's own MTP heads draft 3 tokens per step and the model verifies them — 10.1 vs 6.8 pages/s, and 1.9× faster greedy on MLX
#concept — evaluation hygiene: one scorer, one conversion path, pooled over all pages, per-page predictions browsable in a public explorer

## Opinionated take

The most interesting thing here isn't the benchmark win — it's that the format *is* the product. DocLang is a strict, machine-validatable, token-efficient intermediate representation, and the model is the best available encoder into it. That's the same shape as good systems engineering everywhere: pick the durable artifact, optimise everything against it. The obvious comparison is OCR/document-parsing rivals (MinerU 2.5 Pro, Nemotron 3.5 Parse, dots.mocr) that beat it on individual benchmarks but lose the pooled score; IBM's "one conversion path for everyone" methodology is exactly the kind of scoring discipline most leaderboards refuse.

The weakness worth noting: this is a narrow instrument by design. It cannot answer questions, refuses free-form prompts, and degrades if you mistype a space. That's a feature for pipelines and a trap for people expecting a general VLM — the model card says so plainly, which is to its credit.

Also notable for the wiki's local-inference thread: the 500M sibling runs 18.5 pages/s on one H100 with a density router, and the Apple-silicon story (MLX, 8-bit, speculative decoding with a drafter still only on a git branch) shows the edge-serving gap between NVIDIA and Silicon server stacks.

## Related pages

- [[OvisOCR3]] — the closest existing page: another open-weight sub-1B document-parsing model unified via task prompts. Granite Docling V2 strengthens that page's claim that task-prompted document parsing is consolidating into a small-model niche — and complicates it, since here the structured intermediate format (DocLang vs OvisOCR3's raw outputs) is the differentiator.
- [[mlx-dspark]] — the MLX speculative-decoding library. This release is a concrete high-value consumer of exactly that pattern: a model shipping with its own MTP drafter for 1.9× greedy speedup on Apple silicon, showing where the DSpark/DFlash drafter ecosystem is heading.
- [[When Smaller Models Win]] — this source is a strong new datapoint for that argument: 2.2B beats 3B–5.3B systems at document parsing, and a 500M sibling nearly matches it, because the task is narrow and the output format is structured.
- [[Indexing 669 GB of GoPro Videos with Local ML]] — a different local-ML pipeline built on small open models (Whisper, YOLO, Qwen2.5-VL). Granite Docling V2 is the missing piece that page's kind of local-first stack would reach for on the document side, runnable on the same Apple-silicon hardware.

---
*Sources: [[raw/granite-docling-v2-2b]], [[summary/granite-docling-v2-2b]]*
*Last updated: 2026-12-03*
