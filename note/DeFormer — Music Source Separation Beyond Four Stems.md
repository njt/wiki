# DeFormer — Music Source Separation Beyond Four Stems

Meta FAIR and the Hebrew University's DeFormer is a music source separation model that breaks the entrenched four-stem convention (drums/bass/vocals/other), separating a stereo mix into 12 instrument-group stems — reaching 6.59 dB mean cSDR across all 12 targets, 1.06 dB ahead of four retrained baselines, with a human study of professional production annotators confirming gains in audio quality and reduced adjacent-source bleeding.

---

## Body

The interesting move here is refusing the category convention. Nearly every production separation system since SDR became the metric has used the four-stem split — and the "other" stem is where the problem hides: guitars, keys, synths, brass, and everything else entangled into one bucket. DeFormer's argument is that going to 12 targets isn't a scaling chore but a qualitatively harder task: finer target distributions mean sparser, more skewed supervision and more spectral entanglement between neighbouring instruments. The response is architectural (extended cross-source interaction during separation) plus a training recipe built for sparse/skewed data.

The evaluation discipline is the best part of the page: the four baselines were *retrained at the same target count* rather than quoted from their papers, and the subjective study used domain-expert annotators with professional music production backgrounds on both quality and bleeding.

---

## Key Quotes

> "In this work, we introduce DeFormer, a music source separation model capable of separating a given mixture to 12 instrument group tracks (stems)."

The headline number hides the real claim: the four-stem convention was a bottleneck artefact, not a law of nature. [[SAM Audio]] attacks the same constraint from the opposite direction — prompting any arbitrary sound rather than fixing 12 buckets. Between them, the fixed-stem era looks finished.

> "Expanding the task from 4 to 12 demands greater sensitivity to instrument-specific cues due to finer distinctions in the target distribution, e.g., sparsity, spectral (or timbral) entanglement."

The honest acknowledgment that more stems is a different problem, not just more of the same. Every extra head redraws the residual boundary — a dynamic the [[HT-Demucs 6-stem ONNX — Guitar and Piano Stems on Device]] teardown already observed empirically when adding guitar and piano heads changed what "other" learned to keep and cost it ~3 dB there.

> "DeFormer reaches 6.59 dB mean cSDR over 12 targets, 1.06 dB ahead of the closest of four baselines we retrain at the same target count."

Retraining the baselines at equal target count is the comparison most separation papers skip. Numbers quoted from 4-stem papers against a 12-stem system would be meaningless; this is the fair version.

> "A notable gap in subjective performance on both general audio quality and adjacent source bleeding, measured in a conducted human study involving domain-expert annotators with professional music production backgrounds."

Domain-expert listeners, not MTurk. Bleeding — the failure mode users actually notice — gets measured explicitly alongside quality.

---

## Key Themes

- **#concept Stem taxonomy as a design decision** — how many buckets you separate into is an architectural choice with downstream costs, not a given.
- **#pattern Sparse/skewed supervision** — rare instruments need training recipes that handle long-tail class imbalance, a problem general enough to matter beyond audio.
- **#tool A shipped research artifact** — paper, code, weights, listen page; comparable in packaging to Meta's other audio releases.

## Critical Analysis

The page is a project landing page, not the paper: "an architecture that extends cross-source interaction" is the entire technical description, with no detail on the mechanism, the training recipe, or the 12-stem taxonomy itself (which instruments, which groups?). You have to go to arXiv 2612.27220 for anything load-bearing. That said, the *shape* of the claims is unusually disciplined: equal-count retrained baselines and an expert subjective study are exactly the two things this field usually fakes. The 1.06 dB margin is solid but not enormous; the bleeding result is arguably the more practically important one.

The strategic reading: this and [[SAM Audio]] bracket the future of separation — DeFormer scales the fixed taxonomy to a saner granularity, SAM Audio dissolves the taxonomy into prompting. DeFormer is the more deployable of the two today; deterministic stem sets are what a DAW wants. [[Klangio Transcription Studio]] then takes the next step past separation entirely — notating the separated instruments, which is where the downstream value actually lives.

## Related Pages

[[SAM Audio]] — Meta's prompted separation model attacks the same four-stem constraint from the opposite direction: DeFormer fixes a better taxonomy, SAM Audio abolishes taxonomies via text/visual/span prompting; together they strengthen the argument that fixed stems are a legacy interface. [[HT-Demucs 6-stem ONNX — Guitar and Piano Stems on Device]] — the empirical precursor to DeFormer's thesis, showing that adding just two stems already redistributes the residual "other" bucket; DeFormer systematises what that export hack revealed. [[Klangio Transcription Studio]] — the downstream consumer of this kind of separation: polyphonic transcription needs exactly the instrument-level isolation DeFormer provides, complicating the note's framing of transcription as a harder-but-separate problem.

---
*Sources: [[raw/deformer]], [[summary/deformer]]*
*Last updated: 2026-12-29*
