# Engineering Review Lenses

An entry from the lsgrep engineering-playbooks repo: a review methodology built from ~70 named "lenses," each defined as a core question, what it catches, a cheap probe, false positives and a decision rule — plus review modes, an evidence grading scheme, and a severity scale rewritten for a world where agents generate code at near-zero cost.

---

## What it argues

Review fails when it is a vibe-check against a checklist of smells. The playbook replaces that with a decision procedure: **bound the review** (what decision, what changed behavior, which callers), **write the invariant** (what must hold, for whom, by when), **pick one or two lenses** aimed at the riskiest assumption, **run the cheapest discriminating probe**, **check both directions** (does the probe catch a known failure? does the suspect failure vanish when a guard is present?), then **decide and stop**.

Every lens has a falsifiable shape. Chesterton's Fence comes with a probe ("recreate the motivating failure with the line removed in isolation") and an explicit false-positive ("a feature flag cannot restore deleted data"). The Debian/OpenSSL example — a Valgrind-warning fix that left `ssh-keygen` with only 32,767 possible keys for 20 months — is exactly the failure the lens exists to catch. This is review as hypothesis-testing, not review as taste enforcement.

Three structural choices make it more than a catalogue:

- **Evidence grades.** *Measured* (you ran it, include the command), *Traced* (specific lines, reachable path), *Suspected* (name the check that would settle it). "A clean review can be short" is stated as a virtue — no-finding reviews must still state scope and untested paths.
- **Ordered gates.** Gate 1 asks *should this exist and is it as compact as the contract allows?* Gate 2 asks *can it lose data or leak authority?* Throughput tuning is Gate 4, deliberately last: "Never spend review budget tuning retries, concurrency or caching inside generated scaffolding that should be deleted or collapsed first."
- **An Agent mode.** Model, tools and operator get their own review row, with Independent Judge and *Ironies of Automation* as starting lenses, and "a representative success, a known failure, and evidence that checks or handoffs catch it" as the evidence to finish.

## Key passages

> Severity reflects an agent-generated world. Agents produce code at near-zero cost, while human comprehension, context windows and production recovery remain finite—and agents copy whatever bloat already sits in the repository. Do not rate unnecessary wrappers, speculative flags or tangled abstractions as low-priority cleanup just because rewriting used to take human typing time.

This is the playbook's most consequential move. The old severity calculus priced bloat by the typing cost of fixing it; under agent generation that price goes to zero, so the only thing left to price is comprehension and recovery load — which is finite. The result: 400 generated lines of wrappers for a 30-line job is **P1 even in private modules**, and the same bloat frozen into a public API, stored schema or wire format is **P0** ("permanent one-way lock-in of accidental complexity"). Reviewers reading agent PRs with pre-agent severity instincts are systematically under-scoring the dominant failure mode of the era.

> A migration starts successfully on an empty database. Does it still start on a customer's oldest supported database, and can they read yesterday's work? Start with the promise that matters to the user.

The opening line sets the method: review starts from the user-facing promise, not from the diff. Most of the catalogue's hardest-hitting lenses are about promises nobody wrote down — [[Hyrum's Law]] ("what do callers rely on that we never promised?"), the mixed-version window (Knight Capital's dead flag, $460M), data-as-deploy (CrowdStrike, Google Cloud, Cloudflare all burned by config reaching machines without code-change staging).

> Use a counterargument or the false positive in the entry to challenge your explanation. A probe that misses its control leaves the question open.

The falsification discipline is what separates this from a checklist. Every lens ships its own strongest counterargument, so a reviewer cannot pattern-match a finding without also pattern-matching its refutation.

## Themes

#concept #pattern #tool

- **Review as probe, not opinion.** Findings must carry evidence grades and reproducible commands; suspected findings must name the settling check.
- **Compactness as a gate, not a preference.** "Proportional Weight" and "Delete-First" sit in Gate 1 with P0–P1 stakes — an explicit rejection of the "bloat is P3 cleanup" norm.
- **Agent-era recalibration.** The severity table and the Agent review mode treat agent output as the normal case, with comprehension cost as the binding constraint.

## Opinionated take

This is the most rigorous artifact in the wiki's review cluster — and the riskiest to actually use. Its strength is that every step is falsifiable: a lens without a probe, a false positive and a decision rule wouldn't make it into this document, and the evidence grades ("suspected" must name the settling check) prevent the classic review-pathology of confident hand-waving. It also correctly identifies that the interesting review questions have shifted: in an agent-generated world, *should this exist* outranks *is this correct*, because correctness of something that shouldn't exist is worthless.

The risk is epistemological honesty as a burden: the method demands probes, controls, counterarguments and named missing evidence, which is exactly the discipline agents-flavored review tooling tends to skip. Used by a strong reviewer it's a force multiplier; handed to a junior (or to an agent as a rubric) it can degrade into elaborate-seeming "Suspected" entries — the format survives, the falsification doesn't. The playbook half-knows this: the Agent mode's evidence bar ("a representative success, a known failure, and evidence that checks or handoffs catch it") is really a demand that agent review be evaluated like the agent's own output. That recursion — reviewing the reviewer — is where this should compile into practice: a lens catalogue is only as good as the probes that prove its probes work.

It also quietly assumes an org that will tolerate P1 bloat findings on private modules. That's a fight with the rest of the review culture, and the playbook doesn't address the politics at all.

## Relations

This source strengthens [[The End of Code Review]]'s claim that review is being restructured rather than merely accelerated — but complicates its implied obituary: here is a full pre-agent review methodology explicitly rebuilt *for* agent output, suggesting review survives as probe-driven invariant checking even where line-by-line reading dies. It nuances [[Slop into Gold (Lauren Tan)]]: Tan's "turn every agent correction into a lint rule" is one concrete instance of this playbook's Gate-1 compactness pressure, but the playbook prices bloat in comprehension cost rather than in slop volume. It deepens [[Ironies of Automation (Bainbridge 1983)]] by making Bainbridge's monitor-trap a review gate — the Agent mode requires evidence that checks or handoffs actually catch known failures, which is the operational answer to her impossible monitoring task. And it complements [[Ways of Checking]] with a formal evidence-grading vocabulary (Measured / Traced / Suspected) that most checking taxonomies lack.

---
*Sources: [[raw/engineering-review-lenses-md]], [[summary/engineering-review-lenses-md]]*
*Last updated: 2026-12-29*
