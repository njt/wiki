# Cohere Transcribe 2 Nano

Cohere Labs' Apache-2.0 450M-parameter ASR model for 14 languages: a FastConformer encoder-decoder that transcribes, times words to 10 ms, and forced-aligns from one encoder pass, beating the previous 2B release with a quarter of the parameters and hitting 8,120 RTFx on one H100 under vLLM.

---

The model card reads like a deliberate argument about where ASR value lives: not in scale, but in the efficiency frontier. Nano outperforms the 2B `cohere-transcribe-03-2026` across the suite (FLEURS 14-language average 4.51% vs 5.33% WER) and lands on the "open-weights batch-offline Pareto frontier" — with per-dataset tables that don't hide the losses (thewhisper-large-v3-turbo edges it on public-set English average).

## Key quotes

> "It is also a forced aligner."

The quiet design decision that carries the card. Two small heads on the encoder time words; the same pass, run without decoding, aligns a transcript you already have. FA-Bench and the Nyra Speech Timing Benchmark put both Transcribe 2 models at the top of alignment and self-timing. One encoder pass doing transcription, timing and alignment is an economy of design most ASR stacks don't attempt.

> "HushBench, clips with any output (%): 0.00 / 0.61 / 48.71"

The most damning row in the whole table — and it's the previous Cohere release. Nearly half of non-speech clips produced hallucinated output from a 2B model shipped months ago. Whatever the WER story, this row says the real 2026 frontier in ASR is robustness to silence, and Nano's near-zero is the selling point.

> "No native streaming. No unstructured prompting. No speaker diarization."

An unusually honest limitations section. Conditioning is limited to language and verbatim/clean mode; diarisation must come from elsewhere. The card trusts the reader to walk away, which is itself a rarity in model-card culture.

> "On mixed-language speech, Cohere Transcribe 2 Nano makes more than twice as many errors as Cohere Transcribe 2 (14.91% vs 7.05% WER on SwitchLingua)."

Small models pay for their size in the places coverage is thinnest. The right size for the job, not the biggest — but know your audio.

## Key themes

#concept #tool #pattern

- **Pareto-frontier product design** — the pitch isn't "most accurate" but "best point on the accuracy–throughput curve," with the 2B model taking accuracy and Nano taking efficiency.
- **Ecosystem gravity of permissive licenses** — a dozen dictation and voice-memo apps (Superwhisper, Handy, FluidVoice, Nativ…) already ship it, mostly on Apple silicon via MLX and GGUF builds.

## Analysis

The card is benchmark-dense and candid about methodology (own runs vs leaderboard numbers flagged, human preference studies with reviewers, a footnote about not using a competitor's model released three days before publication). That candour is refreshing but remember who ran the numbers: nearly all comparisons are Cohere's own runs with Cohere's text normalisation, and only word timing in three languages is claimed evaluated. The efficiency story, though, is hard to dispute — 450M parameters beating the previous 2B release is exactly the "small models win on narrow tasks" pattern, executed at industrial throughput.

For the wiki, this slots into the on-device ASR conversation as a new efficiency anchor: where [[Whistle — On-Device Speech Recognition]] optimises for 16.9 MB CPU-only footprint and [[Tiny Audio]] shows a $25 trainable stack reaching 1.84% WER, Nano is the industrial version of the same bet — quarter-scale, alignment-native, server-grade throughput. It also strengthens the Cohere open-weight line: [[Cohere North Mini Code]] made the same Apache-2.0, run-it-yourself move for coding agents; Transcribe 2 Nano extends it to speech.

---
*Sources: [[raw/cohere-transcribe-2-0-nano]], [[summary/cohere-transcribe-2-0-nano]]*
*Last updated: 2026-12-08*
