# Software Factories Should Have a Low Output Volume (Goedecke)

Sean Goedecke argues that the software-factory debate has its target metric backwards: an agentic system automating the whole engineering loop should optimise for the *right* small diff, not a torrent of PRs, with heavy internal generation and a low external output volume.

---

Most factory discourse assumes volume is the headline change — how do we review 1000x the PRs, automate gardening, build tooling for the flood. Goedecke's move is to ask where the demand would come from. High-impact features in his career were ~2,000 lines; bugfixes were a line or two. Once migrations are done, "is there really thirty million lines of code worth of useful work to do every day?"

## Key quotes

> **I don't see why we'd want software factories to produce a billion lines of code a month**.

The central inversion. Volume is treated as the factory's victory condition in most discussion; Goedecke treats it as a failure mode. Worth noting this is a *demand-side* argument, not a capability one — he isn't doubting that factories could ship volume.

> Good products are typically not the products with the highest volume of features. They're the products with a small, carefully-curated set of features, each of which is highly polished.

And the bottleneck that curation runs through is judgement: "taste, design, a sense of what the user cares about, good judgement". He could always have written more features; he didn't because the goal was a good product.

> My ideal software factory would (under most circumstances) produce one small PR a day, but that one PR would be *actually good*.

The concrete prescription: generate heavily *inside* the loop, iterate, and emit a small targeted diff. This quietly relocates the factory's work from generation to selection — which is to say, from the part agents are superhuman at to the part that still runs through human or modelled taste.

## Themes

#concept #pattern — internal generation vs. external volume; selection as the real bottleneck; the exception carve-out for megaproject rewrites and greenfield work, against a background of "careful stewardship of successful projects".

## Analysis

This is a refreshingly cheap-to-state argument that most factory writing never bothers to make. The 1000x-PR literature (review-at-scale lanes, seven-of-seven reviewer gates, dark factories) is almost entirely about *handling* volume; Goedecke points out that nobody defended wanting it. That said, his case leans on his own career anecdotes in mature codebases — the strongest counterexample is the one he concedes: greenfield and rewrite work, where volume genuinely is the product. The unsettled question is the boundary: as factories get cheaper, the marginal megaproject (rewrites, disposable tools, bulk migrations) keeps expanding, so "one good PR a day" may describe the steady state of a mature product, not the interesting frontier. There's also an unstated tension: a factory that iterates internally until it finds the *right* diff is spending tokens on search — which is volume, just not shipped volume. His thesis is really about where the volume should live, not whether it should exist.

Still, as a counterweight to volume-maximalist factory discourse, it lands. If the bottleneck is taste, then the factory's output metric should be diff quality per human-attention-minute, and everything downstream (review tooling, gardening automation, PR flood dashboards) is optimising the wrong variable.

## Related

This sharpens [[Stop Building Software Factories (Justin McCarthy)]], which also divides factory work from non-factory work but by brownfield/greenfield promise-keeping rather than output volume — Goedecke's stewardship exception is nearly the same cut made from a different angle. It nuances [[Software Factories, Light and Dark]]: the dark-factory thesis is explicitly a comprehension-debt machine running at high volume, and Goedecke's "one good PR a day" is the strongest single-sentence rebuttal to that default. It supports the practice in [[Slowing Down in the Age of Coding Agents]] with an economic argument — slow is not a virtue, it's what selection costs. And it complicates [[Human Attention Is the Last Bottleneck (Yegge)]]: if attention is the inelastic constraint, low external volume is the rational factory design, not a limitation of the technology.

---
*Sources: [[raw/software-factories-should-have-a-low-output-volume]], [[summary/software-factories-should-have-a-low-output-volume]]*
*Last updated: 2026-12-13*
