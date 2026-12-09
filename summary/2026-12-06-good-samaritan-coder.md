---
url: https://www.dgt.is/blog/2026-12-06-good-samaritan-coder/
title: "Confessions of a Good Samaritan Coder"
author: dgt
date_fetched: 2026-12-10
date_published: 2026-12-06
topics:
  - agent-coding-workflow
  - ai-code-review
---

A first-person essay by a lifelong open-source contributor who now uses AI agents to file issues and send pull requests to projects he doesn't maintain, often in codebases he knows little about — and argues that done right, this is free QA, not slop.

The frame is a confession about QA animosity: a story of a freelance Rails hire who took bug reports personally, and the lesson that QA is on your side. The author extends that to the current flood of AI-generated issues and PRs — some slop, some malicious, some so unwelcome that projects have turned off submissions — but insists that a good AI-assisted bug report "should land the way good QA does — from someone on your side."

The craft advice: the best thing you can hand a maintainer is a failing test that reproduces the bug (he'll spin up a fresh repo just to make the case in a ticket); agents are now good at bisecting to the release or line that introduced a bug (a pg8000 conflict found and PR'd in minutes); TDD with agents remains "super effective" even as some argue LLMs make greenfield testing less necessary. He sides with more testing, pointing at the recent wave of CVEs across PHP, Node.js, Java, Linux and CAs.

The cultural argument is that LLMs have replaced the human "project ambassador": his agent read the specs, walked him through unfamiliar codebases, and pointed out where he could be useful — the role that used to take a patient human volunteer. He closes with etiquette: follow up on issues when you can, and if you open a PR, see it through to merge.
