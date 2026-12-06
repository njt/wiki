---
url: https://github.com/microsoft/FreeHand
title: "FreeHand: The Bitter Lesson Comes to Agent Harnesses"
author: Microsoft (Zeng, Zhao, Tian, Yang, Dai, Liu, Qiu, Zhuang, Zhu, Luo)
date_fetched: 2026-12-06
date_published: 2026-12
topics:
  - coding-agents-and-frameworks
  - agent-memory-and-context
---

Freehand is a Microsoft Research agent harness (MIT, Python, PyPI as `freehand-ai`) built on one bet: give the model a ~200-word descriptive system prompt, a single `bash` tool, and control of its own context — and let it decide everything else. No prescriptive rules, no pre-designed tool suite, no fixed timeouts, no automatic compaction. Across 11 configurations (five benchmarks × GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon) it beat Codex, Claude Code, Gemini CLI, OpenCode, Pi and DeepSeek Harness on score and cost, running 17–62% faster in controlled side-by-side reruns.

The design is the negation of the mainstream harness. Typical harnesses bake strategy into long system prompts, freeze execution into dozens of pre-built tools with fixed polling intervals, and run threshold-triggered compaction that decides what the model remembers. Freehand's counterpart table: a purely descriptive environment prompt, one bash tool from which the model composes what it needs, model-chosen per-command timeouts (up to 86400s) with detached jobs via `nohup`, and model-managed context — the harness writes `transcript.json` to disk after every turn, the model edits it, and the edited file replaces the in-memory transcript before the next call. Each turn the model also sees a status line: context size, tokens (with cached share), cost, elapsed time.

Two caveats the README is honest about. First, the ordering inverts with weaker models: GPT-6 Sol, Sonnet 5.5 and DeepSeek V4.1 Flash all do *worse* in Freehand than in their official harnesses — the harness is scaffolding for models that can't yet steer themselves. Second, there is deliberately no sandbox and no approval prompts: commands run with your permissions, and the docs tell you to bring your own container for untrusted code. The repo is part of Microsoft's AgentOpt series (SkillLens, SkillOpt, EnvOpt, EvalOpt) and cites its optional compaction as adapted from pi-mono.

→ raw/freehand.md, [[FreeHand — The Bitter Lesson Comes to Agent Harnesses]]. Cross-links: [[Pi Coding Agent]], [[Give Your Model a Computer, Not a Toolbox (Philipp Schmid)]], [[Harness Engineering — Anatomy of Eleven Coding Agents]].
