---
url: https://blog.jonudell.net/2026/12/24/cross-agent-components/
date_fetched: 2026-12-29
---

What is a software component? Here’s one definition: a reusable wrapper for logic and behavior that’s otherwise written from scratch. Now that coding agents are all too willing to write everything from scratch, we ought to be looking at how that kind of component can help us govern agents. But I’ve always embraced looser definitions. The Unix pipelines we (and now our agents) compose in the terminal are made of coarser stuff: 50-year-old stalwarts like *awk*, *grep*, and *sed*, and now Model Context Protocol “servers” (that use standard IO) as well as the coding-agent harnesses themselves, like the *claude* command that presents a text-based user interface but can also be scripted.

In Bram, which provides a common GUI for Claude Code, Codex, Antigravity, and OpenCode, these harnesses are coarse-grained components that you can use interchangeably. Switching among them is a one-click operation. Why switch? Maybe your Anthropic account has run out of usage but your OpenAI account has some headroom. Maybe you’re working on a tricky problem that needs adversarial review. Whatever the reason, you’d like the harness switch to preserve context and flow. Bram does that in a number of ways.

## Cross-agent search

Bram’s embedded SQLite engine indexes four buckets of context: GitHub issues, git commits, the Worklist items that define and track units of work, and finally the session files written by each of the four agents. In Bram those session files, which live in individual folders maintained by each agent, are visible to all using a search tool that also works interactively. Here a search for “specimen” finds occurrences in session files belonging to three different agents.

The guidance that Bram provides to all agents includes a “search first” directive. Before planning a new unit of work, an agent should search project history to learn what it or another agent has already done. Search results, whether positive or negative, deliver useful context into the current session. The agents providing that context are components that plug into Bram’s search subsystem.

## Cross-agent sessions

The results shown above report the same session title for three different agents. That’s because, although each agents’ sessions live in separate files, Bram can maintain associations among them. Here Codex, the active agent, is in a session about OpenCode subagent parity.

That session is “in a group with” Claude, Antigravity, and OpenCode sessions that have worked on the same thing. I started the work in Claude Code. When I switched to Codex it began a new session with the same name. Part of the shared context available to Codex was an item,  *opencode-hold-item-while-subagents-work*, that remained selected in Bram’s Worklist. That gave Codex the spec for Claude’s work in progress as well as the changes it had already made. Codex also harvested the tail of Claude’s session so it launched into the new session fully up to speed and prepared to review or improve what Claude had done.

### Session continuity

The orange messages in the footer shown above say that the current Codex session has reached the threshold for intentional compaction. If you wait for agents to compact automatically, as I evidently did once in that session, you lose in two ways. First, as the amount of context sent with each conversational turn grows, so does the quantity of tokens and thus the cost. It’s cheaper to start new sessions well before autocompaction kicks in. But what about context quality? If you’re intentional about the handoff, that can improve too. When I click *New session* Bram proposes the brief that it will send to Codex in the new session. 

I can add my own notes to the brief and optionally, if I click *Look for decisions*, the agent scans the session for potential ADRs (architectural decision records). It passes the list of these candidates to its future self which, in the next session, finds the creation of those ADRs among the tasks carried forward on its Worklist. 

When agents plug into session groups they behave like components. For intra-agent handoffs it’s the sessions themselves that behave like components. Bram doesn’t only offer *New session* when you’re approaching an agent’s usage limit. It will also offer *New session* when the conversation turns to a major new topic. Like GitHub issues and Worklist items, named sessions created for specific tasks help structure the work and manage the context needed by agents doing the work.

## Cross-agent parallelism

When you hire an agent to do a job it may in turn hire subcontractors, called subagents, that fan out to do parts of the job in parallel. Here Claude has recruited a pair of subagents, one to research the policy behind Anthropic’s 5-hour limit, another to learn how enforced limits are reported.

You can think of these subagents as components that agents orchestrate for us, and Bram makes that process observable. Subagent transcripts appear in tabs where you can see how agents brief their subagents, and how subagents narrate their work. Bram presents a common view of subagent mechanism that differs from agent to agent. Why look? As with real-world contractors, if you spot-check what your agents’ subcontractors are doing you can spot wrong approaches and correct them early. To Bram, a coding agent is a component that can recruit helpers.

## Cross-agent models

Finally, of course, models are pluggable components. We choose cheaper ones when we can, reserving costly ones for tasks that require them. Agents make the same kind of choice when they delegate to subagents.

When we say we are using an agent, what we really mean is that we are using a harness like Claude Code or Codex coupled with a model like Fable or Astra. The effective tool is a combination of harness and model. Of course, models can work in multiple harnesses. Antigravity, for example, can use Anthropic models as well as Google models; Antigravity + Sonnet is quite different from Claude Code + Sonnet.

## Plug and play AI

It’s always been a good idea to package software in the form of reusable components, and I’ve always been willing to expand my definition of what counts as a component. Now coding-agent harnesses and LLM models have joined the repertoire.
