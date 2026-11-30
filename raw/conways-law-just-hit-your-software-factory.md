---
url: https://www.robert-glaser.de/conways-law-just-hit-your-software-factory/
date_fetched: 2026-12-01
---

# Conway’s law just hit your software factory

Why does the system that builds your software end up reorganising the team around it? And how does your role change once code, specs, and prototypes are no longer made on your laptop?

Most software factory demos right now follow the same pattern: a Slack message or ticket triggers a coding agent in a CI-like pipeline, and a pull request comes out the other end.

That works for a demo, and it is useful for isolated tasks. As a mental model for how a team builds software, it is too narrow. If you treat a software factory as CI/CD with an agent in front of it, you mostly automate the same handoffs and delays your organisation already has.

## What CI/CD left local

For decades, we only ever centralised integration and deployment. The actual craft stayed local: code on laptops, interface work in Figma, scope in tickets. The pipeline sat at the end of that chain and waited for the team to drop finished work into a queue.

A software factory changes that split. It moves parts of every role’s work into one shared system.

Once you move past “ticket in, pull request out”, the factory no longer stays inside implementation. You still need solid systems engineering in the middle (isolated sandboxes and reproducible runs), but the same system also reaches into clarifying intent before work starts and into rollout and telemetry afterwards.

## Conway’s law moves up a layer

In 1967, Melvin Conway made an observation that software architecture still runs into: organisations design systems that mirror their own communication structures. Martin Fowler’s summary of Conway’s law is usually read as a warning about microservices and org charts.

A software factory is a system people design, too, so Conway’s law applies to it just the same. The communication boundaries among the people who build the factory show up directly in its workflows and checks.

If engineering builds the factory alone, the factory reflects engineering’s boundaries. Work starts when a ticket enters the queue and ends with green tests and a pull request, which keeps the old handoff model intact. Product and design end up using the factory from the outside, submitting inputs and waiting for outputs. Existing silos do not disappear; they become part of the tooling.

Stefan Tilkov made this two-way constraint clear in his talk “Software Architecture, Processes, Organization and Humans”:

“If the organization is fixed, that limits your architectural choices. And the reverse is true as well: if the architecture is fixed, that might limit what you can do in terms of organization.”

The reverse is true for a software factory as well. When the whole product team designs it together, along with the domain and compliance people who own risk in regulated environments, they have to agree on what “good” means for an autonomous run: which domain rules apply, and which trade-offs are acceptable. Building the delivery system together brings those roles back to the same product decisions instead of keeping them split across separate tools.

That does not mean one giant corporate factory for the whole company; Stefan Tilkov warned about the perils of centralisation for good reason. The shared line belongs at the level of a product team or domain, not as a new central bottleneck. In fact, a good software factory should have terroir: it should show where it came from. The runners and sandboxes are becoming interchangeable; the domain rules and product judgement of a specific team are what make the factory worth having.

## When daily work moves off your laptop

Engineers ran into this shift first, as agents started writing code they used to write themselves. Last week, Joe Masilotti shared a Reddit comment about this:

“You are a software engineer, you engineer software, you are not a code monkey. … We raised a generation of people too caught up in their own egos that they confuse the essence of themselves with the toolset they spent time learning. You learned that to make software; so make software.”

That applies well past engineering now. The familiar daily artefacts of product and design (specs, prototypes, and user flows) are migrating into the factory too.

In September, I wrote about approaching the software factory as a product team and why I still care deeply about staying in contact with the material. For me, that isn’t nostalgia. Getting my hands on the work is how I notice when something feels off.

We do not lose contact with the material; the material changes. Instead of working directly on single files or static mockups, we work with running product variants and with the delivery system that produces them.

That affects every role, not just engineering. Once part of your work runs through the factory, fixing faulty output by hand every week does not scale. The alternative is to improve the shared delivery system together so those errors stop happening.

Take a typical corporate design system. Most of them were written as loose guidelines for humans, leaving wide room for interpretation. Hand that to coding agents and you immediately end up with views and subviews where spacing drifts and components stop lining up. Teams that did their homework years ago with modular design systems and strict sizing scales have a huge head start here, though even those systems get stress-tested harder by agents than they ever were by humans. A designer’s job shifts from fixing individual screens by hand to tightening that system, and putting automated design checks in place, so the factory stops drifting.

## A learning sociotechnical delivery system

A better name for what we’re building is a learning sociotechnical delivery system.

Every R&D organisation before AI was already a sociotechnical delivery system in the broad sense. CI pipelines and issue trackers were technical parts of delivery, too. Human judgement on product and design stayed outside those systems, in people’s heads and in Slack threads.

Now, the delivery system itself carries and executes that craft. When something goes wrong, or when a team finds a better way to judge quality, the lesson does not die on a Miro board. It enters the repository as versioned, tested changes to the shared setup (the rules, skills, and evaluations) and gets pruned again when newer models no longer need a workaround.

That improvement is not automatic. We do not have recursive self-improvement yet; humans and agents still change the factory step by step when something fails. (Last week I wrote down thirteen principles for how to run that loop in practice.)

Slack triggers and background coding agents are easy to wire up. Whether a software factory helps depends on who designs it and whose judgement goes into its checks. If only engineering builds it, the factory reproduces existing silos in code and tooling. If the product team builds and maintains it together, the delivery system can improve along with the product.
