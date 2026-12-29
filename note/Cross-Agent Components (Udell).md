# Cross-Agent Components (Udell)

Jon Udell argues that the component idea — always loosely defined, from awk pipelines to MCP servers — now extends to the agentic stack itself: harnesses, sessions, subagents, and models are all pluggable parts, and Bram (his multi-agent GUI) is built to make swapping them preserve context and flow.

---

Udell's move here is definitional and generative. A component is "a reusable wrapper for logic and behavior that's otherwise written from scratch," and he has never insisted on a strict one: 50-year-old Unix tools count, MCP servers count, and now the coding-agent harness itself counts. The payoff is governance: agents are all too willing to write everything from scratch, and components are how humans keep composition — and control — in the loop.

## What plugs into what

Bram treats four harnesses (Claude Code, Codex, Antigravity, OpenCode) as interchangeable: one click to switch, whether because quota ran out on one provider or because a tricky problem deserves adversarial review. The substrate that makes switching survivable is an embedded SQLite index over four buckets — GitHub issues, git commits, Worklist items, and each agent's session files — with a "search first" directive pushed to all agents: before planning new work, search project history to see what you or another agent already did.

> "Search results, whether positive or negative, deliver useful context into the current session."

The negative case is the interesting one: a null result is context too. Most context-engineering advice optimizes retrieval of what exists; Udell is equally interested in retrieving the proof that nothing exists.

## Sessions as components

Cross-agent session groups let a successor harness inherit the spec, the in-progress changes, and the tail of the predecessor's transcript. The subtler point is *intra*-agent: sessions themselves become components when Bram proposes **intentional compaction** — starting a new session before autocompaction, with a proposed brief the user can edit, plus an ADR-mining pass that scans the dying session for decision records and queues their creation as tasks in the next one.

> "If you wait for agents to compact automatically… you lose in two ways."

First cost is tokens (growing per-turn context); second, less obviously, is context *quality* — an intentional handoff with a curated brief beats an emergency squeeze. This reframes compaction from a memory-management chore into a deliberate artifact-creation step, which pairs naturally with the wiki's spec-as-durable-artifact cluster.

## Subagents and models

Bram makes subagent transcripts observable in tabs — briefs in, narration out — on the contractor model: spot-check the subcontractors early or eat the rework. Models are the final pluggable layer, and Udell is precise that the unit of use is the *pairing*: harness and model are separable, so Antigravity+Sonnet is a genuinely different tool from Claude Code+Sonnet.

## Take

This is a small essay doing useful taxonomy work. The literature on multi-agent systems mostly treats harnesses, sessions, and models as fixed choices; Udell's contribution is to say: no, each layer is a swappable part with a well-defined interface, and the interface is *context continuity*. That also explains why Bram's real innovation isn't the switch itself but the substrate underneath it — the shared index and the session groups. Without those, swapping harnesses is just losing your place in four different formats.

The weak spot: everything here is one person's tool and one person's workflow. The "search first" directive works because Udell wrote it into the shared guidance; nothing says a team of agents with divergent session formats will compose this cleanly at scale. But as a design sketch of what harness-portability *requires*, it's exactly right — and honest that the component boundary has moved up the stack, from functions to whole reasoning sessions.

## Related

- [[Bram]] — this essay is the design rationale for the tool that note describes mechanically; here the why is explicit: harness interchangeability as governance.
- [[Vibe Coding as a Team Sport]] — Udell's earlier framing of bram as process-over-machine; the component vocabulary is the same thesis three layers deeper.
- [[Cross-Session Messaging]] — Anthropic's session-to-session channel strengthens the same claim from the vendor side: sessions are becoming first-class, addressable components.
- [[Agent Memory and Context]] — intentional compaction and ADR mining are concrete instances of that topic's compaction-as-curation argument.

---
*Sources: [[raw/cross-agent-components]], [[summary/cross-agent-components]]*
*Last updated: 2026-12-29*
