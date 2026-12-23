# Letting Models Manage Their Own Context (NOOA)

NVIDIA's empirical study of **model-driven context management**: give the model a context API (`collapse` a range of history into a summary, retrieve archived events) instead of having the harness auto-compact at 80% of the window, and measure what happens across four frontier models and two benchmarks at 8K–512K budgets. The headline: it can work well — GPT-6.1 nearly triples its score at 32K on OfficeQA Pro v2 — but the benefit is wildly model-dependent, and "context anxiety" (compacting too early) is a real failure mode. A serving-side result rounds it out: suffix KV-cache reuse in SGLang makes context edits 4–15% cheaper in prefill compute.

Tags: #concept #tool #research

---

## What the paper actually does

Two strategies, same harness (NOOA), same tasks:

- **Harness-driven**: the default everywhere today. At 80% of budget the harness summarizes, keeping the initial instructions and the last 10 events. The model only writes the summary text.
- **Model-driven**: the model gets the context API, a live usage indicator, an instruction to consider compacting at 85%, and a context-pressure warning near the limit. Archived events stay retrievable by tag.

Benchmarks: OfficeQA Pro v2 (90 questions over a federal-spending document corpus — context fills fast) and MLE-bench Lite (22 Kaggle competitions — tasks need far less context, so the effect is small and confined to the tightest budgets). Models: GPT-6.1 Sol, Kimi K3, DeepSeek V4 Pro, Claude Opus 5.5.

## Key quotes

> "The harness' heuristic policy decides when compaction happens and which parts of the history it covers, while the model only generates the summary."

The cleanest statement of the status quo. Harness-driven compaction is a policy the model never chose, applied on a schedule it doesn't control — and the paper's whole contribution is measuring what changes when the model owns that policy.

> "GPT-6.1 Sol shows the clearest benefit, improving accuracy by nearly [3×] over harness-driven context management at a 32K context budget."

The strongest single result, and it's concentrated exactly where the theory says it should be: tight budgets, where the agent must manage its history repeatedly to make progress. At large budgets the strategies converge, which is itself informative — most of today's "context problem" talk is really a *pressure* problem, not a length problem.

> "Opus rarely reaches for it: it edits its context in only 4% of tasks."

The damper on the hype. Same API, same instructions, and one frontier model essentially ignores the capability. The paper's response to under-use when the pressure warning arrives is telling: Opus mostly *wraps up and returns an answer* rather than compacting and continuing. Giving a model a tool is not the same as training it to want the tool.

> "Many models are trained to keep their context short. Kimi K3, for example, is trained with RL penalties for overly long rollouts, which may teach it to economize on tokens even when space remains."

The "context anxiety" section is the most original part. Remove the 85% instruction and Kimi's median first compaction drops from 84% to 29% of budget; Opus's from never to 16%. Training incentives leak through as pathologies the harness then has to patch with instructions. This is a great example of how RL reward shaping shows up as behavioral tics in agent settings, not just in chat.

> "The same budget does not mean the same use of it."

At 32K, Kimi's model-driven variant processes 41% fewer cumulative input tokens (36M vs 62M) and scores slightly *higher*. Equal-or-better accuracy on fewer tokens is the actual prize — and it's exactly the condition under which the serving-side result matters.

> "A shorter context isn't automatically cheaper. It also depends on how much the engine has to recompute after each edit."

The infrastructure insight the paper is arguably really about. Prefix caching dies at the first edit; everything after the edit gets re-prefilled even if unchanged. Suffix KV reuse (reusing cached states for text *after* the edit point) recovers 4–15% of prefill compute in SGLang, with savings largest on OfficeQA Pro where ~60% of the prompt survives an edit untouched.

## What's strong, what's thin

**Strong:** the design of the study — same harness, same API, budgets swept, behavior traced (who reads the docs before compacting, who re-retrieves archived content). The model-behavior taxonomy (wrap up / compact straight away / read docs first / inspect history first) is genuinely new empirical texture, not another benchmark leaderboard. And the honesty of the Limitations section is above average: they name their own conjecture about GPT's training as a conjecture.

**Thin:** the benchmarks are tiny (90 questions, 22 competitions — they admit small differences may not be significant), context pressure is *simulated* by shrinking the budget rather than running genuinely long tasks, and the serving experiment uses one open model (Qwen3.6-27B) in one engine, measuring prefill compute rather than latency or cost. The GPT-explains-itself story ("maybe OpenAI trained for this") is unfalsifiable as presented. Most importantly, the harness baseline is one fixed, fairly crude heuristic (80% threshold, keep last 10 events) — a well-tuned harness-driven policy might close much of the gap, and the paper can't say.

## The take

This paper is best read as a **hypothesis document for the next harness generation**, not as a settled result. Its real claim is architectural: when the model shapes its own context, the harness and the inference engine stop being separate layers and become co-design partners — model decides what to keep, engine makes the edit cheap. That framing is right and likely durable, even if the specific numbers don't survive contact with bigger benchmarks.

The uncomfortable implication for the harness crowd: if model-driven context wins, a chunk of what harness authors currently own (compaction heuristics, threshold tuning) migrates into model training, and harnesses shrink toward exposing good APIs plus pressure signals. NOOA's minimal API — collapse and retrieve-by-tag — is a plausible sketch of what that residual surface looks like.

## Related pages

- Strengthens [[Agentic Context Management]]: both treat compaction as the central primitive, but where the Maximem paper argues for *validated* compaction policies designed by the platform, this paper shows the model itself can own the policy — and that some models do it better than any fixed heuristic, at tight budgets.
- Complicates [[Context Rot]]: the rot framing says context degrades as it accumulates; here the cure isn't better retrieval but handing the delete key to the model — with the twist that a model can *over*-delete (context anxiety), so autonomy introduces a new failure mode the rot framing doesn't anticipate.
- Extends [[KV Cache Locality]]: that page covers the routing half of serving economics (put requests where the cache is); this paper covers the editing half (make cache survive context edits), and together they argue serving efficiency is now an agent-architecture concern, not just an infra one.
- Nuances [[Context Is Not Learning]]: if models can be trained to manage their own working memory through an API, the line between "what the model knows" and "what the harness holds for it" gets blurrier than that page's clean separation assumes.

---
*Sources: [[raw/2611-34147v1]], [[summary/2611-34147v1]]*
*Last updated: 2026-12-24*
