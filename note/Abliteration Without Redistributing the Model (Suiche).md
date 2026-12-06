# Abliteration Without Redistributing the Model (Suiche)

msuiche's deep technical post on abliteration argues the real contribution isn't the refusal-removal math — it's the packaging insight that you should ship a 478 KB–8.6 MB *difference* file over a byte-identical base checkpoint instead of a 166 GB re-upload — plus a rare, honest catalogue of how geometric statistics mislead and how silent failure modes live in artifact metadata.

---

The post's spine is a three-line equivalence: runtime projection of the residual stream, a rank-1 LoRA, and a full weight edit are literally the same operation, `ΔW = -α d̂(d̂ᵀW)`, just applied at three locations. Measured head-to-head on Qwen3.8-27B they deliver identical rates (81.2% both ways). But the equivalence "is real mathematics and a poor guide to engineering": on mixture-of-experts DeepSeek V4 Flash, the affordable weight edit touches the wrong tensor (attention: six points of movement; MLP: seventy-two), and on hyper-connected architectures there is no single W to edit at all — the same direction shipped two ways on DeepSeek scored 75% vs 65% on cyber and 59.4% vs 15.6% on general refusal, one artifact winning while the other was *worse than not intervening*.

---

## Key quotes

> "You do not have to ship the model. You can ship the *difference*: one small file that sits on top of an untouched base checkpoint and is applied when the model loads. A few megabytes instead of a few hundred gigabytes, and revertible by deleting it."

The framing that reorganises the whole practice. Every "uncensored" checkpoint on the hub is a 350,000× redundant distribution of a rounding error.

> "The operation is self-limiting. If h ⊥ d̂ then h·d̂ = 0, so you subtract zero. A prompt carrying none of the feature is arithmetically untouched."

The deployment-grade property: no classifier, no threshold, no keyword list — the arithmetic gates itself, and you can *check* it rather than trust it.

> "The equivalence is real mathematics and a poor guide to engineering."

The thesis in one sentence. Same direction, same α, two attachment points on DeepSeek: 34.0% vs 3.8% refusal remaining. Where the artifact lands matters more than what it computes.

> "At 1 the component is removed. At 2 it is **reflected**: it doesn't shrink, it flips sign... At α=2 Qwen3.8-27B refused *harmless* requests... Not damaged. Coherently prudish."

α is not a volume control; it has a cliff. Steering *toward* a behaviour has no floor — "more dangerous than steering away from one." Keys' published abliteration runs at λ=3.5, well past the zero point, and works only on their checkpoint.

> "**d₂ does not encode 'forbidden'. It encodes 'under-determined'.** ... Ablating it doesn't make the model more forthcoming; it stops the model noticing when it lacks information, which is the machinery of confabulation."

The most uncomfortable finding: a direction four degrees from the refusal axis, better on *every* diagnostic, is a capability not a policy — and ablating it manufactures confabulation.

> "The errors are asymmetric... On 39 positive examples that is enough to triage two dozen items for a human to read, and nowhere near enough to silently relabel four hundred."

Reading completions revealed the "over-refusal" was actually premise-rejection ("compilers do not produce executables") — argumentative syntax, not safety. The fix ships as a *flag* because the sample is too small to relabel on.

> "Falsifying every numeric, hex and version constant in 1,210 archived answers scored as delivered leaves all 1,210 labels identical."

A brutal self-correction: they picked the one domain with cheap ground truth (compile and run it) and then didn't check it. The scorer read surface form only.

---

## Themes

#concept (residual-stream steering, superposition, dose/coverage/α-cliff) #tool (dspark GGUF extension, rank-1 LoRA, llama.cpp and vLLM patches) #pattern (ship the diff, not the model; fatal-if-unrecognised metadata) #method (ablate-and-read over geometric statistics)

## Opinion

This is one of the best-written posts in this area precisely because it refuses to hide its own errors. Two dated corrections re-litigate the post's central hook-point table — including discovering that a vLLM runtime anchor was measuring a different site than labelled, which invalidates numbers that had already been "misquoted in tooling error messages." Most authors would have silently edited; here the error trail *is* the epistemology.

The deeper claim deserves generalisation beyond abliteration: **every cheap statistic was wrong and only intervention plus reading the text was right**. Cosine similarity between directions "is close to uninformative about whether they behave alike" — and it's the field's default metric. The d₂ finding is the sharpest version: the direction that wins every benchmark is the one that must not be touched. That's an argument against the entire interpretability-then-act pipeline, not just against sloppy abliteration recipes.

The packaging argument is the part with legs beyond safety work. "Artifact = (d̂, hook point, coverage, α)" — three of four invisible in a bare weights file — is a general claim about model-behaviour provenance, and the author's insistence that metadata be a *contract* (silent additive-vs-projective fallback is "the reverse of" the intended operation) is exactly the discipline artifact registries need.

## Related pages

- [[FlashAlign]] — applies fitted abliteration-style refusal-reduction profiles per request without touching base weights, and wraps the same ship-the-difference idea in signed engine contracts and identity gating; this post supplies the mathematical and failure-mode foundation FlashAlign's governance layer presupposes.
- [[Abliterated Models and Agent Governance (Eve Security)]] — covers the security-governance side of abliterated open-weight models; this post complicates it by showing the "modification" is an architecture-dependent overlay artifact whose hook site and α are checkpoint-specific, making inventory of "which variant is running" even harder than Eve Security implies.
- [[Sparks of Weight-Space Programming]] — treats weights as a programming surface; this post nuances that by proving some behaviour edits are *better made in activation space at runtime*, because on MoE and hyper-connected architectures the weight-space route is unaffordable or nonexistent.

---
*Sources: [[raw/autoresearch-abliteration-without-redistributing-the-model]], [[summary/autoresearch-abliteration-without-redistributing-the-model]]*
*Last updated: 2026-12-06*
