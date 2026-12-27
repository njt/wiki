# Poteto's Repo Instruction Audit Prompt

Lauren Tan's one-tweet playbook for treating agent-facing markdown as a liability until proven otherwise: classify every instruction as code-restatement, mechanically-enforceable, or irreducible judgment; convert the enforceable into lints and tests; then run a pre-registered, blinded ablation eval to prove what text earns its context window — and delete everything that fails.

---

## What it is

Not an essay — a runnable prompt. Tan compresses a whole methodology into four numbered steps an agent can execute against a real repo. The key move is the classification taxonomy in step 1:

> "Restates code or types (delete) — Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose) — Irreducible judgment call (candidate to keep, only if concise)"

That middle category is the engine of the whole thing. Any rule an agent could follow from prose can usually be enforced by a machine instead, and enforcement is strictly better: it fires on every change, costs no context, and can't be forgotten.

The second key move is step 3, which is a real experimental protocol, not vibes:

> "Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points). Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test."

Three conditions (full instructions, domain-only, minimal root with zero skills), blinded grading by a separate judge model, transcript audits to catch text that was loaded but never opened, and a pre-registered decision rule so the pruning isn't post-hoc rationalisation. This is A/B testing for system prompts — rare enough to be notable.

And the closing line is the thesis:

> "Turn any recurring failure modes into tests or lints, not new prose."

## Themes

#concept #pattern #tool

- **Prose is a debt, not an asset.** Every byte of agent-facing text is a claim on the context window that must justify itself empirically.
- **Mechanism over policy.** Convert instructions into the cheapest deterministic thing that enforces them — linter, type, test, typed API.
- **Eval discipline.** Pre-registration, replicates, blinded grading, and transcript audits import experimental hygiene into prompt maintenance.
- **Leak audit.** "Verify which files were actually opened vs just sitting in the system prompt" — a subtle point: much "helpful" context is dead weight the agent never consults.

## Take

This is the most operationally concrete version of an argument Tan made at length in her "Slop into Gold" talk — deterministic checks at the base, "turn every agent correction into a lint rule." The tweet is that philosophy packaged as something you can paste. What elevates it beyond the usual "delete your CLAUDE.md" hot-take is the ablation protocol: it refuses to let you keep prose on aesthetic grounds ("the domain knowledge feels important") and demands a median-over-replicates comparison instead. That's honest, and it's also expensive — most teams will run step 1–2 and skip the eval. The likely failure mode is that the eval is the whole point: without it you're pruning by intuition, which is how the prose got there in the first place.

A tension worth naming: "irreducible judgment call (candidate to keep, only if concise)" quietly concedes that taste can't be linted — which is exactly where the residual human work lives.

## Related

- [[Slop into Gold (Lauren Tan)]] — the same author's full-length talk; this prompt is its distilled, executable form, and strengthens that page's "every correction becomes a lint rule" claim with an actual audit protocol.
- [[Prompt Debt]] — this prompt is a concrete remediation procedure for the debt that page describes: inventory, classify, convert, ablate, delete.
- [[Minority Report (Instruction Audit Skill)]] — same job (auditing instructions), different mechanism; this source adds the empirical eval step that a pure audit skill lacks.
- [[Redliner — Auditing Agent Instructions]] — tooling for the inventory phase of this workflow; complicates it by showing audits can be continuous rather than one-shot.

---
*Sources: [[raw/2128595523787431957]], [[summary/2128595523787431957]]*
*Last updated: 2026-12-27*
