# Decoupling Software Experts from Domain Experts (Greenflagged)

An essay arguing that agents have made it possible, for the first time, to split the two kinds of expertise software has always demanded: knowing how to build and operate software, and knowing the domain the software serves. Domain experts can now prototype with agents themselves; experienced developers productionize and operate what they produce.

---

The author's framing starts from a career confession: nobody was paying them to "write code" — they were paid to solve business problems, which meant mastering two curricula at once. The software stack (local setup, databases, frontend, backend, DevOps, cloud, distributed systems) plus the domain, illustrated by six years in digital gift cards where they had to learn accounting rules well enough to design a database that did proper bookkeeping. The running example is bowling scoring: "Greek Church," "Big Four," PAP, axis tilt — terms no developer could implement without a bowler teaching them.

The claim is that agents break this coupling. A bowling expert who can barely use a computer can now work with an agent in a tight loop and get a working personal score-tracking app — and, critically, the prototype survives. The old advice to throw away the first version "has never really been an economical decision to make"; it just got refined and morphed. Agentic iteration makes refining the prototype the economical path.

The essay's sharpest move is distinguishing complexity from value. Gravity doesn't change; bowling stays simple; a basement tracker is trivial code delivering real value. Scaling to a chain of 20+ centers adds sync, race conditions, timezones, and data volume — "more users and data means more complexity, but doesn't necessarily add more value to each individual's experience." The resolution is a division of labor: the prototype becomes a specification, and the experienced developer plans, architectures, and makes it last, with change requests validated by the domain expert before the system is modified.

---

## Key quotes

> "I was being paid to solve business problems, which required me to understand the domain in which the business operated."

The premise, stated as a hard-won realization. The whole essay rests on the two-curricula framing: software expertise and domain expertise were bundled into one job because the communication cost between them was prohibitive.

> "More users and data means more complexity, but doesn't necessarily add more value to each individual's experience."

The cleanest line in the piece. It inverts the usual assumption that scale justifies itself: the complexity gradient is driven by deployment scope, not by domain depth or user value. A simple app distributed across a whole company is a force multiplier whose complexity lands on the operator, not the user.

> "A working prototype becomes a software specification that can be planned, architected, and made to last by an experienced developer."

The prescription. The prototype stops being throwaway scaffolding and becomes the requirements artifact — the domain expert's working software *is* the spec. This is [[Specifications as the Product]] with the roles flipped: the spec is produced by the least technical person on the team, verified by running it rather than reading it.

> "Working software (as verified by the domain expert) is the measurement of success."

A redefinition of done. The verification authority migrates from the developer (who knows the code) to the domain expert (who knows whether the behavior is right) — which only works because the expert can now run the thing themselves.

## Themes

- #concept — the software-expert/domain-expert decoupling as a structural change in who does what
- #pattern — prototype-as-specification: working software handed upstream as the requirements artifact
- #concept — complexity ≠ value; deployment scope, not domain depth, drives the difficulty curve

## Analysis

The essay is right about the direction of travel and honest about the hard part. Most "anyone can build software now" writing stops at the demo; this one insists the demo is the *beginning* of the developer's job, and locates the developer's new value in graduation to production — sync, races, timezones, operations. That's a more defensible position than the pure-disintermediation take, and it matches what field reports keep finding: the bottleneck migrates, it doesn't vanish.

Two things it underplays. First, the handoff from prototype to specification is where the discipline lives, and the essay waves at it in one sentence. A prototype that "becomes a spec" carries silent decisions — the domain expert's accidental assumptions baked into agent-written code — and nobody has signed off on them. Second, "an experienced software operator or two can operate many simple applications" is doing a lot of load-bearing work: the fleet-of-simple-apps org model is plausible but has a failure mode where the operator inherits systems whose domain logic they don't understand, because the decoupling that made building cheap also made comprehension cheap to skip.

Where it strengthens the wiki: this is the user-side complement to [[Lead User and the Machines That Build Machines]] — Feld's user-manufacturer boundary dissolving into a prompt, argued here from the practitioner's chair with a concrete economic mechanism (prototype cost drops until domain experts pay it themselves). It nuances [[The Year of Internal Tools]], which documented the same phenomenon from the tooling team's side; here the prototype comes from the domain side and the productionization handoff is made explicit. And it gives [[Specifications as the Product]] its most radical case: a spec that is a running system, validated by the least technical reader.

---
*Sources: [[raw/2026-12-22-decoupling-software-experts-from-domain-experts]], [[summary/2026-12-22-decoupling-software-experts-from-domain-experts]]*
*Last updated: 2026-12-25*
