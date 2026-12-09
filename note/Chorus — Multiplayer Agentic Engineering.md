# Chorus — Multiplayer Agentic Engineering

Chorus (buildwithchorus.com) is a product page for a "shared development environment for AI-native product teams" — a hosted combination of a shared agent runtime (Claude Code, Codex, or pi.dev inside cloud or teammate-machine sandboxes), an MCP connector gateway with ~200 integrations, and a review surface where human and agent work both land as a single change request with problem, evidence, prototype, specs, and gated follow-on actions. The pitch is that team tools still assume individual actors, and that breaks when agents write most of the code.

---

The interesting thing about this page is not that it's a startup — it's which primitives the team chose as load-bearing. Three stand out:

**The change request, not the PR, is the unit of work.** A Chorus CR bundles motivation, evidence (PostHog charts, New Relic traces), prototype, six versioned specs, a diagram, and an ordered action plan into external tools. Review becomes commenting on the parts you own and *picking up the sessions that built it* — review reads the process, not just the diff.

**Direct/Gated tool classification.** Every tool on every connector is either Direct (agent runs it freely) or Gated (runs only at merge, after a human approves the CR). It's a clean, mechanical least-privilege model: agents read freely, write on approval, and "an agent can't skip the gate even if it tries."

**Spend as governance.** Weekly cloud-spend caps with tiered alerts, per-CR cost attribution ($10.86/merged CR in their mockup), and BYOK with no token markup — treating agent cost like a first-class operational metric rather than an invoice surprise.

The marketing framing ("tools built for individuals") is standard startup rhetoric, but the underlying claim is real and matches what practitioners keep saying: when agents produce most of the volume, the bottleneck moves to review, context, and trust — the team's shared harness, not any individual's setup.

**Key quotes:**

> "The IDE assumes one person writing code, and code review assumes another person reading it line by line. That model doesn't hold up when agents do much of the writing and the whole team moves at their pace."

The thesis in two sentences. Note what it implies: the IDE-review split isn't just inconvenient, it's structurally mismatched to agent-paced work — because the *reviewer* of an agent's work isn't one person reading a diff, it's a team judging evidence and intent.

> "Every piece of work, from a person or an agent, comes together in a change request with the problem, the evidence, a prototype, the specs and decisions, and the actions it will take in your other tools."

Symmetry between human and agent output is the design commitment — agents open CRs "like everyone else." That's a stronger claim than most orchestrators make, where agent work lives in a separate queue.

> "Direct tools run when an agent calls them. Gated tools run only at merge, after a person approves the change request. An agent can't skip the gate even if it tries."

Governance located in the tool registry, not in prompts. This is enforcement-at-the-gateway rather than instructions-hoping-to-be-obeyed.

> "Every agent reads the team's goals, architecture, quality bars and skills before it starts. They change only through review."

Shared context as reviewed, versioned team property — the same instinct as treating the harness itself as code.

**Themes:** #tool #pattern #concept

**Take.** This is the "multiplayer coding agent platform" category being productised, and Chorus's specific bet is that *review* is the wedge — not the runtime, not the gateway. That's a good bet: shared sessions and connector gateways are increasingly commodities (every orchestrator has them), but a review surface designed for "comment on the part you own, then send the agent back" is genuinely different from GitHub's diff-and-thread model. The scepticism: everything here is a marketing mockup; the hard part of CR-style review is making six-spec bundles cheap enough to produce that they don't become ceremony, and nothing on the page shows that. The Direct/Gated split is the most exportable idea — it's implementable in any MCP gateway tomorrow.

**Relation to the wiki:**

- Strengthens [[How Figma Secures Its Multiplayer Agent Platform]]: both are multiplayer agent platforms with scoped credentials, allowlist-only egress, and per-user sandboxing — Chorus shows the same pattern re-packaged as a commercial product rather than an internal one.
- Nuances [[Team-Wide Agentic Harness]]: Langworth's multiplayer harness was version-controlled files and conventions; Chorus productises the next step — shared *runtime sessions* and team-wide review gates, not just shared config.
- Complicates [[Workstreams and the Checkpoint Ladder (Factory)]]: Factory ramps autonomy by measured merge rates; Chorus's Gated-tools model hard-codes the checkpoint at merge regardless of agent track record — simpler, but it can't reward a trustworthy agent with autonomy.
- Supports [[Reliability Is Outside the Model (O'Reilly)]]: deterministic enforcement (gated tools, spend caps, network filtering) doing the work prompts can't be trusted to do.

---
*Sources: [[raw/buildwithchorus-com]], [[summary/buildwithchorus-com]]*
*Last updated: 2026-12-10*
