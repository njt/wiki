# How I Use Claude Code Today (Cherny)

Boris Cherny — who created Claude Code — posts his December 2026 self-audit of how he uses his own tool: Projects with subagent orchestration over terminal tabs, cloud over local, auto mode over clicking yes, scheduled routines for maintenance, MCPs and principle docs for context, AI-run review at Anthropic, and a closing plea to ask for things that seem too hard. It is the most up-to-date installment in the wiki's running series of the creator's own workflow reports.

---

## The twelve tips, compressed

1. **95% in Projects, 5% in Tag.** Big delegated tasks; Claude orchestrates subagents and "bubbles up to me when it needs help." The old multi-tab, multi-checkout dance "fragments your attention."
2. **Everything in the cloud.** Local sessions survive only for local-only chores (slow wifi, disk cleanup).
3. **Auto mode for everything.** A second Claude judges tool-call permissions; `/permissions` teaches it when it over-blocks.
4. **Give Claude a way to check its work.** A `verify` skill, the iOS simulator, the Chrome extension, a Docker container. "The one tip that is still as relevant today as it was a year ago."
5. **Routines.** Weekly scheduled maintenance: dead code, fuzzing, flaky tests, CI speed, bundle size, docs.
6. **Brief like a coworker, not a compiler.** "Bad prompt: audit every unit test… Good prompt: fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly."
7. **Give Claude your tools and MCPs.** GitHub, Datadog, Slack, BigQuery, Google Docs — "it sees the same context I do."
8. **Document product, design, and threat models in the repo.** `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`. Threat models especially, "since without them, Claude can assume the worst and be overly conservative."
9. **Automate review, stewarding, approvals.** At Anthropic most are done by Claude — and "somewhat surprisingly, it also improves reliability and quality."
10. **Optimize all the things,** with measurable targets ("90th percentile ci time <5 mins, keep tuning it weekly").
11. **Explanatory videos and artifacts** for new codebases — "like pairing with someone on a whiteboard."
12. **Ask for things you think are too hard.** "If Claude can't do it yet, just try again in a month or two."

## Key quotes

> Those of us used to working like that know it can become tedious: it fragments your attention, and you spend all your time switching between tabs rather than doing the work.

Cherny on his own formerly celebrated setup. The 2024-era advice he popularised — many parallel local sessions — is now, in the creator's own mouth, the thing to grow out of. That is a striking self-reversal, and it matters more than any tip: the meta-lesson is that workflows have a shelf life measured in model generations.

> About six months ago I switched all my work to running in the cloud and haven't looked back… Claude could run for hours, days, and weeks unattended without me having to babysit it.

"Days and weeks" is doing a lot of work in that sentence. This is the strongest first-person data point in the wiki that the unattended long-run is now routine practice rather than a factory experiment — and it aligns the creator's habit with the cloud-factory arguments of [[Cloud Software Factories]] and [[Tokens per Merged PR — Measuring Agent Fleet Efficiency]].

> It might be the one tip that is still as relevant today as it was a year ago.

Of twelve tips, exactly one survives from the previous iteration: verification. Everything else — prompting style, hosting, interface, even the ambition level — got rebuilt around new model capability. Verification is the invariants; everything else is scaffolding.

> Threat models are especially useful, since without them, Claude can assume the worst and be overly conservative.

An under-discussed failure mode: not that agents are insecure, but that undocumented security intent makes them *uselessly* defensive. [[SECURITY.md]]-style steering is cheap; this is the best one-line argument for writing it.

> The kind of work you can ask Opus 5.6 for looks nothing like the small tasks that Opus 4 could do… if Claude can't do it yet, just try again in a month or two.

Tip 12 is really a claim about depreciation: your prompting habits are calibrated to an old model, and the correct move is to periodically re-test the ceiling on purpose.

## Themes

- #pattern — delegation up the stack: Projects and subagents replace terminal-tab juggling; the human moves from unblocking sessions to receiving escalations.
- #pattern — verification as the durable habit; everything else rotates.
- #tool — the Claude Code feature surface as of late 2026: Projects, Tag, auto mode, routines, `/code-review`, MCP defaults.
- #person — Boris Cherny, writing from inside Anthropic about Anthropic's own practice (AI-run review and stewarding at scale).

## Analysis

The thread's real value is as a **diff against itself**. The previous instalment (captured in [[How Boris Uses Claude Code]]) had five parallel terminal sessions, CLAUDE.md as team memory, and verification at "2-3x quality." This one keeps verification verbatim and replaces almost everything else: local → cloud, many tabs → Projects, prescriptive prompts → coworker briefs, interactive → auto mode and routines. When the tool's creator changes his own habits this fast, the practical conclusion is not "copy this setup" but "budget for rewriting your setup twice a year."

It is also worth noting what the thread is: a product walkthrough by the person who built the product, published the day before Christmas. Every claim is favourable to the shipped feature set — auto mode is "free," reviews are "more thorough than a person's," Tag is right there in Slack. There are no failure modes, no costs, no counter-cases; colleagues who "still prefer" the CLI are mentioned only to be outvoted. Read it as a well-informed feature tour with unusually good provenance, not as an evaluation. The strongest independent corroboration in the wiki is structural: the cloud-routine-review stack he describes is the same shape the factory literature arrived at from the outside — [[Cloud Software Factories]], [[Continuous AI]], [[Orchestrating AI Code Review at Scale]].

Tip 12 ("ask for too much") is the one that carries actual risk. It is correct as stated — model ceilings move fast and stale calibration is a real tax — but it flattens the verification dependency from tip 4. "Have it monitor your feedback queue and fix and verify each bug" is only safe in a world with cheap, unfakeable verification; elsewhere it is a recipe for confident wrongness at higher ambition. The honest pairing is: raise ambition at the rate your verification can absorb.

## Related pages

- [[How Boris Uses Claude Code]] — the previous instalment of the same series; this thread is its December 2026 revision, and the delta between them (tabs → Projects, local → cloud, prescriptive → coworker prompts) is itself the most interesting artifact.
- [[We Are Entering the Software Singularity (Cherny)]] — Cherny's longer essay; the "bubbles up when it needs help" working mode here is the singularity thesis's articulation bottleneck lived at desk scale.
- [[Agentic Verification]] — Osmani's verification-first thesis; Cherny's tip 4 is the practitioner's restatement, and the `verify`-skill mechanism is the concrete implementation Osmani's essay lacks.
- [[Claude Code Mastery]] — the mid-2026 ecosystem tour drawing on Cherny's earlier material; this thread is the fresher primary source for the same ground.

---
*Sources: [[raw/2135821781680509089]], [[summary/2135821781680509089]]*
*Last updated: 2026-12-25*
