# The Uberization of Software

An economic essay arguing that AI coding agents are doing to software engineering what ride-hailing did to taxi medallions: removing a supply cap that silently paid the middle of the market, causing total output to boom while commodity practitioners' rents collapse — with value migrating to the platform/take-rate layer and to a high-trust upper tier.

---

## The argument in one paragraph

The 1937 Haas Act capped NYC taxi medallions; the cap created scarcity rents that made medallions into million-dollar retirement plans. Ride-hailing removed the cap and, counterintuitively, *boomed* total ride volume — yet medallion values fell over 80% and driver earnings cratered. The lesson: demand growth caused by shattering a supply bottleneck does not enrich the incumbent suppliers; it redistributes the surplus to whoever controls dispatch (the platform). The essay's move is to map this onto software: the informal medallion was years-long technical fluency, and agents are shattering it. Code volume explodes (17.9B pushes, >40% of PRs agent-started per Octoverse 2026) while software job postings sit below pre-pandemic levels, new-grad hiring collapses to 7% of Big Tech intake, and 22–25-year-olds in AI-exposed jobs show a 19% employment shortfall. What survives is a K-shaped split: commodity ticket-execution on the bottom arm; architects, verification designers, and accountable owners on the top arm — the software equivalent of the chauffeur business Uber and Lyft had to *buy* because spot algorithms couldn't replicate trust.

---

## Key quotes

> "Total rides skyrocketed after Uber arrived. Coal tonnage skyrocketed in Victorian Britain. Volume tells you how big the pipe gets. Market structure determines who keeps the margin."

This is the essay's sharpest correction to the Silicon Valley reading of Jevons paradox. Nadella's "Jevons paradox strikes again" tweet treats rising consumption as rising prosperity for incumbents; the taxi data shows consumption can surge while incumbents are wiped out.

> "Anyone whose career or business model still relies on the old scarcity of getting code written at all is holding a medallion in 2014."

The thesis in one line, and the essay's real warning: the middle of the software market — thin SaaS wrappers, hourly dev shops, ticket-takers — is priced off a scarcity that is evaporating, not off the value they create.

> "Companies cutting new-grad intake to 7 percent of hires are boosting short-term productivity while starving their future senior bench."

The apprenticeship gap is the essay's most original concern: senior judgment is scar tissue from junior boilerplate work, and nobody is funding that training pipeline anymore.

---

## Themes

#concept (scarcity rents, Jevons paradox, K-shaped labor splits) #pattern (the medallion collapse as a template for skill premiums) #tool (coding agents as the cap-shattering technology) #person (the accountable owner as the surviving role)

---

## Critical take

The strength of this piece is that it is *not* another "AI will replace programmers" essay. It is a market-structure argument, and the taxi evidence is unusually well sourced — real trip data, medallion auction records, the Parrott/Reich pay study, the $476M medallion relief program. The mapping is rigorous about *which* jobs die: not coding itself, but the specific income stream that attached to the friction of producing code. The chauffeur analogy is genuinely illuminating — the fact that Uber paid ~$110M for a chauffeur network twelve years after disrupting taxis is the strongest possible admission that trust and accountability don't commoditize.

Where it's weaker: the mapping is asserted more than proven. Taxi dispatch was a two-sided platform with network effects and a take rate; the "dispatch layer" of software (frontier labs, inference, harnesses) collects its rent differently — token spend is more like a metered tax than a per-trip cut, and the platforms here are also the ones creating the supply. The K-split labor evidence (Canaries in the Coal Mine) is contested in the literature, and the essay leans on it without much hedging. The apprenticeship-gap diagnosis is the best part, and the essay offers no solution — which is honest, but leaves the reader with a problem statement rather than a playbook.

## How this connects

- Strengthens [[Unit Economics of AI Software]]: it grounds the unit-economics story in a historical template — the medallion collapse explains *why* booming code volume and shrinking software employment can coexist.
- Nuances [[Tokens Too Cheap to Meter]]: this essay complicates the Jevons-paradox optimism; cheap intelligence does mean more consumption, but "more volume" and "who keeps the margin" are different questions.
- Complicates [[The Economic Paradox of AI-Generated Software (Shaalan)]]: the taxi/chauffeur K-split gives the disposable-code economics debate a sharper tier structure — the bottom arm loses scarcity rents, the top arm collects a trust premium agents can't commoditize.
- Related: [[Who Maintains the Code Agents Write (arXiv Empirical Study)]] — the empirical finding that agent code gets half the maintenance support of human code adds a wrinkle the essay doesn't consider: cheap code still needs someone accountable for it.

---
*Sources: [[raw/the-uberization-of-software]], [[summary/the-uberization-of-software]]*
*Last updated: 2026-12-03*
