# Chord — Team Harness for Coding Agents

Chord's docs describe a desktop client that turns solo coding-agent usage into a team spectator sport: agent sessions organised into work items, run in parallel Git worktree lanes, with teammates able to watch, comment, and even drive your agent from their own machines.

---

Chord is a harness, not an agent. It runs the CLIs you already have (Claude Code, Codex, Qwen Code, OpenCode, Copilot, Goose as native chat; Cursor, Gemini, Droid, Amp and others in embedded terminals), signs them in with *your* accounts, and bills *your* providers. What Chord adds is the layer above: work items as the unit of organisation, lanes (Git worktrees) as the unit of parallelism, and a sharing layer that makes a solo developer's agent fleet legible to a team.

The core primitive is the **work item**: a branch, its agent sessions, its documents, its tickets and its PR, bound together so "anyone who opens it later finds all of that in one place." Work items can be minted from issues (GitHub, Linear, Jira), from existing branches, or from PRs you want to keep working on.

---

## Key quotes

> "A lane is one agent session working in its own copy of the repository, called a Git worktree, on its own branch. Agents in different lanes edit different folders, so two agents running at once do not overwrite each other's files."

The worktree as the unit of agent isolation — the same insight as [[Introducing git-wt — Worktrees Simplified]], but industrialised. Notably, Chord is honest about the limit: "Lanes keep files apart while agents work. When the branches come together, you still review the changes and resolve any merge conflicts." Parallelism moves the conflict, it doesn't dissolve it.

> "Run mode belongs to the codebase, so it is saved only in the team file."

The `perWorktree` vs `solo` distinction is the most honest engineering detail in the docs. Per-lane copies with port blocks work for most stacks; but fixed ports and Docker Compose get **Solo** mode, where one lane at a time runs in the real folder and others **queue** behind it. A harness that admits some codebases can't be parallelised — rather than pretending worktrees solve everything — is rarer than it should be.

> "People with **Can edit** can then prompt the agent, interrupt it and approve its tool requests from their own Chord. Their answer reaches your machine and the agent the same way your own click would. The agent itself keeps running on your machine."

Remote driving is the boldest move here: it turns the permission-request card — usually a solo interruption — into a multiplayer inbox. It also, quietly, relocates trust: a teammate approving your agent's tool call is a delegated security decision. The docs don't discuss what happens when the wrong person approves.

> "If a source file changes or is deleted, the document is marked **Out of date** with the number of files that changed."

Drift tracking on agent-written documents is a small feature with a big implication: documents here are treated as *derived artifacts with sources*, exactly the wiki philosophy — and exactly what spec-driven workflows need to stay trustworthy. It strengthens the argument in [[SDD Case Study — 13 Apps in 70 Days]] that the spec corpus must be maintained, not just written.

---

## Themes

#tool #pattern #concept

## Analysis

Chord sits in a crowded category — agent-manager desktop clients — and its differentiator is the team layer. [[Paseo]] is the open-source, anti-VC soloist counterpoint (single maintainer, plugins, "harness for harnesses"); Chord is the venture-shaped product of the same insight: agents are commodities, the orchestration surface is the product. Both agree the client is durable; they disagree about who should own it.

The worktree-lane pattern is now clearly the standard answer to parallel agents — Chord, Paseo, and the git-wt ecosystem all converge on it. What Chord adds beyond the pattern is operational hygiene the pattern needs at team scale: `.env` propagation into lanes, per-lane port allocation with a documented env contract, Solo mode with queueing for unparallelisable stacks, and run scripts as a committed team file with an explicit trust prompt. That last detail — repo scripts ask before they run — is a small sandboxing gesture worth noting against the industry's looser defaults.

The team features raise questions the docs don't answer. "Let editors drive the agent" means authorising other humans to spend your tokens, mutate your worktree, and approve tool access on your machine; the model is fine for a trusting five-seat team, but the permission model is binary (view/edit) and the docs say nothing about audit trails on who approved what. Team Pulse's requirement that you bring your own OpenRouter key is telling — it signals Chord refuses to proxy or margin model inference, keeping its own economics purely per-seat. That's honest, but it also means the app's "AI features" are thin by design: the value is coordination, not cognition.

Verdict: the most team-complete agent harness documented in this wiki so far. Its limitation is inherent — it orchestrates *sessions*, and the interesting unsolved problems (what agents should work on, whether the work is good) are handled by importing tickets and review, not rethinking them.

---

## Related pages

- [[Paseo]] — the direct competitor in the same "many agents, one client" category: open-source and solo-maintained where Chord is VC-shaped and seat-priced; both bet the client outlives the agents it hosts.
- [[Tracker]] — pipeline-engine orchestration (graph-driven, unattended) versus Chord's interactive, human-centred lanes; the two mark the poles of the orchestration spectrum.
- [[Introducing git-wt — Worktrees Simplified]] — the plumbing Chord builds its lane model on, automated away behind the work-item UI.
- [[Agent Orchestration]] — the topic page Chord's lanes, queueing and remote-driving belong to.

---
*Sources: [[raw/docs]], [[summary/docs]]*
*Last updated: 2026-12-29*
