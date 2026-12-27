# Persistent Agents Course (melboucierayane)

A free eight-module, 36-lesson course on engineering the harness of a *persistent* agent — one that survives the end of its process, a crash, a model swap, and nights alone. It is theory-first (no code to install), teaches through one invented shop's agent over five months of failure-driven days, and builds the architecture in eight additive steps from durable state through self-waking goals to unattended operation.

---

## What it argues

The framing premise is that a language model "between two calls, keeps nothing" — so the interesting engineering of a persistent agent is entirely in the program around it. The autumn-2026 consumer launches (Muse, Dots, Claude Duet) are treated as evidence the problem has arrived, and each module names the failure that motivates a mechanism:

- **Durable harness state** — what the run reads vs. what outlives it.
- **Atomic writes and file locks** — the whole agent's state is one file; protect it from mid-save crashes and concurrent writers.
- **Cross-session context** — one conversation across model replacements, vanished sessions, and histories too long to send.
- **Durable execution** — decide what must already be written at the instant of a crash so the next start continues without repeating an action.
- **Background subagents** — long work leaves the conversation to read-only workers; how they start, what reports are worth, and how to notice a dead one.
- **Durable approvals** — a human yes attaches to "one exact object"; strangers out of memory, passwords away from the model.
- **Self-waking agents** — a code-checkable goal, a reason to wake the model, a limit, a tidied memory, and a pre-permission rule.
- **Unattended operation** — approve from your phone, judge runs nobody watched, demand evidence before two weeks alone.

## Key quotes

> "A language model can't do this alone: between two calls, it keeps nothing. So what remembers, what wakes the model up, and what decides that it must ask first? The answer is the program around the model, called the harness."

The load-bearing reduction. Every module is derived from one of those three questions — memory, wakeup, permission — which is a cleaner decomposition than most harness essays manage.

> "Each lesson begins on a day when something goes wrong."

Failure-first pedagogy, and it doubles as a claim about the domain: the fastest way to motivate file locks or checkpoint ordering is to watch an agent lose state mid-save. The "same case again with one change" replay structure is a controlled-experiment framing rare in agent writing.

> "A real agent needs more than that, above all to be secure and not only efficient."

The honest gap, stated in the introduction. Approvals and secrets get a module, but sandboxing, prompt injection, and least privilege are deferred — exactly the territory where persistent agents are most dangerous, since the threat model assumes weeks of unwatched operation.

## Key themes

#concept (persistent harness, durable execution, standing goals) #pattern (failure-driven lesson structure, one-state-file discipline) #tool (course as curriculum) #comparison (Muse vs Dots vs Claude Duet)

## Take

The opinionated part: this is the best *index* of the persistent-agent problem I've seen in curriculum form — it gets the decomposition right (state, context, execution, delegation, approval, wakeup) and its sequencing is defensible (durable state before subagents before autonomy). But it is deliberately not a builder's course, and it says so. Against the wiki's other persistent-agent sources it's the survey layer: [[Headlong — Persistent Agent Microharness]] shows what a real continuous agent's memory tiering looks like, [[Building Persistent Agents (LangChain)]] supplies the governance half this course defers, and [[Durable Execution Without History Replay]] argues with one of its premises (replay) at the mechanism level. Its security hole is also its honesty: for a course aimed at non-programmers, deferring threat modelling is defensible; for the field, the "weeks alone" modules are exactly where injection and exfiltration live.

## Related pages

- [[Headlong — Persistent Agent Microharness]] — the course defines persistent agency at curriculum level; Headlong is the working microkernel answer, and its single shared thought stream sharpens the course's memory-isolation question.
- [[Building Persistent Agents (LangChain)]] — covers the governed half (registry, kill switch, audit trail) that this course explicitly defers; together they bracket designed-vs-governed behaviour.
- [[Durable Execution Without History Replay]] — complicates the course's crash-recovery module by arguing recovery should depend on live continuation, not the length of the past.
- [[SQLite is All You Need for Durable Workflows]] — a concrete implementation of the course's "everything in one file on the disk" state module, with the async-replication loss caveat the course's crash module should confront.

---
*Sources: [[raw/persistent-agents]], [[summary/persistent-agents]]*
*Last updated: 2026-12-27*
