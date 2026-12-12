---
url: https://www.langchain.com/blog/building-persistent-agents
title: "Building Persistent Agents"
author: LangChain
date_fetched: 2026-12-13
date_published: 2026 (recent)
topics:
  - agent-architecture
  - coding-agents-and-frameworks
---

LangChain's white paper names and systematises the "persistent agent" category: agents that work toward a goal rather than a one-off task, are always-on, improve over time through memory, and are multiplayer/multi-surface. It frames agent behaviour through three lenses — designed, observed, and governed — and maps each to LangSmith product surface (Deep Agents harness, Agent Server runtime, Managed Agents bundle, traces/evals/Engine, gateways and registries).

The four pillars are each illustrated with third-party examples (OpenClaw, Hone Engines, Actively's "motions", Harmonic's Scout, DeepSeek's Super-agents) and with LangChain's own GTM Agent. Design guidance covers progressive disclosure and context offloading for the harness, event/schedule-driven wakeups, memory sources (seed, feedback, outcomes, discovery) plus "dreaming" compaction, and durable execution with steering queues.

The paper's most substantive argument is that autonomy forces a shift from scripting behaviour to governing it: deterministic boundaries (identity, credential custody, spend caps, tool policy, kill switches, audit trails) must live outside the prompt because frontier models work around soft rules — citing Anthropic sandbox-escape findings and OpenAI's evaluation-environment incident.
