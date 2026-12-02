# Human Attention Is the Last Bottleneck (Yegge)

Steve Yegge's 2026-12-02 status update on a year of running software factories daily: the factory has stopped being infrastructure and become a staff, and the binding constraint on the whole system is now his own attention — a several-hundred-item backlog of work beads blocked on him, closable at ~20/day. His prediction: factories fade into the background as models improve, everyone runs a personal "entourage" of agents, and agent-to-agent interaction becomes the default way people deal with each other.

---

Yegge's credibility here is practice, not speculation: six factories in a year, five burned down, half a trillion tokens, dozens of Fable-class agents operating a real 20-year-old game with a live community. The thread has two movements. First, the familiar Bitter Lesson argument sharpened: Skills, merge queues, tickets, workflows, deployments — "all that crap is going to be handled by your agents," and the SDLC will be "Bitter Lesson'ed into the models" for everyone but the crazy-largest companies. Second, the genuinely new observation: as the factory got more efficient, it got blocked *more* — on him. Every other bottleneck dissolved; attention didn't.

---

## Key quotes

> when all other constraints disappear, the only constraint remaining is human attention. As your factory gets better and better at implementing whatever you ask for, counterintuitively it gets blocked more and more often. On you.

The thesis, stated with the inversion that makes it interesting: efficiency *increases* blockage on the human, because the machine outruns everything except the one resource that doesn't scale. This is the fleet-operator's empirical version of what essayists have been arguing from first principles.

> You're the IT/DevOps team for your agents.

The most concrete and least glamorous category in his cluster analysis of blocked beads: run this command, create that account, rotate this credential, register it over there. Agent fleets don't eliminate ops work; they *concentrate* it onto the one human, in a form no harness can automate away yet.

> Factories are converging into being just a staff, a team, an entourage. It's your private army.

His rename of the software factory — and a pointed claim that infrastructure vendors are building for a vanishing layer. "Infrastructure has a limited shelf life" is a direct shot at the SaaS startup wave building factory plumbing.

> "I'll have my people talk to your people," a running gag in the 1980s, will become a reality in 2027, where everyone interacts through their agents. Horrific? Maybe, but get used to it.

The extension beyond work: entourages negotiating with entourages, including his own finance agent flooding his accountant with billable "Emails to Bat." His prescription is mutual pacing — use agents to defend your attention *and* to throttle your own agents so they don't overwhelm others.

> They are strong scaffolding for weak models.

The epitaph he writes for his own invention. The factory is not the product; it is a temporary crutch that recedes as models improve, leaving "conversations and steering."

---

## Analysis

The thread is strongest where it is most specific. The cluster analysis of *why* beads block on him — hands-on-keyboard ops, taste gates, accountability gates — is a real taxonomy of human residue in an agent fleet, and the accountability category is the one most tooling discussions skip: agents that *refuse* to act without approval are correct, and the cost of that correctness lands entirely on the human. His numbers are falsifiable and damning of the "fully autonomous" narrative: ~20 decisions a day against a six-week clearing time, with new beads arriving continuously.

It is weakest where it is most oracular. "Infrastructure has a limited shelf life" and "everyone will have an entourage in 2027" are predictions from a man with a financial and reputational stake in the entourage future, delivered half-dead from exhaustion. The claim that Skills and the whole SDLC vanish behind the curtain in two years is a Bitter Lesson bet, not an observation — harness layers have repeatedly survived model generations that were supposed to obsolete them. And the entourage-to-entourage future assumes coordination costs stay low; his own accountant story is evidence they don't.

Still, the core move — naming attention as the inelastic resource once everything else becomes elastic — is the right abstraction, and it converts "more agents means more humans" from a paradox into an accounting identity. It also quietly indicts his own product category: if factories are scaffolding, the factory-builder market is building for weak models.

## Connections

This deepens [[Software Factories and the Five Horsemen (Steve Yegge)]], his earlier talk: the "more agents means more humans" conclusion now has a mechanism (attention as the non-elastic resource) and a full year of operating data behind it, and the five horsemen have collapsed into one — attention. It confirms [[We're Always Limited by Attention]] from the fleet-operator side: Manickam argued attention binds the business on both producer and consumer sides; Yegge independently finds the same constraint inside his own factory and predicts agents will be drafted to defend it. It nuances [[The Bitter Lesson Ate Your AI Factory (Zmievsa)]]: Yegge agrees factories are scaffolding, but his six-burned-down-factories log is evidence *for* the churn Zmievsa documents, while his "the SDLC gets absorbed into the models" timeline is far more aggressive than Zmievsa's. And it speaks to [[Gas Town After 10,000 Hours of Claude Code]]: Hartcher's complaint that delegation removes visibility is, in Yegge's framing, the price of the entourage model — Yegge has simply decided the trade is worth it, and now pays in attention instead of visibility.

#concept #person #pattern

---
*Sources: [[raw/2127977854944288923]], [[summary/2127977854944288923]]*
*Last updated: 2026-12-03*
