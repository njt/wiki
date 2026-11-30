# Photo to Space — a Single-File Photo-to-3D Workbench

One 15.2 MB HTML page turns any photo into a look-around-able scene — Apple's spatial scenes rebuilt with a hand-written 25M-parameter depth network, 4-bit quantised weights, and an exact ray-marching shader, all inside the page with zero dependencies. It is both a working artifact and a design document with every intermediate exposed.

---

The page is the latest entry in the Mold & Yeast series of single-file software (after [[Shop — a Design Canvas Built on Code (html.moldandyeast.com)]]), and it applies the same discipline to machine learning: Depth Anything V2 Small's forward pass written out in ~200 lines of JavaScript, every heavy step reduced to one hand-written WebAssembly matrix-product kernel, and the weights recompressed from 99 MB to 12 MB to fit inside the page's 16 MB budget.

The technical core is elegant:

> "The map from space to (s, w) is projective, and projective maps keep lines straight. So the ray of any new camera ... is a straight line in the photo's own coordinates."

By working in inverse depth, the parallax maths collapses so cleanly that the shader needs no mesh and is *exact* for a pinhole camera — a reminder that choosing the right coordinate system can dissolve a hard rendering problem entirely.

The quantisation story is the most instructive part for anyone running models locally:

> "As shipped by its authors the network is 99 MB ... each weight is rounded to a small integer with one step size per output row ... the integers are entropy-coded, which brings them to 4 bits a weight on average: 12 MB."

Three specific tricks — GPTQ-style error compensation against real activations, precision allocated per-tensor by its effect on the final depth map, and entropy coding — deliver 2.2% mean depth error at 0.991 correlation. That is the same compression playbook [[Choosing a GGUF Model]] covers for LLM weights, applied to a vision transformer, and a live demonstration of how far below fp16 you can go when the downstream task tolerates smooth error.

The honesty is as notable as the engineering. The page states its limits plainly — "It does not imagine. The hidden layer is the background continued, never a new object" — and positions itself between DepthFlow's simple parallax route and Apple's SHARP/Depth Pro stack, with a measured stereo-pair benchmark (17.6 dB PSNR vs 23.1 dB for ground-truth two layers) instead of vibes. It also includes the design brief *before* the code: goal, constraints, decisions, and an explicit "done means" list.

**Themes:** #tool #concept #pattern

## Opinionated take

This is what "local inference" can mean at the far end of the scale: not a 70B model on a gaming rig, but a 25M network living inside an HTML file, quantised so hard it fits a browser page budget and still within 2% of its reference. The workbench framing — every pipeline stage exposed with sliders and shown as live intermediates — is itself a design pattern worth stealing: it turns a black box into a lab. Against [[Local Models in Mid-2026]], which surveys the big-model end of local inference, this source anchors the small-model extreme and shows the economics: when the model is small enough, the deployment cost goes to zero and privacy is a side effect of the architecture ("The photo stays on this device"). The one weakness is the same one the page admits: no generative fill means the visible gap versus Apple is qualitative, not just quantitative — the honest engineering answer is a 12 MB network plus "say so plainly," and the page says so plainly.

## Related pages

- Strengthens [[Shop — a Design Canvas Built on Code (html.moldandyeast.com)]]: the same single-file, dependency-free, intermediates-exposed philosophy carried from design tooling into ML inference.
- Nuances [[Local Models in Mid-2026]]: the small-model end of local inference — 12 MB in a page — rather than another frontier-model-on-a-GPU data point.
- Shares its quantisation playbook with [[Choosing a GGUF Model]]: error-compensated rounding and entropy coding at 4 bits, here applied to a vision transformer with the same "smooth errors survive" logic.

---
*Sources: [[raw/html-moldandyeast-com-html-moldandyeast]], [[summary/html-moldandyeast-com-html-moldandyeast]]*
*Last updated: 2026-12-01*
