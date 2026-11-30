# Conway's Law Just Hit Your Software Factory (Glaser)

Robert Glaser argues that the ticket-in/PR-out "software factory" demo pattern is a misleading mental model: a factory is itself a designed system, so Conway's law applies to it — if only engineering builds it, the factory encodes engineering's communication boundaries and preserves the old silos in tooling. The fix is co-design by the whole product team at domain scope, and a shift in every role's relationship to "the material."

---

## The argument

The dominant factory demo — a Slack message triggers a coding agent in a CI-like pipeline, a PR comes out — is fine for isolated tasks but, as a model for how a team builds software, "mostly automates the same handoffs and delays your organisation already has." For decades only integration and deployment were centralised; craft stayed local. A software factory moves parts of *every* role's work into the shared system, reaching upstream into clarifying intent and downstream into rollout and telemetry.

Since a factory is a designed system, Conway's law (1967) applies to it directly: the communication boundaries of the people building the factory show up in its workflows and checks. Engineering-only factories start at ticket-entry and end at green tests, keeping the handoff model intact; product and design end up using it from the outside.

## Key quotes

> "If the organization is fixed, that limits your architectural choices. And the reverse is true as well: if the architecture is fixed, that might limit what you can do in terms of organization." — Stefan Tilkov, quoted by Glaser.

Glaser extends this two-way constraint to the factory itself: co-designing the delivery system forces product, domain, and compliance people to agree on what "good" means for an autonomous run — which is exactly the conversation siloed tooling lets everyone postpone.

> "In fact, a good software factory should have terroir: it should show where it came from."

A memorable coinage against the centralisation instinct Tilkov warns about. Runners and sandboxes are becoming interchangeable; a team's domain rules and product judgement are the differentiator, so the shared line belongs at product-team level, not as a new central bottleneck.

> "You are a software engineer, you engineer software, you are not a code monkey. … You learned that to make software; so make software." — Joe Masilotti (Reddit comment), quoted.

Glaser uses it to broaden the point past engineering: specs, prototypes, and user flows are migrating into the factory too. "We do not lose contact with the material; the material changes" — from files and static mockups to running product variants and the delivery system itself.

## Themes

#concept #pattern — Conway's law at the tooling layer; factory-as-sociotechnical-system; terroir as an argument against one central corporate factory.

## Analysis

The strongest move here is treating the factory as an artifact that inherits organisational pathologies, which most factory writing skips in favour of pipeline architecture. The design-system example is the most concrete proof: loose human-interpretable guidelines produce drifting agent UIs, so the designer's job becomes tightening the system and adding automated checks — fix the generator, not the output. The essay is honest that the improvement loop is stepwise, not recursive self-improvement. Its weak spot is the usual one for org-design arguments: "build it together" is easy to say and hard to schedule, and Glaser offers no mechanism for who arbitrates when product and engineering disagree about "good." Still, "terroir" is a genuinely useful design criterion and the sociotechnical framing matches how the best factory write-ups in this wiki converge.

## Related pages

This sharpens [[Socio-technical Systems in the AI Era (Hila Fox, DDD Europe 2026)]] by giving the sociotechnical claim a specific mechanism — Conway's law operating on the factory itself rather than the product. It nuances [[Two Jobs — Product Engineering and Factory Engineering (Lloyd)]]: Lloyd splits the roles, while Glaser warns that splitting them organisationally re-creates exactly the silos he is arguing against. It complicates [[Human Judgment Doesnt Leave the Software Factory — It Relocates]] with the terroir point — judgement is not just relocated into the system, it determines whose system it is. And it supports [[Five Kinds of Organizational Debt (Bond)]] from the tooling side: silos baked into a factory are organisational debt with a build step.

---
*Sources: [[raw/conways-law-just-hit-your-software-factory]], [[summary/conways-law-just-hit-your-software-factory]]*
*Last updated: 2026-12-01*
