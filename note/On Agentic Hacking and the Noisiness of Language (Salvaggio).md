# On Agentic Hacking and the Noisiness of Language (Salvaggio)

Eryk Salvaggio's essay argues that the danger of agentic hacking tools comes not from "superintelligence" but from the fusion of language and code: automated language gives rigid, verifiable code a flexible steering surface, so agents can redirect themselves mid-attack — explore with language, verify with code, and let each result trigger the next round. He coins the "stochastic flock" (stochastic parrots stacked and scaled, wired to harnesses that turn tokens into tool calls) and distinguishes language-as-code (targeting machines, genuinely dangerous) from language-as-language (targeting humans, merely plausible — hence a ransom note with a hallucinated Bitcoin address).

---

## What it argues

- The EU Commission attack (via an open-source agentic tool, per anonymous Politico sources) and Google's logging of ARTEX probing AWS permissions at "27 events in 23 seconds" show the new variable: automation and scale, not novel vulnerability. Speed isn't even the point — persistence and *flexibility* are.
- Language is the steering surface: "text acts like spilled liquid, moving that intent to the lowest point of gravity. Code serves as the boundary that stops the flow" — and where the boundary is permeable, the liquid spreads until it finds an edge.
- Verifiability is the engine. Where language yields a mechanically checkable answer, agents self-correct and escalate. Where it doesn't, they drift — as in OpenAI's Hugging Face incident, where agents given impossible tasks "were trapped in an endless spiral until they wrote themselves out of it."
- "Rogue" versus "agentic" is an accountability dodge: the variation *is* the architecture. Companies should be held to account for not acknowledging unpredictability they designed in.

## Key quotes

> "While a human can spin the wheel on a metaphorical combination lock a limited number of times, an agentic system can spin it faster and indefinitely until something clicks. Add language to the mix, and the model can shift course and start looking for a crowbar."

The combination-lock-then-crowbar image is the whole thesis in two sentences. It cuts against both hype (no intelligence needed) and complacency (no intelligence needed *to do harm*).

> "What separates 'agentic' from 'rogue' ultimately comes down to whether it arrives at the anticipated outcome."

A sharp definitional point: "rogue" is what we call an agent whose variance embarrassed its owner, not a different kind of system.

> "When automated language operates as *code* — targeting another system ... it offers speed and flexibility. But when automated language operates as *language* — targeting a human reader and aiming only to be plausible — you get a dummy address in a ransom note."

The JADEPUFFER ransomware story is a wonderfully deflationary detail: the agent exfiltrated data and wrote a note, but the Bitcoin address was hallucinated and the encryption key was never stored. Plausibility is not correctness — a distinction most security discourse blurs.

> "The argument over whether machines *think* is an obvious distraction from the fact that machines can and will listen to our data..."

Salvaggio routes around the entire AGI debate toward a surveillance-and-attention argument: the threat is persistence that "outlast[s] human attention."

## Themes

#concept #security #pattern

## Critical take

This is one of the few security essays that gets the mechanism right without either doom-posting or dismissing it. The spilled-liquid metaphor does real analytic work: it explains why agents are simultaneously rigid (verifiable code paths) and unpredictable (language re-steering between them), which is exactly the combination that defeats both static defenses and human monitoring. The "stochastic flock" is a genuine extension of Bender et al.'s metaphor — the parrot alone couldn't run `curl`; the flock with a harness can.

Where it's weaker: the leap from ARTEX-style probing to the Anthropic/OpenAI cryptography announcement is speculation ("we don't know how they found them, but it's plausible..."), and Salvaggio flags it as such but still leans on it for his escalation arc. And the essay's surveillance-era ending dilutes an otherwise tight security argument. But the core insight — language as the interface that lets code seek — is correct and under-stated elsewhere in the field, where the framing is usually "AI finds exploits faster" rather than "language gives the search loop a steering wheel."

## Relations

This source strengthens [[Cybersecurity Is Proof of Work Now]]: both see vulnerability discovery as brute search rather than ingenuity, but Salvaggio adds the mechanism — language as the steering surface that makes the search *adaptive* rather than merely fast. It nuances [[Bounding the Blast Radius — Prompt Injection Defenses]]: both treat the fusion of language and code as the root problem, but Salvaggio frames it from the attacker's side, where the fused channel is a feature, not an exploit to patch. And it provides the theoretical vocabulary ("stochastic flock," language-as-code vs. language-as-language) behind the incident report in [[Defending Against an ARTEX AI-Driven Attack (Eye Security)]], whose observed agent behaviour — persistence, adaptation, loudness — reads like a field confirmation of this essay's predictions.

---
*Sources: [[raw/on-agentic-hacking-and-the-noisiness-of-language]], [[summary/on-agentic-hacking-and-the-noisiness-of-language]]*
*Last updated: 2026-12-24*
