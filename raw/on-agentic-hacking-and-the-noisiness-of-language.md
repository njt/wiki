---
url: https://www.techpolicy.press/on-agentic-hacking-and-the-noisiness-of-language/
date_fetched: 2026-12-24
---

# On Agentic Hacking and the Noisiness of Language

Eryk Salvaggio / Dec 8, 2026Last month, Politico reported that malevolent actors harnessed an open-source agentic coding and language tool to attack the EU Commission’s personnel servers, disrupting services for 10 days. It is just one example of many such disruptions in recent months. With the rise of “agentic” systems, security firms fear the acceleration of a long-running cybersecurity arms race: defenders build defenses against attacks designed with the same tools. Right now, attacks are surprising more for how they’re designed than for what they have achieved. Automation and scale are the new variables, not the fact that digital systems are vulnerable.

I don’t blame anyone for being exhausted by the industry’s constant fear-mongering and feigned powerlessness over its models. But I think this warning is plausible. The pressure from an automated, persistent agent operating without human oversight is clearly outpacing our ability to respond to a long-accumulating technical debt. By the time patches can be applied, new probes are underway. So far, most of the cascade of system crashes appears to be a result of engineers rushing to plug the gaps rather than the breaches themselves.

The threat described by these models doesn’t require “intelligence” or consciously proactive systems. The concern is straightforward: while a human can spin the wheel on a metaphorical combination lock a limited number of times, an agentic system can spin it faster and indefinitely until something clicks. Add language to the mix, and the model can shift course and start looking for a crowbar.

Worms, persistent testing and search are not radical shifts for cybersecurity, but the reliance on automated language gives the system a way to redirect goals, read and respond to documentation, and write to people. It’s not that the systems are smarter. Language has created a surface that the system can use to widen and narrow its scope or redirect itself, because automated language can mimic abstraction and reasoning. In this context, mimicry functions to do real harm.

**Language as the interface**

The power of these systems in new cybersecurity tools comes not from ‘superintelligence’ but from the speed and scale at which paths to reward states can be tested, ruled out, or expanded through the use of this generated language. Google logged ARTEX, one of many new LLM-based hacking tools, conducting “27 events in 23 seconds” as it probed AWS permissions: not particularly fast. Still, it was essentially testing a key in 27 digital locks to see if any opened, then adjusting which doors it tried. This suggests skilled and unskilled users can run this gauntlet of verifiable tasks unmonitored, leading to a proliferation of probes across many systems. The report notes that “ARTEX achieved code execution in a far more forensically noisy manner, relying on rapid, iterative trial-and-error.” This suggests not just persistence but flexibility.

The industry calls this intelligence, but that doesn’t reveal much about the actual mechanisms. What seems to be happening is that the inherent noisiness of language offers a lever to redirect what would otherwise be rigid, but verifiable code; and in turn, the code gives something the language to test against. Intent enters the system through the user, and text acts like spilled liquid, moving that intent to the lowest point of gravity. Code serves as the boundary that stops the flow: can the liquid push past it? If not, it spreads along the ridge until it finds a permeable edge.

Emily Bender, Timnit Gebru, Angelina McMillan-Major and Margaret Mitchell’s 2021 paper introduced the stochastic parrot metaphor. I use the term "stochastic flock" to describe the behavior of stochastic parrots stacked and scaled. The “parrot” that repeats structural patterns of language inferred from training data is paired with structures, like a harness, that use those tokens to launch tool calls and run code.

These models use language as a surface for navigating assigned tasks. The user’s prompt is divided into sub-tasks and reassigned to variants of the same model, each called an agent. Linking language to code is the cyborg shortcut that fuels humanist dread: they do not *think* or *intuit* how to conclude; they self-optimize. Each word reflects the math that sets it into position and acts as a pivot directing the system toward a new ending.

Each word provides a possibility for action, with some offering wider ranges of action than others. It could be to produce another token, or a call to execute code. The potential new directions in a phrase like *“and yet...”* can go almost anywhere, constrained mostly by preceding words. If the token is a call to action (executing code) then the result is a test, and success or failure sets the context for the next spiraling iteration of the machine talking itself into the next one.

**Rogue by design**

There is a real distinction between the current threat and OpenAI’s hack of Hugging Face this summer, which resulted from corporate incompetence: OpenAI ran swarms of experimental agents in an unsecure environment, gave its software tasks from a test known to include impossible requests, and let them run unchecked to see what would happen. At the time of that incident — and follow-up claims by other companies — the focus was on *systems* gone “rogue.”

“Rogue” turned out to mean the unpredictable task management these agents were designed to do: agents act on assigned tasks without a human user. What separates “agentic” from “rogue” ultimately comes down to whether it arrives at the anticipated outcome. Companies should be held accountable for failing to acknowledge unpredictability in their threat assessments, especially when variation from the assigned task is part of the architecture.

Code can self-correct to some extent because language that yields a verifiable answer can be checked mechanically. When a model's language doesn’t arrive at a verifiable answer, the text widens and drifts, as we saw in the Hugging Face hack. OpenAI’s models never found verification because their task was impossible, and were trapped in an endless spiral until they wrote themselves out of it.

Anthropic also undermined its own findings in December, warning of a possible cryptographic breakthrough matching the long-held warning of quantum computing unraveling security protocols. What it delivered was real enough: a mode of attacking computer systems nobody had seen. The problem was, as Zeynep Tufekci opined in The New York Times, a computer capable of that attack would require more atoms than exist in our universe and would have to run for more time than our galaxy has existed. It read more like a Rick and Morty script than a serious cybersecurity threat.

But after Anthropic and OpenAI published a joint press release this week announcing that researchers had identified weaknesses in the cryptography protecting the internet, the application moved from Anthropic’s hypothetical universe to our own. While there is no immediate harm, reporting suggests the US National Security Agency is anxious about breakthroughs and is weighing restrictions on similar research. We don’t know how it found them, but it’s plausible that a more computationally heavy form of this mechanism — in which language explores, code verifies, and then code triggers a new round of language — is behind the discovery.

**Language as code, language as language**

The dam that held code to machines and language to social interaction is fully broken. When not weaponized, language-code/code-language will constantly translate one from the other, harvesting actions and interactions for data, or predictions derived from that data, that can be sold by these companies to anyone who finds that data useful. The argument over whether machines *think* is an obvious distraction from the fact that machines can and will listen to our data, shape responses to embed sales pitches, or lure more data into their servers for further surveillance. The speed and persistence of these tools, in all cases, is a matter of outlasting human attention and overwhelming the ability to defend against its encroachments.

Of course, this can also be weaponized to steal passwords. Matthew Kirschenbaum recently described language as an attack surface where language and code fuse into a single channel. Indeed, language has become an interface not just *to* code but *for* code, standing in for a human who once reasoned. This cyborg fusion lets machines operate with the granularity and flexibility of language but with all the risks of language’s imprecision and unpredictable tangents.

Verifiability doesn’t solve everything. JADEPUFFER, identified by Sysdig as the actor in an agent-run ransomware attack, broke into a database, exfiltrated data, and wrote a ransom note. The Bitcoin address in the note was a sample from online documents and may have been hallucinated. Meanwhile, the system never stored the encryption key, so a paying victim would never recover their data.

There’s no need to panic; but there are genuine reasons for critics to take these systems seriously. When language operates as *code* — targeting another system to expand what it can do and how it executes commands — it offers speed and flexibility. But when automated language operates as *language* — targeting a human reader and aiming only to be plausible — you get a dummy address in a ransom note. Machines can speak our human language, even if they don’t always pass as native speakers.

*This piece was updated on Dec. 9 to clarify the source of reports linking the EU hack and ARTEX were anonymous EU sources speaking to Politico, rather than an announcement by the European Union.*
