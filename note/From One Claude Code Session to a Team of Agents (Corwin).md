# From One Claude Code Session to a Team of Agents (Corwin)

RJ Corwin's year-long transcript traces a solo hobbyist's path from one cozy nightly Claude session to a "Pod" of 10–11 agents on borrowed hardware doing 7–8 merged changes a day — and lands on the frontier everyone else is hitting: agents ship features, but can't tell whether the game is fun.

---

The story is organized by model releases, each one unlocking a capability and a new problem. Early Claude Code needed hand-holding; the "I'm done" problem (models trained to end turns, not finish features) produced **Cook**, a loop-until-verified tool that HN loved. Fable 5 could go do a thing *and organize parallel workers itself* — Corwin's test was pointed: he had Opus 4.5 and Fable 5 review each other's campaigns, and Opus "read a little bit of documentation and given it a passing grade. It didn't even play the game," while Fable built a whole suburb (cars driving sideways included) and failed Opus honestly while crediting its better cutscene timing. Infrastructure followed capability: Mac mini + Lima VM, tmux orchestrator-and-workers, ngrok for phone SSH, Buzz (a Slack-alike) for mobile check-ins, then dusty laptops and NVIDIA Nanos joined as interchangeable workers via that same server. At 4–5 workers the Mac mini ran out of memory; the fix was architectural, not a bigger box.

Then the interesting inversion: rather than fixing his bespoke Buzz client, he bet the models were good enough to use **real Slack** and wrote **Catbox** to wrap ACP-speaking agents as Slack apps, with a JEV decision layer deciding whether to wake an agent. He immediately doubts his own addition: "I don't even know if that part is necessary. They're pretty good at handling the noise." The final piece was external — voice mode plus Slack, so sprint planning happens on walks and the scarce hour at night goes to playtesting. Which surfaces the real bottleneck: "It works on paper. It's not fun. The game sucks. Or at least it's starting to suck less." His fix is elegant — the Pod ships **in-game sliders** alongside each feature, and he exports tuned values back as a QR code screenshot.

---

## Key quotes

> "These were still chatbots we'd shoved into a coding harness. They were trained to end a turn in a conversation, which is a lot different from finishing a feature."

The cleanest statement of the turn-completion vs. task-completion gap, and the diagnosis behind Cook. The verification loop it introduced — *another Claude session* confirms done — is the same pattern later formalized everywhere; see [[Agentic Verification]] and [[Poor Man's Loop Engineering]].

> "When I looked at what it actually did to review Fable's campaign, it had read a little bit of documentation and given it a passing grade. It didn't even play the game."

A one-paragraph empirical refutation of review-by-reading. Fable's review wasn't better because it was smarter but because it had tools to *run* the thing it was judging. Reinforces the ground-truth argument in [[Agentic Verification]].

> "With earlier models, you had to build a lot of workflow and guardrails around that. Now an orchestrator could send three agents off to build three features in parallel, integrate them, and keep going. This was the first one that was smart enough to organize the work itself."

This is the Bitter Lesson pattern in miniature: scaffolding built for last year's model becomes cruft. His own JEV decision layer in Catbox is admitted scaffolding of exactly this suspect kind.

> "It works on paper. It's not fun. The game sucks."

The most quotable line, and the most important. After a year of agent-driven throughput, the bottleneck migrates to taste — exactly the "human judgment stays where verification is cheap for humans only" claim of [[Software Factories, Light and Dark]] and the decision-point framing of [[Optimizing for Decision Points]]. His slider-plus-QR trick is a concrete mechanism for surfacing taste-sensitive constants.

> "As far as the agents are concerned, they don't care if they're running on the Mac mini, on an old dusty laptop, or on one of the NVIDIA Nanos."

Agents don't care about hardware provenance; the coordination bus (Slack) becomes the machine. Homelab-factory kin to [[Self-Hosted Sandboxed Agentic Software Factory]] and [[Domenic Denicola's Agentic Coding Setup]].

## Themes

#concept #pattern #tool #person

## Opinionated take

This is the best firsthand account I've seen of the *scale at which the solo practitioner now operates*, and it's honest about the costs: he stopped livestreaming because waiting for models was boring, he bought a second machine because his laptop was occupied, he hit usage limits and memory ceilings and solved each with plumbing rather than prompts. The narrative arc — Cook → Fable → tmux → Buzz → Catbox → voice — is a case study in scaffolding obsolescence: every layer he built exists because the previous model couldn't do something, and several he admits he probably doesn't need anymore. That said, the piece is a personal vlog, not an evaluation; the "eight PRs a day" numbers are unaudited, and the QR-code-slider mechanism is promised, not yet demonstrated in the transcript. The strongest signal is the ending: after a year of infrastructure, the binding constraint is that agents can't feel a jet ski turn. Whether the sliders fix that is the sequel.

---

Related: this strengthens [[Agent Orchestration for the Timid]] with a full solo-practitioner escalation path from one session to a fleet. It nuances [[Human Attention Is the Last Bottleneck (Yegge)]] — Corwin independently arrives at the same conclusion (his hour goes to playtesting and voice-based sprint planning) from a hobby project rather than a factory. It complicates [[Letting Agents Work While You Walk Away (Kahl)]] by showing the phone check-in problem solved with consumer chat infrastructure (Slack) rather than bespoke dashboards.

---
*Sources: [[raw/from-one-claude-code-session-to-a-team-of-agents-html]], [[summary/from-one-claude-code-session-to-a-team-of-agents-html]]*
*Last updated: 2026-12-03*
