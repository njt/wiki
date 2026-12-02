---
url: https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/
title: "The Bitter Lesson Ate Your AI Factory"
author: zmievsa
date_fetched: 2026-12-03
date_published: 2026-12-03
topics:
  - agent-coding-workflow
  - ideas-and-culture
---

A polemic applying Sutton's Bitter Lesson to AI coding workflows: every harness, factory, skill and workflow built on top of the current model gets outshone by the next, larger model — and its creator clings to it months past its expiry date. The author runs through a model history (o1 killing few-shot prompting, Sonnet 3.5 spawning vibe coding, Opus 4.5 making agentic coding viable for real work, GPT-5.4 making spec-driven development and Ralph loops unnecessary, Fable 5 making guardrails optional, GPT-5.6 Sol making MCPs optional, Opus 5.5 killing the reviewer workflow) and argues each workflow was popularised *after* it was already obsolete for frontier models.

Evidence cited: Dan Luu's 26-testing-instruction benchmark where "no additional instructions" beat popular skills; Kun Chen's measurement that TDD makes agents worse; DeepSWE results where bare mini-swe-agent matched Claude Code and Codex CLI. The claim is deliberately scoped: it applies to frontier models only — in the local/Qwen 27b world these workflows remain valid. The prescription: stop building factories, write naive concise prompts, and read the labs' release notes instead of books and courses, which are outdated on arrival.
