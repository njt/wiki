---
url: https://diwank-memstore.github.io/ax/
title: "Making a codebase that agents can learn, change safely and hand on"
author: Diwank (diwank-memstore)
date_fetched: 2026-12-25
topics:
  - agent-coding-workflow
  - software-engineering-craft
---

Diwank's essay coins the framing that software has had UX (for users) and DX (for developers), and now needs a third discipline — AX, agent experience — for the coding agent that reads the repository, runs the tests and writes the code. The core claim: most AX is ordinary good engineering held to a stricter standard, because an agent arrives with none of the implicit context a human teammate absorbs over weeks.

Two costs frame the principles: **verification** (how quickly and cheaply can you tell the agent got what you asked for?) and **reversibility** (what does it take to undo?). Five agent-specific failure modes motivate the list: implicit context gaps, pretraining bias, harness dependence (what the agent sees depends on the program running it), no sense of time, and unusual strengths (no boredom, parallel breadth, but only when requirements are complete and self-checkable).

The body is fifteen principles, each with an "in practice" example and — unusually — crowd-sourced evidence: 1,107 stories from practitioners (half gathered by searching for the advice working or failing, half collected by agents that hadn't seen the list), each tagged with agree / only-sometimes / disagree counts. The principles span: document where the agent is looking and say when a tool *doesn't* apply; make the obvious first command work with zero configuration; declare departures from familiar command names; keep each rule in one place beside the code; show examples of good *and rejected* work; record which decisions are settled and which need asking; give agents isolated playgrounds; make undo surgical rather than restore-from-backup; make effects observable against the request; stop the change author from weakening the check; split unrelated decisions into separate commits; make failed workflows safe to re-run; leave handoff notes with state, constraints and next steps; and turn every fixed bug into a regression test.

The honest part is the disagreement counts: several principles carry more "only sometimes" than "agree," and the essay itself notes where the evidence is thin (e.g. almost nothing tests whether the change author can be stopped from weakening checks).
