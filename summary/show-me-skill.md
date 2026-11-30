---
url: https://www.humanlayer.com/blog/show-me-skill
title: "show-me: a coding agent skill for compact visual representations"
author: Dex (Dex Horthy)
date_fetched: 2026-12-01
date_published: 2026-08-12
topics:
  - claude-code
  - agent-coding-workflow
---

Dex Horthy (HumanLayer) introduces `show-me`, an installable skill (`npx skills add humanlayer/skills --skill show-me`) that prompts coding agents to answer with compact visual representations — component trees, call stacks, mermaid diagrams, annotated file layouts, pseudocode, types and signatures, diff-syntax overlays, and HTML mockups — instead of walls of prose.

The motivation is a widely shared complaint: agents got smarter but their output became unreadable jargon-dense prose, and the model "soul" people liked got flattened by RL post-training. Horthy cites complaints from Yishan, Mario Zechner, and others, and a `/bro` skill by Dillon Mulroy that just asks the model to "speak coherently, like one human talking to another."

The design borrows from Coda Hale's intuition-vs-attention talk: analysis is exhausting, the visual cortex is cheap, so optimize tools for eyes. Horthy's sharpest application is program design — discussing the shape of the code (types, signatures, call stacks) *before* agents write it — plus post-hoc exploration of large diffs during review. The skill catalog includes concrete shapes for each representation, with diff syntax showing changed nodes inside trees and call stacks.
