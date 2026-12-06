# How I Work From Anywhere Without Losing My Place (Triplett)

Jeff Triplett's five-tool stack — Tailscale, tmux, Mosh, cmux, Moshi — for a device-agnostic developer life where sessions (and the agents inside them) never die. The contribution is less the tools than the workflow shape: persistent remote sessions as the substrate for human-agent collaboration, with the human able to drop into an agent's terminal at any moment from any device.

---

## The stack

Five tools, each solving one problem:

- **Tailscale** — private network across all machines, no public SSH. "It just works."
- **tmux** — the core. Sessions persist; the agent session doesn't disappear when the laptop lid closes. He admits he uses maybe 10% of tmux, and the part he uses is pure persistence.
- **Mosh** — connection resilience across flaky WiFi; the "worked better than I thought it would" airline anecdote.
- **cmux** — Ghostty + workspaces on macOS, the desktop front door.
- **Moshi** — the iOS/iPad front door: tmux session picker, keyboard shortcuts, voice input, QR-code setup.

His own summary: "Tailscale gets you to the machine, tmux keeps the work alive on it, Mosh keeps the connection from breaking, and cmux and Moshi are the front doors from a desk and from a phone."

## The human-agent shared terminal

The standout pattern: start a tmux session, attach in one cmux terminal, then have Claude or Codex attach to the *same* session on the same machine. When the agent hits an interactive prompt:

> "When Claude hits an interactive prompt, I can just take over the tmux session directly. I'm already attached. I can paste in API keys, answer prompts, or make changes that I wouldn't want to hand off to an agent. Claude normally tries to handle those moments itself, and it doesn't always do it well."

This is a permission model done with a 1980s tool rather than an agent-platform feature: the human is co-tenant of the agent's terminal, and sensitive steps are handled by physical presence, not by grants. Simple, and it sidesteps the whole secrets-handoff problem.

## Not about working all the time

Triplett preempts the obvious read:

> "The real reason I like this setup is not because I want to maximize every spare minute of my life. It's almost the opposite."

The pitch is removing the resumption tax: agents keep running while he makes dinner, and he returns — from desk, laptop, or phone — to work that never lost its place. "The agents are already in context." The end state he names is freedom from "a disconnected session or a timed-out agent."

## Key themes

#pattern — persistent shared sessions as human-agent substrate
#tool — Tailscale, tmux, Mosh, cmux, Moshi
#concept — the resumption tax, machine-by-context splitting (client vs. personal)

## Take

This is a quiet, practical piece that deserves more attention than its blog-post format suggests. The industry keeps building products to solve "how do humans supervise long-running agents" — dashboards, approval queues, control planes — and Triplett solves the same problem with tmux's attach/detach: the agent and the human literally share a terminal, and supervision is walking over to it. It generalizes badly (it's one person, one tailnet, Apple-centric, and Moshi costs $30/year while everything else is free), but the shared-session pattern is the genuinely transferable idea, and voice input on the phone side is the underrated enabler — talking to an agent from a track meet is a different interaction mode than typing.

The machine-splitting detail (client work on the office box, side projects at home) is also a nice personal-ops pattern: separation enforced by hardware, not by tooling.

## Related

This strengthens [[Domenic Denicola's Agentic Coding Setup]] — Denicola reached the same destination (Tailscale + disposable remote machines + phone-based development "almost for free") by a different route; Triplett adds the tmux/Mosh persistence layer and the shared-session supervision pattern Denicola's setup lacks. It nuances [[cmux]] — Triplett is a real user describing cmux's killer feature (agent attaches to the same tmux session) from the practitioner side rather than as a product writeup. It deepens [[Tmux for AI Agents (crystl)]] — crystallizes why tmux specifically became agent-era infrastructure: the attach/detach model is exactly what "leave the agent running and come back" needs. And it complements [[Claude Code on the Go]] — that source covers Claude's own mobile surfaces; Triplett shows the retro alternative: don't port the agent to the phone, just reach the session it lives in.

---
*Sources: [[raw/how-i-work-from-anywhere-without-losing-my-place]], [[summary/how-i-work-from-anywhere-without-losing-my-place]]*
*Last updated: 2026-12-06*
