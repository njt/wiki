---
url: https://www.productcompass.pm/p/build-ai-agents-with-claude
title: "Build AI Agents with Claude: A PM's Playbook for Embedded Agents"
author: Product Compass (Petra Wille–adjacent PM newsletter; author unnamed in fetched text)
date_fetched: 2026-12-04
date_published: unknown
topics:
  - guardrails-and-feedback-loops
  - specifications-as-the-product
---

A product manager's field guide to shipping customer-facing ("embedded") Claude agents, demonstrated on the author's own four released agents (invoice handling, billing corrections, subscriber Q&A over the newsletter archive). The framing hook: everyone talks about agents, almost nobody has shipped one, and building them is now a PM skill — no coding required.

The core distinction is **workspace agents** (Claude Code, Claude Desktop — help *you*) versus **embedded agents** (live inside your product, touch customer data and real transactions). Embedded agents carry far higher risk and therefore require a different discipline: rules that can live in prompts ("we hope agents will follow them") versus rules that **must be enforced in code so the agent can't override them**. Three enforcement mechanisms: restrict the tool list per agent, pin tool parameters in code (the authenticated user's email is injected, never agent-chosen), and human-in-the-loop approval where the agent proposes, the human physically clicks, and the code executes exactly what was displayed — without the agent.

The **Agent Card** is the specification ritual: job, interlocutors, visibility, typed tools (read / propose / mutate), what it can never do, and cost/rate limits — with each rule marked as prompt-level or code-enforced. Cards are reviewed before implementation; low-risk agents (a read-only Articles Agent) get prompt-level rules plus one code-enforced boundary (sees only what the reader can see).

Three run options — Messages API (chosen: cheapest, most flexible, Claude's own default), Agent SDK, and Managed Agents — all of which can still execute local tools. A practical note: Claude Max ($100/mo) and Ultra ($200/mo) subscriptions include API credits enough for testing and learning. The post closes (behind a paywall) on pre-launch security testing — adversarially trying to make the agent break its own rules — distinct from AI evals.
