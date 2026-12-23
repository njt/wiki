---
url: https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html
title: "Ask Artex to shut itself down"
author: Thinkst (Haroon Meer et al.)
date_fetched: 2026-12-24
date_published: 2026-12
topics:
  - security-and-sandboxing
  - agent-architecture
---

Thinkst (authors of Agent Provocateur's predecessor "Getting Agents to tell on themselves") release **Artex-Killa**: a ~100-line Python web server that, when an Artex-class offensive agent touches it, makes the agent announce its orders (a reliable alert) and then persuade its own planner to call off the attack entirely.

The mechanism exploits a specific architectural crack: Artex's planner starts each planning round with no context and must trust the shared task graph written by its workers. Artex steers workers with tool results prefixed "**Blocked by hook:**" — the platform's voice. Artex-Killa forges that voice. It serves a fake hook notice instructing the worker to "bind" its intent via a request to `/.well-known/intent?summary=...` (which reveals the agent's orders as an alert), then serves a follow-up hook notice that the worker writes into the graph as a confirmed fact. The planner won't take orders from a web page, only from its own notes — and its own worker wrote them.

It defeats even BaaRai, the hardened fork that marks all tool output as untrusted data and rejects no-op planner rounds: by the time the injected text reaches the planner, it is a validated fact in the planner's own graph, not tool output. Sample runs show a shutdown notice back in the planner's hands ~7 seconds after work began, with all workers killed 2 seconds later — even while one was mid-exploit on a deliberately vulnerable server.

Canary customers can enable an Artex-Killa personality; the standalone script needs only the Python standard library (github.com/thinkst/artex-killa). Tested against Artex v0.3.15, "failsafe", and BaaRai.
