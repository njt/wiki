# Neutrino-2 — A 26.4B Reasoner in 4.8 GB

Fermion Research's release of Neutrino-2, a sub-2-bit quantised 26.4B looped reasoning model that keeps 98.8% of its base model's accuracy in a 4.8 GB file, runs 44–102 tok/s on a fanless MacBook Air, and ships with a compressed KV cache fitting 131K context in 6.3 GB of RAM — the strongest claim yet that a frontier-class reasoner can be a laptop-native, local-first artifact.

---

## What it is

Neutrino-2 is built on Inkling-2-Mini (Thinking Machines Lab) and compressed to 4.07× smaller than the official 19.5 GB release and 10.87× smaller than 16-bit weights. The headline framing is "intelligence density": 16.8 points per GB, versus 4.3 for the official release and 0.1 for a 675B FP8 Mistral-Large-3. On nine benchmarks (11,689 prompts) it retains 98.8% of the official release's average, tying on MATH-500 and *beating* the full-precision release on HumanEval+, BFCL tool calling, and 11-language MGSM.

## Key quotes

> "Perplexity hides how compressed models really fail: loops halfway through a proof, broken JSON in tool calls, code that almost works, collapse outside English. So we tested what matters."

A sharp methodological point: compressed-model failures are behavioural, not statistical. Perplexity is the wrong yardstick for quantisation damage on reasoning models — you need loop detection, JSON validity, and multilingual coverage in the eval battery. This nuance strengthens the measurement arguments elsewhere in the wiki about evaluating what agents actually do rather than aggregate scores.

> "Looped models are the hardest kind of model to compress. Part of the network runs again and again on every token, so any error in that core is fed back into itself and compounds across long reasoning chains."

The architectural insight that makes the release interesting rather than just another quant: recurrence amplifies quantisation noise. Community sub-2-bit builds "fall back to 4-bit and 8-bit for large parts of the network and stall between 7 GB and 9 GB." Neutrino-2 claims to keep the full reasoning loop at 4.8 GB with zero repetition loops across all 11,689 prompts — where rivals ban tokens or unpack to 56–112 GB at serve time.

> "Most sub-2-bit checkpoints look small on disk and crawl when you run them. Generic runtimes inflate the weights back to 16 bits before every matrix multiply."

The real thesis of the piece: compression only pays if the kernels honour it. Fermion wrote fused Metal 4, ARM64 NEON and CUDA (SM75–SM120) kernels that decode packed weights inside SIMD lanes and warp registers on the fly. That's why a fanless M5 Air sustains 102.1 tok/s with the draft head and 17.3 tok/s CPU-only — beating rivals running on the full GPU.

> "For the first time, a model under 5 GB can be your main model, not your fallback."

The framing the whole release is built around: sub-5 GB as the primary daily driver, with the compressed KV cache (Fermion-KV, full 131K context in 6.3 GB total RAM, 0.85 GB cache) making long agent sessions feasible on a 16 GB laptop.

## Key themes

- #concept — intelligence density (points per GB) as the metric that matters for local inference, and behavioural eval (loops, JSON, multilingual) over perplexity
- #pattern — native kernels over generic runtimes: the speed advantage exists only because packed weights are never expanded in memory
- #tool — the speculative decoding head (131 MB, 2.7% of model size, trained on 165M self-generated tokens, verified up to 16 tokens in parallel)
- #tool — Fermion-KV and the Collider agent CLI as the delivery vehicle: model, KV compression, kernels and agent harness shipped as one `pip install`

## Opinionated take

This is a vendor benchmark post, and it reads like one: every rival number is either measured on the authors' own harness or footnoted as "as reported by each vendor on its own benchmark suite" — an asymmetry the footnotes honestly disclose but the prose glosses. The "beats models up to 142× its size" line leans on non-reasoning and older checkpoints; the honest comparison is the 98.8% retention against the official release, which is genuinely strong if the harness is as identical as claimed. The self-published-speculative-head speed numbers are the least verifiable and the most load-bearing for the "main model, not fallback" pitch.

That said, the release is structurally more interesting than a typical quant drop. First, the looped-architecture compression problem is real and their claim — full loop preserved, zero repetition loops, no token bans, no unpack-at-runtime — targets precisely the failure modes that made sub-2-bit models unusable. Second, shipping the KV-cache compression and the agent CLI in the same runtime turns a model release into a local-agent stack, which is where this wiki's actual interest lies. Third, the license (free under $1M revenue, commercial above) is a quiet re-derivation of the open-weight business model. If the numbers survive independent replication, the "under 5 GB main model" claim is plausible; until someone else runs it, treat the tables as marketing with unusually good footnotes.

## Related pages

- [[Bonsai 2 27B]] — PrismML's ternary 27B is the most direct rival named in the piece; Neutrino-2 claims 6× faster decode with the draft head and higher retention (98.8% vs 98.2%), continuing the sub-2-bit escalation this page tracks.
- [[Caveling-2-Mini — Trimming the Thinking]] — the other major post-train of the same Inkling-2-Mini base; where Caveling attacks reasoning-token cost at full precision, Neutrino-2 attacks weight and KV-cache size, making the two complementary halves of the same "cheap looped reasoner" endgame.
- [[mlx-dspark]] — Apple-silicon speculative decoding with drafters and lossless verification; Neutrino-2's custom 131 MB head trained on self-generated traces is the vendor-integrated version of the same technique.
- [[KV Cache Locality]] — Fermion-KV's 0.85 GB cache for 131K context is a data-point for how KV-cache engineering, not just weight quantisation, now decides what fits on a laptop.
- [[Local Qwen Is Not a Worse Opus]] — Ellis's "different tool, not worse tool" boundary gets pressed by Neutrino-2's claim to be a *main* model; the looping problem Ellis hit is exactly what the loop-breaker and zero-loop eval claim to have fixed.

---
*Sources: [[raw/neutrino-2]], [[summary/neutrino-2]]*
*Last updated: 2026-12-25*
