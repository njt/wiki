---
url: https://jefftriplett.com/2026/how-i-work-from-anywhere-without-losing-my-place/
title: "How I Work From Anywhere Without Losing My Place"
author: Jeff Triplett
date_fetched: 2026-12-06
date_published: 2026-06-13
topics:
  - agent-coding-workflow
  - developer-tools
---

Jeff Triplett describes a five-tool stack for moving between his Mac Studio, laptop, iPad and phone without ever losing his place: Tailscale for the private network, tmux for persistent sessions, Mosh for resilient connections, cmux (Ghostty + workspaces) on the desktop, and Moshi on iPhone/iPad. The persistence layer is the point — Django servers, logs, and Claude Code or Codex sessions stay running on always-on machines, so he reconnects instead of rebuilding.

The most interesting part for agent work is the cmux workflow: he starts a tmux session, attaches in one terminal, then has Claude or Codex attach to the *same* session on the same machine. When the agent hits an interactive prompt (API keys, permissions), he takes over the shared session directly — human and agent co-habiting one terminal. On mobile, Moshi's tmux session picker, key shortcuts, and built-in voice input make a phone a usable terminal for nudging agents.

He is explicit that the goal is not working all the time: agents keep running while he makes dinner or picks up his kids, and he pays no "tax" resuming. The stack also splits machines by context (client work on the office Mac Studio, side projects on the home Mac Mini), makes PR review browser-only, and pairs with direnv. The piece ends with a when-to-adopt-what guide for each tool.

*Written via voice transcription, edited with Claude Code.*
