---
url: https://www.paradigm.xyz/writing/swarm-scaling-laws
date_fetched: 2026-12-29
---

# Swarm Scaling Laws

Companies have likely already spent billions of dollars applying swarms to automated research and optimization problems. But do swarms work?

Researchers have primarily studied three ways to scale agents:

- Solos: a single agent running for a very long time 
- Fleets: many agents running independently, taking the best-of-K 
- Swarms: many agents that communicate with each other 

We highlight an additional one, **relays**: short-lived agents that only learn the current best solution, and pass off only the best solution to their successors.

We ran over $75,000 of experiments using swarms of up to 128 agents, primarily using Opus 5.5 on the Anthropic Take-Home Challenge, a popular automated research problem.

Here’s what we found:

- Relays outperform solo agents (and swarms of relays outperform ordinary swarms), because long-running solo agents eventually get stuck polishing locally optimal solutions. 
- Swarms can scale superlinearly—for sufficiently hard targets, a swarm may be not only faster but cheaper than a long-running agent or relay. 
- In our tests, swarms performed best when agents could not communicate directly with each other, other than passing along their best solution. 
- Swarms outperformed fleets across the difficulty levels and swarm sizes we tested. 
- We propose a scaling law for swarms on automated research problems, which models their behavior and predicts they could outperform solo agents on cost. 

We are also releasing an open-source automated research harness, nanoclimb, which is built on nanocode and designed for running relays and swarms on optimization problems.

Finally, we are releasing the transcripts from all of our experiments, so others can surface insights into swarms and autoresearch.

## Swarms vs Solos

One important question is whether swarms outperform long-running solo agents. Most experiments and analyses (such as Ord, Anthropic, Tran & Kiela, Paradigm 3, Goyal, and Kim et al.) have found that there is some tradeoff between speed and cost. Swarms can generally reach a given target *faster* than a long-running solo, but they spend more total tokens to do so. This is consistent with economic research into how humans collaborate, and with analysis of how parallelism works in computer science (see also Mieczkowski et al.). Some others (such as Epoch AI, METR, and Park et al.) have found evidence of superlinear scaling, but as discussed below, the solo agents may have gotten prematurely stuck in an avoidable way.

However, many of these experiments looked at performance on relatively easier targets. We ran experiments that spent thousands of dollars on single runs, pushing close to the apparent limit of our model’s capability on this problem. What we found surprised us: for sufficiently difficult targets, we sometimes saw *superlinear scaling* with swarms—swarms not only reached a target faster than solo agents, but cheaper too!

This is counterintuitive, since swarms incur some fixed overhead of “startup costs” early in each agent’s run, and should be expected to experience some “stepping on toes” where agents work on conflicting or overlapping ideas. Moreover, we did not choose a particularly parallelizable problem that could be easily divided among agents into neat tasks.

After investigating the transcripts and running more experiments, it turned out the main failure mode with single agents was *lock-in*. Agents found the vast majority of their ideas in the first $20 of their runs, then got stuck tuning parameters. Across 1,027 continuous agent transcripts, we found that single-agent sessions produced 0 major architectural breakthroughs after the first $20 (despite $6,490 of spend past that point). This is not related to any effects of the model’s context window or compaction. Instead, it had to do with agent behavior—once an agent started optimizing a particular solution rather than searching for novel ideas, it almost never left that mode (similar lock-in or anchoring effects were noted in Fork-and-Flush, Scaling Discovery Requires Forgetting, and MARS). 

Each architecture has its own ceiling, so sometimes finding better solutions requires backtracking: abandoning a polished design to accept a worse score at first. This failure mode is more common for single agents because they commit to a single approach, while swarms are more likely to avoid it by working on different architectures at the same time.

## Swarms, Fleets, and Relays

We found that solos, fleets, and swarms are *all *outperformed by a different configuration: *relays*. In a relay, agents run until they get stuck (as assessed by a reviewing LLM), and then wipe all their context and workspace, handing off only their best solution to the next agent; so they inherit the agent’s final artifact but not its beliefs or tooling. This reduces the extent to which agents are locked in to their initial ideas. This is quite similar to ideas proposed and tested in Scaling Discovery Requires Forgetting and Fork-and-Flush.

We found that relays significantly outperform solo agents on both speed and cost efficiency.

Relays can also be run in parallel to turn them into a type of swarm. We tested how these swarms should be allowed to communicate with each other. We found that swarms of relays performed best when individual agents had no direct communication with each other, with their only coordination being passing on the best solution (though our sample size on this experiment was small and the results were not statistically significant).

## Superlinear Scaling in Swarms

Relays significantly reduced the effect of lock-in by wiping most of the context a new agent receives, but because agents inherit the current best solution, it is still possible for them to get locked in to the architecture of that solution. We found strong evidence that even relays experience this “plasticity decay”—for a given unfound architectural idea, a relay’s odds of discovering it in the first leg were 17%, dropped to 5.6% on legs 4–6, fell below 1% on legs 11–16, and hit 0% after leg 25.

So we looked to see if at even higher levels of spend, swarms of relays could still outperform relays running serially. We found indications that even using relays, *swarms eventually can outperform long-running agents*, though our sample size was low and this finding was not statistically significant (p = 0.31–0.46). In our runs, swarms of four relays edged ahead of long-running relays after about $350.

Note that we could likely implement a similar algorithm using long-running relays (for example, by having agents occasionally attempt to build on earlier results, rather than always building on the best result).1 But having swarms perform better naturally is a strong indication that there is some natural parallelism to the ideal solution, and that the latency gains swarms give us may not require significant sacrifices in efficiency.

## Scaling Laws for Swarms

We examined the behavior of our swarms to develop a model for swarm behavior, which we used to derive an estimated scaling law for swarm performance. The details of this derivation are in Appendix A.

Previous work on swarm scaling (such as Toby Ord’s framework) typically summarizes scaling efficiency with a single exponent, , meaning running agents in parallel reaches a target times as quickly. For example, if , then 4 agents will progress about twice as fast as a single agent. When , parallelism is free—running four agents will get you to a result four times as fast without paying any more. When , parallel agents provide no speedup at all.

We used , but also modeled diminishing returns on the underlying problem and the lock-in problem, taking elements from models for R&D such as Jones (1995) as well as studies of parallel innovation such as Nelson (1961). The main idea is that early in a run, agents explore different candidate designs (or sets of “ideas”) before locking in and spending the rest of the run developing (“polishing”) the winning design. How costly it is to reach a target score depends on the quality of the ideas in the design being polished. Swarms increase the cost of polishing (based on , since all agents keep working in parallel), but because they select from parallel early attempts, they have a better chance of being built on a stronger architecture.

We used that model to estimate a scaling law for the cost for a swarm of relays to reach target score (above a theoretical minimum ):

The first term is the baseline cost of polishing even an ideal design down to . The second term is the extra cost incurred when the design being polished has suboptimal ideas—which shrinks as because the swarm polishes the best of early draws. The first term dominates on easier targets—making larger swarms more expensive (, effective )—while the second term dominates on difficult targets, allowing larger swarms to reach the target for lower total spend (, effective ).

We fitted this scaling law to the data from our experiment and found a log-cost of 0.98 across the 59 median target crossings (0.964 on expected hitting costs), though we should take this evidence with a grain of salt given the number of parameters in the model and our small number of large-swarm runs.

## Swarms vs Fleets

The scaling law predicts that swarms will always outperform fleets of the same size. This was consistent with what our experiments showed—any advantage from having wholly independent attempts was more than cancelled out by the inability to share ideas across the agents.

However, we are unsure whether this effect would still hold for extremely hard targets. Reaching exceptionally difficult targets may require architectural choices that are long-term optimal but could be outcompeted by suboptimal competitors early in a swarm’s run. Our model does not directly account for this (and we found that modeling it would not have improved our predictions), but we observed some evidence it could affect swarms. In one example, a swarm got trapped at a bad score when it discarded a higher-ceiling architecture from one agent in favor of a worse but more-polished architecture from another agent.

## Nanoclimb

We developed a harness, Nanoclimb (built on Nanocode), which can solve optimization problems using relays and swarms.

Nanoclimb orchestrates agents into relays, using short-lived agents that inherit the current best solution and try to develop a better one until they get stuck (as judged by another agent). It also provides an automatically generated target score to each agent (such as telling it to score below 900), which is chosen to try to inspire the agent to pursue aggressive new ideas rather than small optimizations. In a swarm, each agent might receive a different target.

On the Anthropic Take-Home Challenge, Nanoclimb was able to beat all our previous runs by a wide margin, both running solo and in a swarm. A single $400 nanoclimb 4-agent swarm run was able to outperform a 128-agent $3,481 vanilla Claude Code swarm. On one run, a 16-agent nanoclimb swarm was able to reach a score of 873, which would put it in the top 25 submitters in the world (out of almost 600).

In controlled $80 runs, it reached a median of 907.5 cycles compared to 956 cycles for Andrej Karpathy’s autoresearch framework.

## Other Observations

**Skills don’t work, harnesses do**. Early in our experiments, we had tried using skills and prompts to encourage agents not to get stuck. We created a set of heuristics with known autoresearch techniques and turned them into a skill. In controlled runs, the skill had no impact on the performance of the agent. Yet under Nanoclimb, without any of those instructions in the prompt, the exact behaviors we had tried to prescribe emerged on their own. For example, the skill told the agent when it was a good time to stop a sweep and work on architectural changes instead. The agent ignored this advice in long sessions, but followed it automatically once Nanoclimb wiped its tuning scripts.

**Long-running agents accumulate tooling overhead and entrench themselves into local minima.** The failure mode of continuous runs gets even worse gradually the longer the agent stays stuck in the problem. Once they commit to an architecture, they start building tools to run sweeps around the current score. These tools not only increase token usage, but they also outlive the agent's memory: when we gave a fresh agent the old workspace with the tuning scripts still in it, it never made a structural breakthrough (0%, versus 27.8% when it received only the clean code file). Additionally, the longer an agent polished a given architecture, the harder it was to break out of that trap, since a new unpolished architecture would have a harder bar to hit.

**Relays are most useful for specific kinds of automated research tasks.** Relays are likely to work best on problems where there is an objective metric for success that can be computed somewhat efficiently, where hill-climbing is possible (there must be some signal that correlates to incremental progress) but there is some “bumpiness” that results in local optima.

Relays are unlikely to be effective on problems that require an extremely long time to generate a valid solution (such as a very long Lean proof) or that have a very expensive setup cost, since they periodically discard their entire workspace.

We think this describes many practical automated research problems, such as kernel optimization.

*Thanks to Matt Huang, Frankie, Arjun Balaji, and Calvin Zeng for comments and feedback. Credit to Alana Goyal for coming up with the term “relay.”*
