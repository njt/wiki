# We Are Entering the Software Singularity (Cherny)

Boris Cherny, the creator of Claude Code, declares a phase shift: prompting AI has dropped the friction of building software by another order of magnitude, and we are entering the "software singularity" — the point at which software becomes faster to build than to plan. It is a first-person status report from the most accelerated workplace in the industry, and a definition that is deliberately narrower than the classic singularity.

---

## The three eras of friction

Cherny plots programming history as falling *friction* — what economists would call transaction cost — between what a person wants and what a machine does:

> "Machine code and assembly (1948–1957) / High level languages (1957–2024) / Prompting AI (2024–present)"

The high-level-language transition is his template for what's happening now: less keystroke cost, less specialised education, more programmers, more software, and a world reorganised around the stuff. The prompt is just the next rung on the abstraction ladder — "it turns out that it's English (or Japanese, or Spanish, …)."

## The insider numbers

What makes this essay worth ingesting is not the thesis (widely pre-figured) but the provenance of the numbers:

> "When Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic. Fifteen months later, it wrote more than 80%. Today it's nearly 100%, and I haven't written a line by hand in over a year."

Plus: task length up from ~50 minutes (March 2025) to 30–40 hours; one engineer outputting what 10–100 did two years ago; Google's AI code share tripling to three-quarters in ~18 months. These are self-reported and unfalsifiable from outside, but they come from the person whose tool defines the category — a data point of one, from the peak of the curve.

## The moved bottleneck — and the confession

> "most of the work it takes to build software is no longer the coding; rather, it is *articulating* what should be built: the product problem, the high level system design, the process for verifying assumptions."

This is the essay's substantive core and it quietly contradicts its own triumphalism. Cherny admits the residual slowness is coordination, non-engineering functions, and — crucially — that "it still requires significant human effort to steer the model to produce the correct code." He shipped a bug that made Claude "forgetful for two weeks" past every human and automated check; only the *next* model release caught it. That anecdote is doing more honest work than the singularity framing: quality control is still hostage to model improvement cycles.

> "It is becoming harder and harder to see what is ahead because by the time we can imagine it, we can simply build it."

Roadmaps at the Claude Code team collapsed from 4–6 months of runway to none: goal-setting replaced long-term planning. Planning hasn't died, it has been compressed to the horizon of the next model release.

## The definition

The singularity he names is explicitly narrow: "It doesn't require machines smarter than we are, only ones that can turn an idea into working software faster than we can decide what comes next." That's really a statement about the *planning* side becoming the binding constraint — which makes the essay a demand-side document, not a supply-side one.

## Take

Opinionated reading: this is a manifesto written from inside the feedback loop, and it should be read as such. Cherny is simultaneously the author of the phenomenon and its beneficiary; "nearly 100%" is a claim no outsider can audit, and Anthropic has obvious incentives to broadcast it. The strongest parts are the confessions embedded in the triumph: the two-week forgetfulness bug, the steering effort he "struggles with," the coordination slowdowns that models don't touch. Strip the branding and the essay says something more modest and more interesting than "singularity": coding stopped being the constraint, and nobody has yet built the institutions — review, planning, coordination, imagination — for a world where it isn't. The singularity is real as a *felt* experience; whether it survives contact with maintained systems at scale is exactly what the rest of this wiki documents.

## Themes

#concept #person #essay

## Related

- [[Human Attention Is the Last Bottleneck (Yegge)]] — Yegge's year-end report lands on the same endpoint by a different route: Cherny's "faster to build than to plan" is Yegge's "human attention is the last inelastic bottleneck," and this essay strengthens that page with an insider's articulation-first framing.
- [[The AI Productivity Paradox]] — Cagan's counterweight: Cherny claims 10–100x engineer output, while Cagan argues output without a product model doesn't become outcomes; Cherny's own admission that coordination, not code, is the residual constraint is the bridge between the two.
- [[What I Believe About the Future of Software Development]] — Ball's September 2026 predictions ("most bugs are 'you asked for the wrong thing' bugs") anticipate exactly the articulation-bottleneck Cherny names; this essay complicates Ball by showing the prediction already true at the centre of gravity.
- [[The New Software Lifecycle]] — Osmani's map of uneven SDLC compression (implementation collapses, architecture stays human) is the more measured version of Cherny's phase-shift claim; Cherny nuance it with the roadmap-collapse data point.

---
*Sources: [[raw/software-singularity-html]], [[summary/software-singularity-html]]*
*Last updated: 2026-12-24*
