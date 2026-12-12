---
url: https://www.i-kh.net/p/common-software-factory-mistakes
title: "Common Software Factory Mistakes"
author: i-kh.net (unattributed)
date_fetched: 2026-12-13
date_published: 2026 (undated)
topics:
  - agent-coding-workflow
  - agent-orchestration
---

A meta-study of software-factory post-mortems: the author collected 16 genuine internal write-ups (Atlassian, ClimateAligned, MadeWithLove, Tejas Kumar, Human Layer, Logicstar, Calliope AI, Spotify, Honeycomb, and others) where teams backtracked, pivoted, or abandoned their factory, and distilled the common failure themes.

Three "dead ends" emerge. First, going straight from ticket to PR without human input: agents make wrong assumptions, hammer at design problems instead of stepping back, and mark tickets Done while tests pass but the product is wrong. The fix is either human-agent design refinement upfront, or restricting full automation to genuinely simple tickets (QA findings, simple bugs). Second, replicating humans: persistent agent "personas" chatting in Slack, holding task boards, and picking up their own tickets burn tokens arguing, drop tasks at 80% done, create junk tickets, and develop obstructive opinions. What worked instead is stateless pipelines — a fresh agent instance per step with specific prompt, context, and access. Third, never reviewing the code: Human Layer had to "suck it up and go dig into the codebase you stopped reading three months ago"; Atlassian found major decisions made without the eng team; Owen Parker's mechanically-enforced "fences" built a system of case law until "no work was legal, and my factory just stopped working."

One common tactical mistake cuts across all of them: not giving agents enough tools or context — cross-repo access, end-to-end test tooling, tickets, docs, and production logs. That in turn forces a move from stateless CI runners to persistent sandboxes with snapshots (E2B, Vercel), since cloning repos and installing tools per invocation is too slow for interactive use. The piece closes with a sketch of what a workable factory looks like: snapshot-based sandboxes, risk-based auto-merge for simple PRs, human-agent design collaboration for complex work, and humans still reviewing code and tuning the factory.
