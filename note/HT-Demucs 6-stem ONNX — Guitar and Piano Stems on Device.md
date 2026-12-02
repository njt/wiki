# HT-Demucs 6-stem ONNX — Guitar and Piano Stems on Device

StemSplitio's ONNX export of Meta's 6-stem HT-Demucs adds guitar and piano stems to the standard drums/bass/other/vocals split, runs without PyTorch on CPU, CoreML, CUDA or even in the browser, and ships as a 258 MB (or 136 MB fp16-weights) artifact with parity numbers and a pure-numpy reference implementation.

---

The pitch is narrow but real: if you need **guitar or piano isolation**, this is apparently the only off-the-shelf ONNX model on the Hub that does it. Everything else on the card is disciplined engineering documentation — parity verification against PyTorch, an input/output tensor spec, honest SDR tables with "no public baseline" caveats, and a family of sibling repos so you can pick the right trade-off.

## Key quotes

> If you need guitar or piano isolation, this is the only off-the-shelf ONNX model on the Hub that gives you that.

The whole reason to pick this model is one sentence, stated up front. Honest positioning beats a general "state-of-the-art separator" claim.

> The 6-stem variant overlaps with the 4-stem on the first 4 stems but with slightly different separation behavior — the extra guitar and piano heads change what "other" learns to keep.

A subtle and important point: stems are not independent add-ons. Adding heads redraws the boundary of the residual "other" bucket, and the measured cost shows up there (~5.5 dB vs ~9 dB for drums).

> Parity at 2.42 × 10⁻⁴ on first try.

The export pipeline applies four known patches (complex STFT → sin/cos Conv1d, Fraction → float, hardcoded positional shift, hand-rebuilt multi-head attention from Linear/bmm/softmax). The 6-stem head is wider but "the surgery is identical" — the value of a reusable export pipeline is that the second model is cheap.

## Key themes

#tool #pattern #concept

## Analysis

This is a model card as it should be written: tensor shapes, latency tables, and failure-mode honesty. The interesting engineering story isn't the model — Meta published that — it's the **export surgery**. ONNX export of hybrid transformer/conv audio models keeps tripping over ops with no symbolic (complex STFT, native multi-head attention), and StemSplitio's four patches are documented as a repeatable recipe, not a one-off hack. That recipe, packaged as `demucs-onnx[export]`, is arguably the more durable artifact than the weights.

The trade-offs are stated without spin: the fp16 variant is smaller on disk but "same runtime memory / latency", which the card admits plainly rather than implying a speedup. Guitar and piano SDR is "extracted-track-quality (no public SDR baseline)" — i.e., you can't compare it to anything, so trust your ears. And the implicit business model sits in the last section ("Skip the infrastructure — use the StemSplit API"): the open export is also the funnel. A fair deal, given MIT licensing and the original model being open anyway.

Where does this fit in the wiki's local-inference story? It's the audio counterpart to the text-world pattern of shipping open models as portable artifacts that run anywhere: CoreML on a Mac, WASM in a browser tab, 136 MB bundled in an iOS app. Music source separation has quietly become a solved-enough problem that the frontier has moved from "can we separate?" to "how small, how fast, and which stems."

## Related pages

- [[Moises — AI Music Separation and Creation]] — the commercial, productised take on the same stem-separation task; this model card shows the open-weight raw material underneath such products.
- [[SAM Audio]] — a newer-generation audio foundation model from the segmentation lineage; this source is the pragmatic, deployed, small-model counterpoint.
- [[Local Models in Mid-2026]] — the survey of what open/local models can do; this is a concrete audio instance of "good enough, runs anywhere, no cloud."
- [[Indexing 669 GB of GoPro Videos with Local ML]] — same spirit of running ML on your own hardware for personal media; stem separation is the music-side equivalent of local transcription.

---
*Sources: [[raw/htdemucs-6s-onnx]], [[summary/htdemucs-6s-onnx]]*
*Last updated: 2026-12-03*
