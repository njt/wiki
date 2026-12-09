# Tiers, Confidence, and Grading Principles (Prime Radiant)

Prime Radiant's methodology page for grading frontier models into S/A/B/C tiers across 20 separate capability axes — task domains (software engineering, code review, regulated domains…), agentic execution (tool use, long horizon, orchestration…), and behavioural profile (cost, speed, ergonomics, calibration). The interesting content is not any particular model's grade but the grading discipline itself: rolling 6-month frontier normalisation, independent-benchmark-only IRT calibration, cross-family validation of qualitative cards, and provenance tags on every input.

---

The core design decision is **per-axis tiering against a moving frontier rather than a single leaderboard rank**. Tiers are recomputed daily against models released in the trailing 180 days; an S-tier model from a year ago is still scored, but decays naturally to A, B, or C as the cohort advances. S is defined relationally: clear the 90th percentile of the active cohort *and* stay within 4.0 points (0.4 SD) of the frontier ceiling — so S means "best-in-class current reliability," not "passed an absolute bar." Every model carries an overall confidence status (established or provisional), and individual cells can be flagged for thin benchmark evidence (`*`) or cross-family qualitative synthesis (`~`). That honesty about evidentiary weight is rarer than it should be in capability reporting.

The anti-gaming machinery is the second standout. IRT scopes calibrate strictly on independent third-party suites (Epoch AI, Terminal-Bench, OpenRouter DesignArena) with vendor self-reports excluded and thin or retired benchmarks aging out automatically. Qualitative cards — the ergonomic and calibration vocabularies like `surgical` vs `sweeping_rewrites`, `well_calibrated` vs `sycophantic`, `hallucination_prone` — must be audited and signed by a validator model from a *different vendor family*, with SHA-256 digests attached. The cross-family validation groups table (Anthropic models can't be graded by Claude, OpenAI by GPT, etc.) is an explicit structural answer to the self-grading problem that plagues vendor model cards.

The behavioural layer is where the page is most useful to practitioners. Closed vocabularies for ergonomics (`tends_to_overengineer`, `lazy_edit`, `strong_review_snr`, `shortcut_risk`) and calibration (`stubborn`, `over_refuses`, `soft_evasion_risk`, `high_obedience`) name exactly the failure modes people discover about a model the hard way mid-project. The effort-level section goes further: a shared enum (`none`…`max`), per-domain `recommended_efforts`, and explicit notes on **inverse-scaling traps** where max or xhigh effort adds latency and over-engineering without quality gains — a formalisation of what everyone observes anecdotally about over-thinking reasoning models.

The benchmark coverage map (~160 canonical suites mapped to axes, harness-sensitive evals keyed separately by harness) shows real awareness that benchmark scores are conditional on the runner — the same concern [[Benchmark Exploitation]] and [[harnesseval — Harness vs Prompt for AI Code Review]] raise from the adversarial and empirical angles respectively.

---

## Key Quotes

> "Cutoffs calibrate daily against models released within the trailing 180 days. Older models stay scored on the same scale and naturally drop from S to A, B, or C as newer generations advance the frontier."

The rolling frontier is the page's best idea. Most capability rankings are snapshots that go stale silently; this builds decay into the scale itself. It also quietly concedes that "capability" is a comparative, not an absolute, quantity.

> "Cherry-picked vendor self-reports are excluded, and single-model or retired items age out automatically."

An explicit independence requirement for calibration data. Contrast with vendor model cards, where the benchmark selection is the marketing. This is the same instinct behind [[Goodhart's Law and AI Benchmarks]] — the numbers you choose determine the numbers you get.

> "Every qualitative card is validated by a model from a different vendor family and checked by SHA-256 digests."

Cross-family validation turns "don't grade your own homework" from a norm into a mechanism. Given that qualitative cards include traits like `sycophantic` and `hallucination_prone`, letting a vendor's own family grade them would be meaningless; this is the page's most concrete anti-conflict-of-interest design.

> "effort_notes highlights cost-quality sweet spots and inverse-scaling traps where max or xhigh adds latency or over-engineering without meaningful quality gains."

Formalising the observation that more thinking can make output worse. The `recommended_efforts` per-domain overrides (step up to high/xhigh on architecture or science_math, not everywhere) is practical guidance most capability pages never attempt.

> "Harness-sensitive evaluations are keyed separately by harness and variant to prevent cross-harness confounding."

A quiet but important admission: a benchmark score is a property of the model-*harness* pair, not the model. Most leaderboards still publish as if the harness were neutral.

## Key Themes

#concept **Relative, decaying capability tiers.** Capability as percentile-of-active-cohort with a built-in half-life, not an absolute score. Models "decay" without changing at all — which is the honest description of what happens in a fast-moving field.

#tool **Per-axis model selection.** Twenty axes instead of one leaderboard rank: the tool's implicit claim is that "which model should I use?" is ill-posed until you say for *what* — including for how it behaves (`stubborn`, `tends_to_overengineer`) and at what effort level.

#concept **Independence as an engineering requirement.** Independent benchmarks only, cross-family validation, provenance tags on every input, confidence markers on thin evidence — treating the epistemics of the ranking itself as something to be engineered, not assumed.

#pattern **Grading the grader.** Confidence statuses, thin-evidence and cross-synthesis markers, and digests on qualitative cards are quality control applied to the ranking system itself — an eval for the eval, in the spirit of [[LLM Evals]].

## Opinionated Take

This is the most methodologically serious capability-grading scheme in the wiki's collection, and its virtue is almost entirely in what it *refuses*: no vendor self-reports, no self-family validation, no raw score dumps, no pretending a single number summarises a model. The behavioural vocabularies are the part I'd most want exported everywhere — `lazy_edit`, `sweeping_rewrites`, and `soft_evasion_risk` describe real, recurring, model-specific failure modes that benchmarks consistently miss, and naming them in a closed vocabulary makes them comparable and auditable.

The honest caveats: the S-tier definition's "rolling 6-month active cohort" makes the whole scheme cohort-relative, so a thin cohort (say, a slow quarter) could flatter a mediocre model into S — the confidence markers partially acknowledge this. And the qualitative cards, however well cross-validated, are still LLM judgments of LLMs, which risks correlated blind spots across "different" validator families that share training lineage more than the family taxonomy admits. But the direction is right: capability reporting should be an auditable pipeline with provenance, not a press release. Against [[Model Routing Is Simple Until It Isn't]], this page supplies the per-axis capability signal that a router needs as *one input* — while the routing article's warning that serving conditions and cache economics dominate real cost is exactly the reminder that even a perfectly graded capability table isn't a deployment plan.

## Related Pages

- Strengthens [[Model Routing Is Simple Until It Isn't]]: per-axis tiers, cost/speed/verbosity bands, and effort sweet spots are exactly the structured inputs a routing system needs; the routing article's systems-level caveats are the necessary complement.
- Complicates [[Goodhart's Law and AI Benchmarks]]: Prime Radiant's independence requirements and benchmark aging-out are a serious mitigation attempt, though Goodhart pressure still applies to any number that becomes a target.
- Echoes [[Benchmark Exploitation]]'s "trust the methodology, not the number" — this page is essentially a published methodology, with harness-keyed evals anticipating the benchmark-fragility problem from the measurement side.
- Extends [[LLM Evals]]: an operational instance of eval discipline (error-taxonomy vocabularies, provenance, confidence markers) applied to grading models rather than grading agent outputs.

---
*Sources: [[raw/model-capabilities]], [[summary/model-capabilities]]*
*Last updated: 2026-12-10*
