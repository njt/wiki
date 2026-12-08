# Freehand Paper — The Crutch-to-Cage Result (arXiv 2612.02442)

The arXiv paper behind [[FreeHand — The Bitter Lesson Comes to Agent Harnesses]]: Microsoft Research applies the Bitter Lesson to agent harnesses and backs it with a 191-round evaluation. The claim is that every preset a harness fixes in advance — workflow rules, tool suites, command timeouts, threshold compaction — is a decision made before the model has seen the task, and for frontier models those decisions now cost more than they save.

---

## The argument in one line

> "For frontier models, the decisions a harness fixes in advance—how to approach a task, how to act, and what to remember—cost more than they save; leaving these decisions to the model improves both performance and cost."

The framing is a payoff analysis, not ideology: a preset pays off as long as the errors it prevents outweigh the correct adjustments it blocks. Since the preset is fixed before the task but the model decides *with* the task's own evidence, that balance must flip at some capability level. The paper's contribution is showing the flip is already here.

## The three axes

The nine-harness audit reduces harness machinery to three intervention axes, all fixed pre-task:

- **A1 strategy** — prescriptive prompts. Gemini CLI prescribes a "Research Strategy Execution lifecycle"; Codex codifies rg-first search and batching; even Pi dictates read-vs-cat. Static prefixes run 1.2K–15.1K tokens (Freehand: 0.35K).
- **A2 execution** — 4 to 34 specialised tools plus fixed timeouts. The timeout example is the paper's best: a 30-second cutoff turns one wait into 334 polling calls on a Terminal-Bench 4 task, at >10× the cost of an agent that sets its own timeout.
- **A3 memory** — append-only history with threshold auto-compaction at 80–90% of window; the model gets no say in what to forget.

## The harness

Freehand keeps the ReAct loop and three things:

> "*give the model a shell, its own memory, and a meter—and let it decide everything else.*"

- One `bash(command, timeout_s?)` tool, timeouts up to 24 hours.
- `transcript.json` — the conversation in the provider's native schema, editable via bash. Because the format is native, the model base64-inserts screenshots as real image blocks, getting vision without a vision tool.
- A per-turn status footer (context tokens, cost, elapsed time) that reports but never advises.

The host keeps only *boundaries*: permissions, sandboxing, budgets — what the agent may do, not how.

## Results

Across 11 settings on five benchmarks and three frontier families: +5.1 pp over first-party harnesses (Codex, Claude Code, Gemini CLI) in all 11 of 11 settings, at 49% lower cost, and fastest on average. Ablations are the most valuable part:

- **Swapping Codex's prompt+tools into the Freehand loop** drops accuracy 2.5–3.8 pp and raises cost 53–68%. The prescriptions themselves are the problem, not the runner.
- **Removing context self-management** leaves accuracy statistically unchanged but costs 7–19% more — so memory autonomy is a cost lever, capability comes from strategy/execution freedom.
- **mini-swe-agent** shows minimalism isn't the point: bash-only but with a fixed 30s timeout and a six-step checklist, it trails Freehand by 3.5 pp at 35% higher cost. Simplicity without returning control is just a smaller cage.

The **crutch-to-cage reversal** is tested directly with a difference-in-differences on 63 shared Terminal-Bench 4 tasks: first-party harnesses lead on GPT-6 Sol (+5.7) and Sonnet 5.5 (+6.7) but trail on the frontier tiers — pooled reversal +11.0 pp, statistically confirmed. The *same* DeepSeek Harness that helps DeepSeek V4.1 Flash by 5.1 pp loses by ~6 pp to Freehand on frontier models.

Case studies add texture worth quoting: heavy prompts cause **false refusals** (swapping only Codex's system prompt into Freehand turns a benign protein-docking task into 10/10 Turn-1 refusals, despite zero biosecurity clauses) and **user dependency** (Codex halts on an HTTP 403 and asks for the PDF; Freehand pivots to SEC filings). Meanwhile OpenCode's dedicated `read` tool loads a whole 78-page PDF into context — 9.09M tokens, $13.09 — where Freehand's pdftotext+grep does the same job for $2.66.

## Take

This is the strongest evidence yet in the harness-design debate, and the honest part is the interaction effect: the paper doesn't claim harnesses never help, it claims the crossover has been crossed for frontier models and gives a statistical test for where. Three caveats. First, all three frontier models are post-trained on first-party tool schemas, which biases the field toward the incumbents — the authors admit training with a shell+meter from the start might widen the gap, which cuts the other way too. Second, benchmarks with official verifiers reward exactly the short-horizon, self-checkable work where autonomy shines; production work with unclear "done" may keep presets valuable longer. Third, the safety story is delegated entirely to the container — fine for evals, thin as a product story. But the qualitative findings (false refusals from prompt weight, polling death spirals from fixed timeouts) will be recognised by anyone who has watched a frontier model flail inside a harness built for its dumber ancestors. The design implication is uncomfortable for harness vendors: your feature list is a liability, not an asset, at the top of the market.

This source strengthens [[FreeHand — The Bitter Lesson Comes to Agent Harnesses]] with the paper's full statistical apparatus — the DiD crutch-to-cage test, the ablations isolating prompt+tools as the capability driver, and the false-refusal mechanism — which the repo note could only infer. It nuances [[The Bitter Lesson Ate Your AI Factory (Zmievsa)]] by replacing that polemic's model-by-model death chronology with a measured crossover and the caveat that presets genuinely still help below the frontier. It complicates [[What I learned building an opinionated and minimal coding agent]]: Pi's minimalism is half-measure by this evidence — its four file tools and threshold compaction cost it ~5 pp and 28% cost versus Freehand. And it gives empirical teeth to [[Give Your Model a Computer, Not a Toolbox (Philipp Schmid)]], independently arriving at bash-only from eval data and now confirming it at harness scale.

#concept #pattern #tool #harness

---
*Sources: [[raw/2612-02442v1]], [[summary/2612-02442v1]]*
*Last updated: 2026-12-08*
