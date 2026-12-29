---
url: https://facebookresearch.github.io/DeFormer/
title: "DeFormer: Latent-Based Music Source Separation Beyond Four Stems"
author: Or Tal, Yossi Adi (Meta FAIR; The Hebrew University of Jerusalem)
date_fetched: 2026-12-29
date_published: 2027 (ICLR 2027 submission; arXiv 2612.27220)
topics:
  - ai-research-and-models
---

Meta FAIR and Hebrew University's DeFormer is a music source separation model that breaks the industry's four-stem convention (drums, bass, vocals, other) by separating a stereo mix into 12 instrument-group stems. The project page carries the abstract, links to paper (arXiv 2612.27220), code and weights, an overview video, and an ICLR 2027 citation block.

The technical claim is that going from 4 to 12 targets is not just more heads — finer distinctions between instrument groups demand greater sensitivity to instrument-specific cues like sparsity and spectral (timbral) entanglement. DeFormer answers with an architecture that extends cross-source interaction during separation plus a training recipe adapted to sparse and skewed supervision (rare instruments show up in few mixes, and stems are mostly silence).

Results: 6.59 dB mean cSDR across 12 targets on the held-out set, 1.06 dB ahead of the closest of four baselines retrained at the same target count — a fair comparison that retrains baselines rather than quoting stale numbers. A human study with professional music production annotators shows a notable gap on both general audio quality and adjacent-source bleeding.

---

*Source: [[raw/deformer]]*
