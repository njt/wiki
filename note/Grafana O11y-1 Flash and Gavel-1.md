# Grafana O11y-1 Flash and Gavel-1

Grafana Labs' December 2026 press release introduces two specialised model families: O11y-1 Flash, an Apache-2.0 fine-tune of Qwen3.8-27B that does observability work (dashboards, queries, incident investigation) on your own infrastructure, and Gavel-1, a family of decision models that reads agent conversations and grades whether the agent actually did the job. Together they are a statement about who should own the AI inside observability — and about judging agents at machine scale.

---

The pitch is neatly symmetric: "one brings AI to observability, and the other brings observability to AI." O11y-1 Flash was trained on 11,976 assistant turns pulled from *complete working agent sessions* — Grafana Assistant run through internal evaluation tasks with synthetic data — which is a much better training recipe than decontextualised Q&A pairs: the model learns the whole loop of finding data sources, writing queries, and building dashboards the way a real agent does it. It beats the best stock Qwen3.8-27B on the public o11y-bench (81.3% vs 64.1%, all-three-attempts scoring), and because both the benchmark and the weights are open, Grafana explicitly invites you to check the comparison yourself.

Gavel-1 is the more interesting half for agent builders. Its premise is that "AI agents can fail quietly" — running, answering fast, and wrong, with no error to trip on and no team able to read every conversation. So it grades every session as failed / partly succeeded / passed, sets a configurable confidence threshold before a human gets involved, and replaces "judge each session with a commercial model" — which is expensive and leaks every conversation to a third party — with small open-weight judges (Flash and Nano tiers run locally; the big one is a private-preview cloud model fine-tuned from Decider 1.3). Internal JudgeBench numbers: 88 vs 66 on a 100-point scale over the previous decision model, at ~¼ the cost and 4× the speed.

## Key quotes

> "You should decide how your observability runs, and the AI behind it is part of that decision… That takes real investment in building models, not just buying access to someone else's." — Mat Ryer, Grafana Labs

The quotable part is the strategy, not the sentiment: a platform company arguing that shipping *open weights* is how you let customers own the AI, while the managed-cloud tier keeps the commercial loop intact.

> "We started with a practical question: if we taught a smaller open weight model the work our observability agents actually do, how much more useful could it be to the agents teams already run?" — Sean Porter, Grafana Labs

This is the vertical-fine-tune thesis in one sentence: domain knowledge as weights rather than as a system prompt or a pile of skills.

> "AI agents can fail quietly. An agent can be running, answering quickly and still get the answer wrong, with no error to warn anyone, and no team can read every conversation to find out."

The crispest articulation in the release of why judge models exist at all: failure in agentic systems is an evaluation problem, not an exception-handling problem.

## Themes

#concept — vertical fine-tuning: a 27B open model taught one job beats the same base at general work
#tool — O11y-1 Flash + the Grafana MCP server as a self-hosted observability agent stack
#pattern — machine-scale judging of agent conversations, with humans routed only the uncertain cases
#concept — "observability for AI": agent sessions as telemetry worth monitoring like any other system

## Take

Press releases inflate, so hold the numbers loosely — o11y-bench is Grafana's own benchmark and JudgeBench is internal. But the *shape* of this release is a genuine datapoint in three arguments this wiki tracks. First, it is the strongest evidence yet that the specialised-open-weight model is a product category, not a hobby: an incumbent observability vendor fine-tuning Qwen3.8-27B on its own agent traces, shipping BF16/FP8 under Apache 2.0, and using Fireworks for the data generation. Second, Gavel-1 extends the decision-model wave (Microsoft-Decision-1, Clef-2, Decider) into agent-judging specifically, and the design — grade everything, page humans only on uncertainty — is exactly how you keep review throughput from being the bottleneck. Third, the framing that sensitive telemetry shouldn't go to a third-party model API is the enterprise-shaped reason local inference wins, which pure token-economics arguments keep underweighting. The honest caveats: "all three attempts correct" is a strict but self-chosen metric, and a judge trained by the same vendor that built the agents being judged has an obvious conflict of interest it does not discuss.

## Related

- [[Qwen3.8 27B Hardware Tests]] — establishes what running this exact base model locally costs in VRAM and tokens-per-second; O11y-1 Flash inherits that deployment envelope, so the hardware calculus there tells you who can actually self-host it.
- [[When Smaller Models Win]] — the general argument that fine-tuned small models beat frontier generalists on narrow tasks; this release is a vendor-grade, benchmark-backed confirmation of it.
- [[Microsoft-Decision-1 and the Foundry Decision Play]] — the decision-model category Gavel-1 joins; Grafana's twist is pointing the judge at agent conversations rather than generic classification, and open-weighting most of the family.
- [[Your Coding Agent Needs Observability Too]] — argued agent sessions need telemetry before vendors shipped the model for judging them; Gavel-1 is the productisation of that idea.

---
*Sources: [[raw/grafana-labs-introduces-specialized-open-weight-and-decision-models]], [[summary/grafana-labs-introduces-specialized-open-weight-and-decision-models]]*
*Last updated: 2026-12-14*
