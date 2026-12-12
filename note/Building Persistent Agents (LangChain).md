# Building Persistent Agents (LangChain)

LangChain's white paper attempts to codify a category it calls *persistent agents* — agents that work toward a goal that outlasts a run, wake on events and self-scheduled check-ins, improve through memory, and serve whole teams across surfaces — and organises the entire build problem into three lenses: **designed** behaviour (harness + infrastructure), **observed** behaviour (traces, evals, trace-to-fix loops), and **governed** behaviour (deterministic boundaries outside the prompt). It is equal parts taxonomy and product brochure for LangSmith, and the taxonomy is the useful half.

---

## Key quotes

> "Because persistent agents are more autonomous, you can't simply specify exact behavior without stripping away that autonomy."

The load-bearing claim of the whole paper, and the correct one. Every downstream section — middleware guardrails, gateway policies, kill switches — is a consequence of accepting that instruction-following stops being the safety mechanism the moment the agent runs out of sight.

> "A goal specifies an outcome instead of an action. A goal is an ongoing responsibility instead of a bounded task."

The task/goal distinction is crisp and worth keeping. It also quietly raises the evaluation bar: a bounded task has a done-state; a goal needs measurable targets the agent tracks itself, which is why the paper leans so hard on metrics ("grow readership 50% this year") as the anchor.

> "Governance puts deterministic boundaries around your agents outside their prompts."

The strongest section. The five governance questions (which agents exist, who they act for, what they may do, how to stop them, what they did) map cleanly onto registry, identity, policy, kill switch, audit trail — and the credential argument is genuinely good: "Putting API keys or OAuth tokens directly inside an agent's environment is like handing over a copy of your house keys."

> "Persistent agents usually fail in the background while returning a clean response."

On observability: the failure mode of long-horizon agents is invisible to status codes — looping on a broken tool, ignoring preferences, giving up halfway. This is the honest technical motivation for behaviour-based trace search over log filtering.

> The doctor/hospital analogy: harness is the doctor, runtime is hospital operations, environment is the equipment.

A genuinely useful framing — it gives the infrastructure layer (queues, durable execution, streaming decoupled from execution) equal billing with the harness, which most harness-centric essays underweight.

---

## Key themes

#concept — persistent agent (goal-oriented, always-on, improves over time, multiplayer/multi-surface) as a bundle of previously separate properties
#pattern — designed/observed/governed as one connected loop; memory sources (seed, feedback, outcomes, discovery); "dreaming" as scheduled memory compaction; progressive disclosure and context offloading
#tool — Deep Agents harness, Agent Server runtime, Managed Agents, LangSmith traces/evals/Engine, Tool/LLM Gateway
#concept — governance outside the prompt as the price of autonomy

---

## Critical take

This is a vendor white paper, and it shows: every pillar terminates in a LangSmith product, the examples rotate through customers, and the challenges (reward hacking, memory rot, permission complexity) are named precisely to the point where LangSmith's feature list answers them. The four pillars themselves are somewhat synthetic — "multiplayer" and "multi-surface" are UX and identity problems, not agent properties, and bundling them inflates the category toward "any agent used by a team."

But the paper earns its keep in two places. First, the three-lens frame (designed/observed/governed) is a better organising principle for agent reliability than most harness taxonomies, because it refuses to let design claims stand without observation and enforcement. Second, the governance section is unusually concrete for vendor material: per-run identity (agent-owned vs user-owned credentials), secrets kept out of the sandbox with an auth proxy injecting them at egress, hourly spend caps as automatic circuit breakers, and the observation that stopping an always-on agent takes more than cancelling one run because it wakes up again. That last point — kill switches designed for agents that self-reschedule — is the kind of operational detail most agent essays never reach.

The paper is also candid that alignment is unsolved and leans on observability plus restrictions as the practical answer, citing Anthropic's sandbox-escape findings and OpenAI's evaluation-environment incident. That honesty is welcome, even if the implied solution is "buy our gateways."

---

## Related pages

This paper is the category-level statement underneath [[How Always-On Agents Work (Stanford CS146S)]] — Robinson's lecture describes one production always-on agent's architecture, while LangChain supplies the generalised pillar vocabulary and, notably, converges on the same load-bearing decisions (durable execution, sandbox/brain split, streaming decoupled from execution).

It strengthens [[Always-On Agents (Rubric Labs)]]'s heartbeat/self-scheduling argument by promoting self-scheduling from a design choice to the definitional boundary between ambient and persistent agents — "self-scheduling is how a persistent agent orchestrates itself, and that's what sets it apart from an ambient agent."

Its memory treatment — four signal sources (seed, feedback, outcomes, discovery) plus dreaming as a scheduled consolidation job — directly parallels [[Devin Memory and Dreaming]], and repeats that source's underexamined risk: dreaming can consolidate a wrong lesson as efficiently as a right one, which the paper never addresses.

Its runtime section (queues, steering, durable execution) complicates [[All Your Agents Are Going Async]]: LangChain agrees HTTP is the wrong transport and that state must outlive connections, but goes further into steering semantics ("double texting") and the requirement that identity follow every scheduled run back to the surface that created it.

---

*Sources: [[raw/building-persistent-agents]], [[summary/building-persistent-agents]]*
*Last updated: 2026-12-13*
