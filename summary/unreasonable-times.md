---
url: https://maggieappleton.com/unreasonable-times
title: "Speculative Design in Unreasonable Times"
author: Maggie Appleton
date_fetched: 2026-12-13
date_published: 2026 (LGTM, GitHub's internal design conference)
topics:
  - agent-architecture
  - ideas-and-culture
---

Maggie Appleton's talk at LGTM (GitHub's internal design conference) argues that when AI capabilities shift faster than design cycles, every designer — not just labs teams — needs the habits of speculative design: collecting weak signals, tracing second- and third-order effects, structured idea-play, and stating falsifiable theories in public.

The opening is empirical whiplash: METR's task-length data (4-minute tasks three years ago to 40-hour autonomous tasks now), 725x cheaper cognition per dollar in 18 months, output speed up 5.5x. Her framing, via Venkatesh Rao's "Cognitive Mercantilism," is that abundant cheap intelligence changes what people can *want* — like early capitalism, we assume demand for intelligence is fixed when it isn't. Any design anchored on today's limits has a short shelf life.

The practical toolkit is half the talk: collect weak signals (toys, arXiv papers, hot takes) and *conclude* from clusters of them, not just scroll past; ask what-happens-next twice (agents as primary web browsers → CAPTCHAs die → web economics and machine-first site design); invert assumptions, decompose a system into one variable (can an agent tactfully forget? can an OpenClaw be subpoenaed?), maximise *and* minimise, and apply random metaphors ("Brutethink" — agent seasons, a Royal Mail for agents). Then commit theories to words in public, which she calls a form of soft power: naming a trend speeds it up.

The second half applies the method to GitHub Next's three live bets, each with a shipped prototype:

1. **Complex problems need thicker interfaces than chat.** Chat is linear, low-stakes, and can't branch, iterate over huge data, or intertwine collaborators. She cites Elicit's literature-review tables, AlphaFold, Jacob Collier in Logic Pro. Quoting Bret Victor: you can't understand a system in words. Her sharpest line: showing humans and agents the same thin text interfaces is "one of the worst mistakes we're making" — cheap agent labour should be spent building rich translation layers for *human* understanding, because the human is the prioritised party. Prototype: **Chopin**, a multiplayer planning document wired to a repo where decision models extract decisions from chat into first-class cards with attributed authorship.

2. **Graduate out of managing individual chat threads.** The orchestrator pattern (chief-of-staff agent → project leads → task threads → triggered specialty agents) liberates humans from thread babysitting. Prototype: **Hive**, an ADE whose orchestrator lives in the Mac notch and surfaces only decision cards and proofs on a "deck" — showing humans only what needs human attention.

3. **Software becomes malleable enough for everyone to have their own version.** Pre-baked software will stop being acceptable; agents finally make change-as-easy-as-use possible. Hive is built malleability-first — a minimal core where harnesses, computer use, dictation are all extensions, "a similar philosophy to Pi."

Closing question: how do you build environments for people to think better, higher-quality thoughts in — for hard decisions, huge agent-output volumes, and collaboration from the start.
