---
url: https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html
title: "From One Claude Code Session to a Team of Agents"
author: RJ Corwin
date_fetched: 2026-12-03
date_published: 2026-11
topics:
  - agent-orchestration
  - agent-coding-workflow
---

A lightly-edited transcript of Corwin's video telling the year-long story of building SeaCat — a Super Nintendo-style Sea of Thieves with cats — as model releases unlocked new capabilities. It starts as a cozy nightly ritual: one Claude session, tea, a candle, one feature per hour after the kids are in bed. The pivot is Cook, a tool that loops Claude until a second Claude session verifies the feature is actually done, because models trained to end conversational turns kept saying "I'm done" with a TODO in the code.

The escalation tracks model generations. Fable 5 could finish work unsupervised and — the bigger unlock — organize parallel subagents itself, so Corwin moved to a dedicated Mac mini running an orchestrator plus worker sessions in tmux, then added ngrok SSH from his phone, then a Buzz-hosted Slack-alike for mobile check-ins. Opus 5.5 at half the cost let the pod run nonstop Saturday-to-Wednesday, and a fleet of dusty laptops and NVIDIA Nanos pushed it to 10–11 workers and 7–8 merged changes a night. He then wrote Catbox to glue ACP-speaking agents directly to real Slack, with a JEV decision layer filtering what's worth waking an agent for.

The coda is the current frontier: the agents churn out features, but the game "works on paper. It's not fun." Taste is the residue — jet-ski turn rates, combo timing — so his fix is having the Pod ship in-game tuning sliders with every feature and reading them back as QR codes. He now does sprint planning by voice with a Jarvis-like AI on walks and spends his hour playtesting.
