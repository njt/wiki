# DSH Plugins (Lukstei)

A landing page announcing a plugin set for DSH (DeepSeek Harness): a Kanban board for planning and watching agent sessions, a focused single-session workspace, in-session git review with line-quoting, status/alert supervision, session resumption with a brief, YAML-defined deterministic routines, and token-free background polling.

---

## What it says

The page is a feature list, and the features cluster into three groups:

**Planning and seeing.** The Kanban board "plans tasks" and deliberately shows only running and waiting sessions, not every session — a curation choice aimed at attention, not inventory. The workspace gives one session a left-aligned, capped-width column with files, reviews and related sessions stacked on top or beside it: an editor-shaped environment for supervising one agent rather than a dashboard for fleets.

**Reviewing and supervising.** Review a presented commit without leaving the session, quoting lines back to the agent. Read agent status from a pinned tab, with alerts when an agent stops or asks. Resume a long session in a fresh one with a brief. A glanceable panel shows each session's goal, current request and problems.

**Determinism and thrift.** Rerun a multi-step routine from a YAML file. Poll something in the background "without spending tokens". Small note and log utilities.

> "Poll something in the background without spending tokens."

That one-liner is the most interesting line on the page: it treats token cost as a design constraint on *harness* features, not just model choice — the loop's periphery (waiting, watching, polling) should cost zero inference.

## Take

There is no essay here — no benchmarks, no argument, not even authorship framing. Its value is as evidence about where the DeepSeek harness ecosystem is heading: toward the same affordances Claude Code's plugin ecosystem grew (boards, skills-as-schedules, review surfaces), which suggests these are convergent needs of long-running agents rather than quirks of one tool. The "only running and waiting sessions" filter is the one genuinely opinionated UX claim — most kanban-for-agents tools show everything, which turns boards into noise. And the YAML-rerun plugin is a deterministic workflow bolted next to a probabilistic loop, the same pattern this wiki keeps seeing under different names.

## Key themes

#tool #pattern #agent-ux

## Relations

- Strengthens [[Exploring Super-agent Design (DeepSeek Harness)]]: it documents the harness's growing plugin surface, the operational half of the design sketch captured there.
- Nuances [[Managing Agents via Kanban Boards]]: DSH's filter to running-and-waiting sessions is a concrete answer to that page's problem of boards drowning in noise.
- Complicates [[vibe-kanban]]: same idea (kanban over coding agents) built on a different harness, suggesting the pattern is tool-agnostic and convergent.
- Supports [[The New Unit of Work]]: session resumption "with a brief" treats the session, not the commit, as the thing you carry forward.

---
*Sources: [[raw/dsh-plugins]], [[summary/dsh-plugins]]*
*Last updated: 2026-12-24*
