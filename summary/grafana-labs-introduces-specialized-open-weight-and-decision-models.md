---
url: https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/
title: "Grafana Labs Introduces Specialized Open Weight and Decision Models for Observability"
author: Grafana Labs (press release)
date_fetched: 2026-12-14
date_published: 2026-12-10
topics:
  - local-and-open-source-inference
  - guardrails-and-feedback-loops
---

Grafana Labs announced two specialized model families on 2026-12-10. **Grafana O11y-1 Flash** is an open-weight (Apache 2.0), purpose-built observability model — a fine-tune of Qwen3.8-27B on 11,976 assistant turns harvested from complete Grafana Assistant agent sessions — that builds dashboards, writes queries and investigates incidents, running on the team's own infrastructure so telemetry never leaves their control. On Grafana's public o11y-bench it passed 52/64 tasks (81.3%) in all three attempts versus 64.1% for the best stock Qwen3.8-27B leaderboard entry.

**Grafana Gavel-1** is a family of decision models that reads agent conversations and judges whether the agent did what the user asked, graded as failed / partly succeeded / passed. The largest is fine-tuned from Decider 1.3 and private-preview in Grafana Cloud's Agent Observability; Gavel-1 Flash (from Decider Flash 1.3) and Gavel-1 Nano (from d3-nano) are open weight. On the internal JudgeBench (hundreds of sessions, 94 tasks) Gavel-1 scored 88 vs 66 against the previous decision model at roughly a quarter of the cost and 4× the speed (1.1s vs 4.5s per verdict).

The framing: "one brings AI to observability, and the other brings observability to AI." Grafana cites its 2026 State of Observability report — 80% of respondents building LLM-powered features, with unclear cost attribution (25%) and unpredictable output quality (23%) as top challenges. O11y-1 Flash ships in BF16 and FP8 and connects to a team's own LGTM stack via the open-source Grafana MCP server; training data was generated and served on Fireworks' platform.
