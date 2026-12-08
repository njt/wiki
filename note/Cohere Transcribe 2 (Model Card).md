# Cohere Transcribe 2 (Model Card)

Cohere's open-weight ASR release: a 2B-parameter Conformer-based encoder-decoder (plus a 450M "Nano" sibling) that transcribes 14 languages, detects language, emits verbatim or clean transcripts, and — the distinctive part — produces word-level timestamps and standalone forced alignment from the same encoder pass, all under Apache 2.0. The card is a benchmark-heavy release announcement with unusually candid limitations.

---

## What the model is

- **Architecture**: a FastConformer encoder (rotary embeddings, QK norm, SwiGLU, RMSNorm) extracts acoustic features; a small Transformer decoder with grouped-query attention generates tokens; two tiny heads on the encoder time the words. Trained from scratch with cross-entropy plus Bayes-risk CTC and BCE for the timestamp heads.
- **Sizes**: 2B (Transcribe 2) and 450M (Nano), both Apache 2.0.
- **One pass, three outputs**: transcript, word timestamps at 10 ms resolution, and forced alignment of a transcript you already have (run the encoder without decoding). No separate alignment model — this is the architectural claim that matters.
- **Modes**: verbatim (keeps "uh" and repetitions) vs clean; language auto-detected or pinned; batched input with per-clip language.

## The numbers that carry it

> At release, Cohere Transcribe 2 is the most accurate open model on the Open ASR Leaderboard, third overall behind two commercial APIs, and it leads the Far-field ASR Leaderboard.

Best-open is the real claim; third-overall is the honest one. On FLEURS 14-language average it hits 2.99 WER vs 5.33 for its predecessor, and it survives hard conditions — 13.26 WER on CHiME-6 far-field conversations, 7.05 on code-switching — where other open models (Musci-ASR 30.75 on Greek, parakeet-ultra 31.69) fall apart.

> HushBench, clips with any output (%): 0.00 vs 48.71 for cohere-transcribe (03-2026).

The most striking row in the table: the previous release hallucinated output on half of non-speech clips; this one never did. For pipeline use — where a hallucinating ASR stage poisons everything downstream — that is worth more than a WER point.

> On one H100, vLLM reaches 4,310 RTFx on long audio, or 3,969 RTFx with 80 ms word timestamps.

Throughput is a feature here, not an afterthought: the card positions the model on the open-weight accuracy–throughput Pareto frontier, with the 450M Nano at 8,120 RTFx and 20,472 RTFx pooled on the Open ASR Leaderboard.

## The candour is the quality signal

The limitations section is refreshingly unspun: no native streaming (only VAD-segmented WebSocket workarounds), no free-form prompting or custom vocabulary biasing, no speaker diarization, word timestamps evaluated on only three languages, 10 ms precision lost in the vLLM path (80 ms CTC head instead), and auto language detection measurably worse on clips under 4 seconds — with a concrete mitigation (merge VAD segments, pass the language). Very few model cards quantify their own failure modes this precisely.

## Ecosystem as distribution

The card lists a dozen dictation and meeting-notes apps (Superwhisper, Handy, OpenWhispr, Whisper Memos...) plus mlx-audio, GGUF builds, and a Rust port within days of release. This is the open-weights flywheel in action: Apache 2.0 + small parameter count + a dictation-shaped product gap is exactly what the local-first audio crowd was waiting for. Whisper had this niche; nothing current held it at this accuracy.

## Key themes

#tool #concept #asr #open-weights #speech-recognition #forced-alignment #benchmarks

## Opinionated analysis

The strategically interesting thing is not the WER table — it's that this is a *specialised* small model beating a generation of generalist ones. Cohere released a 2B model trained from scratch for one job, and it outperforms the previous release at the same size by 1.58× throughput and a full WER point, while the 450M sibling beats that predecessor outright. That is a data point against the "one giant model per modality" default, and consistent with the pattern in [[Whistle — On-Device Speech Recognition]], where a 16.9 MB specialist also beat Whisper at its niche.

It also quietly attacks Whisper's last moat: word timestamps and forced alignment. Whisper-derived alignment (WhisperX-style) was the ecosystem default; this model does alignment in the encoder pass itself, and tops FA-Bench doing it. [[Quebec (Yarn's Forced Aligner)]] had to build a three-stage pipeline to reach 77% of word edges within 20 ms — a model with native 10 ms boundary heads changes what that pipeline needs to be.

The honest limitation worth flagging for the wiki's own interests: no custom vocabulary biasing. Agent-mediated dictation is full of proper nouns, code identifiers and jargon — exactly what keyword-biasing automata like Whistle's Aho-Corasick exist for. Transcribe 2 will transcribe "Kubernetes" as whatever sounds right.

## Related pages

- [[Whistle — On-Device Speech Recognition]] — the same small-specialist-beats-Whisper pattern taken further down the hardware curve; strengthens this card's implicit thesis that dedicated ASR models, not generalist ones, own the niche.
- [[Quebec (Yarn's Forced Aligner)]] — a hand-built forced-alignment pipeline for exactly the capability this model now ships natively; complicates it by showing how much engineering the encoder-head approach just obsoleted, and how much resolution claims still need per-language validation (Transcribe 2 only evaluated three).
- [[Handy]] — one of the dictation apps listed in the card's ecosystem table; a natural local-first front end whose Whisper/Parakeet model backends now have an Apache-2.0 top-of-leaderboard alternative.
- [[talat — Local-First Meeting Transcription]] — the meeting-notes product shape the ecosystem table is aimed at; a model like this at 450M makes on-device meeting transcription an accuracy story instead of a privacy compromise.

---
*Sources: [[raw/cohere-transcribe-2-0]], [[summary/cohere-transcribe-2-0]]*
*Last updated: 2026-12-08*
