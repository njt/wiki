# Haru-122B-A10B-Preview

higurashi's release of a 122B-parameter open-weight (Apache 2.0) full-duplex speech-to-speech foundation model — a ~30× scale-up from Haru-4B — framed as the "GPT-3 moment" for conversational speech AI. The differentiator is expressiveness: trained on real human-to-human conversation rather than synthetic speech, it backchannels, laughs, overlaps, and speaks while listening, in nine languages. It runs on a single RTX 4090 with 2-bit quantization and CPU offloading, with a fine-tuned V1 and commercial API promised mid-December 2026.

---

## Key quotes

> "The conversation itself is the value of the product."

The most interesting claim in the release, and one most voice-agent coverage skips: in consumer and entertainment settings the speech is not an interface to a task — it *is* the product. That inverts the usual efficiency framing of voice AI (faster than typing, hands-free) and explains why they optimize for laughter and timing rather than latency benchmarks alone.

> "Emotional nuances and natural speech timing, which are difficult to reproduce when relying primarily on synthetic speech, are what make communication truly human-like."

An argument against the common pipeline of training on TTS-generated data: synthetic speech erases exactly the imperfections (backchanneling, hesitation, overlap) that read as human. Data provenance, not architecture, is their stated edge.

> "Following dGSLM (2022, 23M), Moshi (2024, approximately 7B) demonstrated their potential... The model's intelligence has improved significantly, reaching a stage where we can begin to concretely consider how it can be used in the real world."

The scaling-law analogy is doing heavy lifting here — GPT-2→GPT-3 mapped onto dGSLM→Moshi→Haru-122B. It is self-serving but not unreasonable, and they are honest that current-model intelligence "remains limited," with controllability, tool integration, and dev environments still open problems.

> "Despite its large size of 122B parameters... the model can run in an environment equipped with an NVIDIA GeForce RTX 4090 (24GB VRAM) and 64GB of CPU RAM, using techniques such as 2-bit quantization and offloading."

A 122B model on a consumer GPU is the practical headline for anyone running models at home. The cost is presumably speed and quality, which the "Preview" label conveniently hedges.

## Themes

#concept — full-duplex speech-to-speech as a scaling frontier
#tool — an open-weight model release with a live web demo and API waitlist
#pattern — the "GPT-3 moment" framing as a funding/research narrative
#project — GENIAC-supported Japanese foundation-model effort

## Opinionated take

This is a credible and slightly unusual release: most open-weight speech work sits at 1–8B (Moshi being the reference point), so a 122B full-duplex model under Apache 2.0 is a genuine shift in what the open community can touch. The 30× scale-up claim paired with an RTX 4090 footprint shows they thought about both ends of the accessibility story.

The weak points are the ones they half-admit. "Preview" means unstable response quality — this is a research announcement as much as a usable model. And the GPT-3 analogy is doing rhetorical work: text scaling laws were established before GPT-3 shipped; the equivalent for full-duplex speech is asserted, not demonstrated. Real-world human-to-human training data is a defensible moat, but "natural" is hard to evaluate, and none of the claimed expressiveness gains come with an eval — you are asked to listen to the demos and trust your ears.

Worth watching for what the mid-December V1 and API actually stabilize.

## Related pages

- Strengthens [[Local and Open Source Inference]]: a 122B open-weight model running on a single RTX 4090 via 2-bit quantization and CPU offloading extends that page's story of frontier-ish models becoming home-hardware feasible.
- Nuances [[AI Research and Models]]: a model release whose headline claim is conversational expressiveness rather than benchmark scores — a reminder that "capability" is multidimensional and partly unevaluated.
- Complicates [[Munder Difflin — Clones of You, Not a Shared Bot]]: where that page treats conversation as a commodity interface to synthetic coworkers, Haru argues conversation itself is the product — two very different bets on what voice agents are for.
- Shares the Apache-2.0 open-weights-with-API-roadmap playbook with [[Caveling-2-Mini — Trimming the Thinking]], though aimed at speech rather than reasoning efficiency.

---
*Sources: [[raw/haru122b]], [[summary/haru122b]]*
*Last updated: 2026-12-04*
