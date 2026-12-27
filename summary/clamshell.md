---
url: https://github.com/notnotnotnoone/clamshell
title: "Clamshell — Close your laptop. Your coding agent keeps working."
author: notnotnotnoone
date_fetched: 2026-12-27
date_published: 2026-11
topics:
  - personal-agents
  - agent-coding-workflow
---

Clamshell (`coma.exe`) is a single-file Go program for Windows 10/11 that solves a new problem the agentic-coding era created: you close the lid mid-task, and either the laptop sleeps and the agent dies, or the lid stays live and your bag gets hot. Coma Mode is the third option — when the lid shuts on battery with a coding agent running, it suspends the desktop "Bloat" you left open, throttles browsers via Windows EcoQoS, caps the CPU (25% in Coma, 15% below 20% battery), keeps a phone hotspot alive by pinging it every 80 seconds, and reaps zombie headless browsers agents leave behind. At 10% battery it thaws everything and hibernates.

The engineering discipline is in the undo path: every mutation (process suspensions, throttle states, the borrowed lid-close power plan) is journaled to `%LOCALAPPDATA%\Clamshell\state.json` *before* it is made, keyed by (PID, creation FILETIME) so a reused PID can't be mistaken for the original process. A watchdog companion repairs after crashes; `coma thaw` is always safe. Classification is deliberately conservative — "when in doubt, skip" — with decisions made per process *tree* because half a frozen tree hangs the other half.

The most novel idea is the loop back into the agent itself: `coma install-prompt` writes a managed block into CLAUDE.md/AGENTS.md and friends telling the agent to run `coma check` at the end of each task and — in deep-coma — go text-only and never wait for a user it cannot see. It is a harness-level environment signal flowing into agent behaviour, the inverse of the usual agent→tool direction.
