# The Bitter Lesson Ate Your AI Factory (Zmievsa)

A combative essay arguing that Rich Sutton's Bitter Lesson now applies to AI coding workflows: any harness, factory, skill or guardrail you build on top of the current model is obsolete the moment the next model ships — and most practitioners keep using it for months anyway.

---

## What it argues

The Bitter Lesson, restated: whatever domain knowledge, harness, or workflow you integrate above an AI model, a larger smarter model will outshine it. The chess precedent — Deep Blue won with search, not with the human chess understanding researchers had spent years encoding — replayed on software engineering.

The essay's sharpest observation is about *timing*: workflows become popular, or stay popular, **after** they've stopped helping frontier models. The gap between a workflow's introduction and its death keeps shrinking. The author's chronology:

- **o1** killed few-shot and chain-of-thought prompting (reasoning made them unnecessary)
- **Sonnet 3.5** birthed vibe coding; **3.7** killed hand-crafted prompts
- **Opus 4** made agentic coding viable for weekend projects; **Opus 4.5** for real work — 70–80% of code written by the model, finishing off tab-complete and "compact your codebase into one prompt" tools
- **GPT-5.4** tracked long-running task lists without plan mode, spec-driven development, or a Ralph loop — all three unnecessary
- **Fable 5** made good decisions unaided, lowering the need for guardrails, but was too expensive as a driver — spawning the "reviewer" workflow (cheap model works, Fable decides)
- **GPT-5.6 Sol** plus OpenAI's computer use made MCPs optional for most sites
- **Opus 5.5** fixed Claude's prose and matched Fable's judgment at a fraction of the cost — killing the reviewer workflow and, finally, the factories

Evidence marshalled: Dan Luu's Zstd benchmark where "no additional instructions" beat all 26 testing-instruction sets and the popular testing skills; Kun Chen's finding that TDD makes agents worse; DeepSWE runs where near-bare mini-swe-agent matched Claude Code and Codex CLI.

The scope caveat is honest: this is a frontier-model argument. In the local/Qwen-27b world, the workflows are still valid.

## Key quotes

> "no matter what 'domain knowledge', 'harness', or 'workflow' you try to integrate above your AI model, it will be outshone by just a larger, smarter model."

The Sutton transplant, done without hedging. It's the strongest form of the claim — not "some scaffolding is waste" but *all* of it, categorically.

> "These days a naive and concise prompt into Claude Code with Opus 5.5 will perform significantly better than every AI factory because factories needlessly constrain Opus."

The essay's practical thesis in one sentence. The argument for *why* is good: written rules cannot foresee every situation and invariant, so constraints subtract from a model that could have made the right call on its own.

> "I advise all readers to instead focus on the short articles the labs publish when they release new models."

Reading advice as epistemology: the half-life of AI workflow knowledge is now shorter than the publication cycle of books and courses about it.

## Key themes

#concept #pattern #comparison

## The take — opinionated

This is the most aggressive statement of a position the wiki has been circling from the other side. Where [[Software Factories and the Five Horsemen (Steve Yegge)]] and the factory literature treat harnesses as compounding infrastructure, this essay treats them as decaying assets — and the decay curve it draws is the uncomfortable mirror image of the factory builders' compounding curve. Both can't be fully right.

The evidence selection is the weak point. Dan Luu's benchmark and the TDD measurement are real strikes against *specific prescriptive workflows*, but the essay generalises from "instructions can hurt on a benchmark task" to "factories are categorically dead." What the factory side actually claims is not that constraints improve per-run model performance but that they encode organisational invariants, review gates, and compliance — things a smarter model can't decide for you because they aren't the model's preferences to express. [[Harness Engineering is not Enough]] makes exactly this point from the pro-harness side; the two essays agree on the mechanism (constraints can cost capability) and disagree on whether that's the whole ledger.

Where the essay is genuinely strong: the timing observation. Workflows marketed as modern are frequently optimisations for a model generation that has already shipped past. And the honest scope cut — frontier only, explicitly conceding the Qwen world — is more epistemic care than most polemics manage.

The unresolved tension: the author concedes "you still want customization about your flow," which is... a harness. The essay's real claim is not that scaffolding is dead but that its half-life is now shorter than the effort of building it — which is a claim about *economics of attention*, not about the bitter lesson proper.

## Relations

- Complicates [[Software Factories and the Five Horsemen (Steve Yegge)]]: Yegge's factory thesis assumes harnesses compound; this essay draws the decay curve that says they depreciate.
- Directly contradicts the prescriptive end of [[TDD Inside the Agent Loop — Theater or Actual Value?]] — and cites the same Kun Chen measurement tradition — strengthening its conclusion that TDD's benefits were human psychology, not model performance.
- Nuances [[Harness Engineering is not Enough]]: Horthy's objection (RL can't reward maintainability) is the strongest counter to this essay's categorical claim, and the essay never answers it.
- Sharpens the framing in [[Deterministic When Possible, Probabilistic When Necessary, Human When Cheaper]]: Codemanship's tiered rule assumed agents occupy a stable middle tier; this essay argues the tier keeps collapsing upward into the model itself.

---
*Sources: [[raw/the-bitter-lesson-ate-your-ai-factory]], [[summary/the-bitter-lesson-ate-your-ai-factory]]*
*Last updated: 2026-12-03*
