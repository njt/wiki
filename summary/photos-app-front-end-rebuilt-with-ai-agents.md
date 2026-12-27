---
url: https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/
title: "When agents write the code: Lessons from rebuilding Microsoft Photos"
author: Gaia Carini, Andrew Koltz, Roger Lueder
date_fetched: 2026-12-27
date_published: 2026-12
topics:
  - agent-coding-workflow
  - guardrails-and-feedback-loops
---

Microsoft's Photos team rebuilt the Windows 11 Photos front end (the new Gallery) with AI agents writing most of the code, rolled out as default on 2026-11-16. A March hackathon produced a working desktop-only replacement in five weeks (1,021 commits, mostly agent-written); they started in Claude Code and moved to GitHub Copilot with Anthropic and OpenAI models in May.

The thesis is quality-through-verification: as implementation got faster, the limit became how fast you can verify a change. So the team spent the year building the tooling that lets designers, PMs, researchers, and agents all be held to the same bar — ~30 skills (run the app, screenshot, read telemetry, a scroll benchmark over ~47,000 photos with noise-aware significance checks, six parallel specialist reviewers pre-PR), written principles ("Performance Is the Prime Directive"; "What the agent cannot see does not exist"), and a rule that when an agent struggles you add a tool or check rather than more prose.

There were growing pains: early builds regressed fixed bugs, conflicting changes collided, hundreds of new tests broke. The response was structural — per-system ownership instead of per-page, enforced architectural boundaries, and a knowledge base agents read at the start of every task. By June the team ran a shared pipeline where agents pick work items from the triaged backlog, plan, build, address PR comments, and monitor CI; hundreds of items have flowed through it, plus ~3,700 pieces of in-app feedback triaged with agent help since October.

Their closing advice: agents thrive on guardrails and mechanical enforcement of architecture, not just tests or context; ownership broadens and decisions speed up; and taste matters more — they shipped the left-sidebar design because they built three working designs and tested them with real photos rather than debating mockups.
