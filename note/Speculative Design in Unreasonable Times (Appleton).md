# Speculative Design in Unreasonable Times (Appleton)

Maggie Appleton's LGTM talk (GitHub internal design conference) argues that with agent capabilities compounding faster than design cycles — 4-minute tasks to 40-hour autonomous tasks in three years, 725x cheaper cognition in 18 months — every designer needs a speculative scout mindset: collect weak signals, trace second- and third-order effects, play ideas to extremes, and state falsifiable theories in public. She then applies the method to three GitHub Next theories, each embodied in a prototype: complex problems need *thick* interfaces beyond chat (Chopin, multiplayer planning with decisions as first-class cards); we must graduate out of babysitting individual chat threads via the orchestrator pattern (Hive, a notch-dwelling chief-of-staff agent surfacing only decision cards and proofs); and software becomes malleable enough that everyone gets their own version, built on a minimal extensible core.

---

## Key quotes

> "Any design ideas that we have today, anything we are trying to prototype or pursue, is anchored on today's capabilities, and those have a very short shelf life."

The thesis in one sentence. Most product design is implicitly a bet that today's constraint set persists; at current compounding rates that bet expires before the roadmap does.

> "Abundant intelligence changes what people can want in the first place." (quoting Venkatesh Rao)

The early-capitalism analogy is the talk's best move: aristocrats thought wealth was a fixed pie peasants would waste on tea and sugar. Everyone assuming demand for intelligence is bounded is making the same error. This quietly demolishes the "no one needs that much compute" school of scepticism.

> "I think one of the worst mistakes we're making right now is that we show humans and agents essentially the same interfaces. ... Agent labor is cheap, so we should spend that cheap, abundant labor constructing rich layers of translation designed for humans."

This is the most important design claim in the piece and the most contrarian. The industry consensus is to make UIs the agent can read; Appleton inverts it — the agent reads anything, so spend its labour on interfaces that maximise *human* reasoning. The agent is "not the prioritized party in this interaction. We are."

> "The wrong way to understand a system is to talk about it and to describe it. The right way to understand it is to get in there and model it and explore it. And you can't do that in words." (quoting Bret Victor)

She anchors the anti-chat argument in the direct-manipulation lineage, and her examples are well chosen: Elicit's systematic-review tables, AlphaFold, Jacob Collier layering thousands of voice clips in Logic Pro. None of these tasks is a linear conversation, and no amount of rich widgets inside a chat bubble changes chat's linearity.

> "You're predicting the future, but you're also influencing it. Name a trend clearly and you can speed it up and funnel more energy towards it."

The honest, slightly uncomfortable admission that public theorising is soft power — her own "Home-Cooked Software" talk and the Gas Town analysis both funnelled effort at futures she wanted. Prediction and promotion are the same act here, and she doesn't pretend otherwise.

## Themes

#concept — speculative design as operational practice, not art-world provocation; weak signals, n-th order effects, Brutethink metaphors
#pattern — thick vs. thin interfaces; the orchestrator pattern; malleability-first architecture (minimal core, everything an extension)
#person — Maggie Appleton; Venkatesh Rao; Bret Victor

## Analysis

The talk's real contribution is treating design-for-exponential-change as a *skill with exercises* rather than a mood. The weak-signals section is unusually honest for a conference talk: "you do need to be on X and Hacker News because that is where the news is" — a claim most design leaders are too embarrassed to make. And the toolkit is falsifiable-by-design: state a theory that could be proved wrong, back it with data, publish it.

The three theories vary in strength. The anti-chat argument (theory one) is the strongest and best evidenced — the Elicit/AlphaFold examples are genuinely dispositive for a class of tasks, and the "thin interfaces for humans and agents alike" diagnosis explains a real, visible failure: planning with an agent as an endless multiple-choice quiz ending in a wall of text you must rubber-stamp. Theory two (orchestrators) is the least spicy, as she admits — it's now the consensus pattern — but the Hive detail about *decision cards and proofs* as the only surfaced artifacts is a genuine refinement: it's an attention-economics argument, not a topology argument. Theory three (malleability) is the fuzziest — "everyone gets their own version" has been the extension-market promise since VS Code — but her ADE-market observation (everyone rebuilding custom control planes because Copilot/Claude/Codex don't fit their working style) is a sharp empirical read of the current gold rush.

Worth flagging the conflicts of interest, which she half-acknowledges: every theory conveniently matches a prototype her team is shipping, and the METR/Epoch charts are the standard exponential-optimist canon. The 40-hour agent figure is a median-of-benchmarks extrapolation, not a promise about your codebase. But this is exactly what her own method prescribes — named, falsifiable theories in public — so the theories can be argued with on their merits, which is more than most strategy decks offer.

The closing question — "how can you build environments for people to think better, higher-quality thoughts in?" — is the whole talk compressed, and it deliberately reframes agent UX away from throughput and toward cognition quality.

## Relations

This talk is the explicit lineage-source for [[Gas Town's Agent Patterns]] — Appleton credits that piece with clarifying where agentic development was headed, and her Hive orchestrator theory is the designer's elaboration of the same orchestrator thesis, adding the deck/decision-card UX that Gas Town doesn't cover.

It strengthens [[Optimizing for Decision Points]] from the design side: Simister argues workflows should surface taste-sensitive decisions; Appleton builds the actual artifact (Chopin) where decisions are extracted from chat into attributed, first-class cards — the same leverage-points logic rendered as product.

It nuances [[Human Attention Is the Last Bottleneck (Yegge)]]: Yegge treats human attention as the inelastic constraint from the factory side; Appleton accepts the premise but makes it a *design* requirement — Hive's deck exists precisely because attention is the scarce resource, and only decisions and proofs deserve it.

It extends [[Ask for What You Want (Robin Sloan)]] — and her own earlier home-cooked-software talk — into the malleability theory: Sloan's personal software built by agents for one person is the endpoint of Appleton's "everyone gets their own version," here argued as a general product principle rather than a personal practice.

---
*Sources: [[raw/unreasonable-times]], [[summary/unreasonable-times]]*
*Last updated: 2026-12-13*
