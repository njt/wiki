# Lessons from Designing the Collaboration Layer (Agents&)

A year-long practitioner retrospective on building collaboration infrastructure for human-agent teams: the 3C challenge ladder (communication, coordination, collaboration), three eras of tooling from terminal sessions to bespoke platform, four design lessons (long-lived context-holder agents, harness-agnostic plumbing, owning the data layer, building for the human team), and self-tracked productivity numbers of roughly 3× more agent work.

---

The essay's central move is treating "agent work" as a collaboration problem rather than a capability problem. The author decomposes the difficulty of productive human-agent teamwork into three challenges that scale with time horizon: **communication** (interface and interaction determine bandwidth between human and agent), **coordination** (parallel sessions become painful to manage and retrieve — "where did I launch my Claude Code session for X?"), and **collaboration** (organising many agents across machines and providers, and sharing agent work with a human team).

The most interesting conceptual contribution is the reframing of what an agent *is*:

> "Conceptually, the idea of an agent changes from a task solver to a **context holder**. Agents are differentiated by the context they have access to, and they become specialised in the tasks they are solving."

Sessions run for weeks or months and are assigned multiple tasks; the agent's identity is its accumulated context, not its current job. This is a notable departure from the dominant session-per-task mental model, and it converges with the continuity-over-memory findings elsewhere in this wiki ([[Coding Agents Continuity Not Memory]] makes the adjacent argument that continuity, not memory, is the primitive). It also explains the design of the rest of the stack: if agents are context holders, then infrastructure must be long-lived, provider-portable, and owned.

The provider-independence lesson is pragmatic and pointed:

> "It's critical to build infrastructure that does not depend on a specific harness or provider... when you switch between Claude Code accounts in the middle of a conversation, it will never show the history of your previous chats in the new account, for anti-distillation reasons."

Agents&Hub connects agents to threads via a link plus generic MCP tools for reading and posting messages; the 0.7 release added Antigravity support as proof. This is the same MCP-as-universal-socket bet as [[Agent Host Protocol (AHP)]] and the hub pattern in [[Online Harvey Agent Platform (Joey Wang)]], applied to chat-thread collaboration rather than tool hosting.

The human-team lesson has the sharpest framing:

> "Before Agents&Hub, there was almost no good way for me to work with my collaborators' agents — often the best you can do is to send them a prompt for their agent. This just reminds me of how we sent Word files before Google Docs."

That analogy is doing real work: sharing a *prompt* is sharing a frozen copy; sharing a *thread* is real-time co-presence with the agent as participant. The Figma-over-Sketch comparison suggests the author believes the collaboration surface, not the model, is the winner-take-most layer — a product thesis worth watching.

The productivity claims deserve scrutiny. The numbers (3.6× merged PRs, 2.4× agent-hours, 85% merge ratio, 3× faster time-to-merge) are self-tracked on n=1, with no counterfactual: the author honestly concedes that model improvement over 2026 confounds the measurement, and the "mostly estimated" footnote on the figures chart is to their credit. The cleaner signal is the comparative one between eras — Sepo to Agents& shows a 12% merge-ratio improvement and 3× faster merge on the same author and roughly the same year.

## Themes

#concept #pattern #tool

## Opinion

The 3C ladder is a genuinely useful taxonomy — it maps cleanly onto what practitioners report: chat-bandwidth pain first, session-management pain second, multi-human multi-agent pain last and worst. The "context holder" reframe is the essay's lasting idea; it implies a very different agent UX (standing specialists, not disposable workers) and quietly contradicts the disposable-session orthodoxy of much Claude Code practice. The weaker point is the platform pitch wrapped around it: the four lessons double as the Agents& feature list, and the productivity section reads partly as marketing. Still, the Word-files-before-Google-Docs analogy is the best one-sentence description I've seen of why agent collaboration needs shared surfaces rather than handed-off prompts.

## How this connects

- Strengthens [[From One Claude Code Session to a Team of Agents (Corwin)]] — Corwin's escalation to a 10-worker Pod ends with taste as the bottleneck; this source attacks the same scaling problem one level up, with shared threads as the fix for the coordination pain Corwin manages with Slack channels.
- Complicates [[Agent Swarm Model Economics]] — Cursor's planner/worker tree treats agents as transient workers with separable planning; the context-holder model makes agents standing specialists whose identity *is* their accumulated context, a different (and arguably more human-team-compatible) topology.
- Nuances [[AI Agents with Human-Like Collaborative Tools]] — the Google Docs analogy is the strongest statement yet of the thesis that agents need human-shaped collaboration surfaces, and this essay supplies the first self-tracked productivity data behind it.

---
*Sources: [[raw/collaboration-layer]], [[summary/collaboration-layer]]*
*Last updated: 2026-12-13*
