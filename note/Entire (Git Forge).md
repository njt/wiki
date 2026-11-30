# Entire (Git Forge)

Entire is a new, Git-compatible source-control forge built explicitly for agent-human collaboration — the first serious product attempt to redesign the *forge itself* (not the editor, not the agent) around agentic throughput. Its core bet: the missing artifact in software isn't code or even tests, it's the recorded *why* — prompts, decisions, and agent sessions stored alongside every commit so agents never start from zero and humans can trace any change to the session that produced it.

---

## What It Claims

The page diagnoses source control as "at a breaking point" along four axes, each with a product answer:

- **Memory**: "Remembering why the code changed" — prompts, decisions, and agent sessions (Claude Code, Codex) kept with every commit. Open a checkpoint to revisit the prompts, tool calls, and decisions that shaped the code.
- **Review**: "Reviewing more code than people can read" — custom evals flag errors so reviewers focus where it matters. The PR is replaced by **Trails**: agents loop until evals are green, with the goal staying with the work from idea to merge.
- **CI**: "Pipelines slower than agents push" — checks start the moment an agent pushes, no queues.
- **Scale**: "A decentralized network built for thousands of agents cloning and pushing at once," benchmarked with their open-source `forgemark` Git benchmark.

The technically densest piece is **entire-brain**: combine prompts, model responses, and tool calls with a code graph to make the repo "a continuously updated multi-agent brain." Agents query the graph for relevant files, symbols, and decisions rather than reading whole repos — up to 71% fewer tokens, claimed to beat Graphify on retrieval benchmarks. **entire-search** pairs symbol-aware code search with semantic search over sessions and commits; their benchmark: agents with search answered 81/90 history questions vs 70, at under half the tokens. Secrets are detected and redacted before storage.

## Key Quotes

> "The repo is the only memory your agent should need."

The whole thesis in one line. Where most context-engineering work bolted memory on *beside* the repo (sidecar stores, vector DBs), Entire relocates it *into* the forge — the one artifact every agent already reads. That's an architectural move, not a feature.

> "Replace the PR with Trails."

The most radical claim on the page. The PR as a unit presumes a human-author diff; a Trail presumes an agent goal with evals as the gate. If this sticks, it doesn't improve review — it deletes the category.

> "Give your next session the history of how your codebase was built, not just the code that survived."

Directly parallel to the ticket-as-decision-record argument in [[Linear Tickets as Agent Orchestration (AskFutures)]] — both say the code alone is a lossy compaction of the reasoning that produced it.

> "Agents waste tokens searching for answers."

Their benchmark numbers (81/90 vs 70/90, half the tokens) put them in the same evidence camp as [[Pensieve (Ted Haley)]] and the token-reduction findings in [[The Economic Benefit of Refactoring]]: retrieval design is the cheapest lever on agent cost.

## Analysis

Skeptically first: this is marketing copy, and the numbers (71%, 81/90) are self-reported with no independent benchmark. "Replace the PR" is a claim to watch, not a result. SOC 2 "audit in progress" tells you the company is early. And a forge is the highest-lock-in layer in the developer stack — the pitch to leave GitHub for a startup forge will live or die on whether the *intent capture* proves durable enough that losing it feels like losing the codebase.

But the direction is right and possibly inevitable. Every source in this wiki about agentic scale converges on the same bottleneck: humans can't read what agents write, and agents can't remember what humans decided. Most responses attack that from inside the agent (context engineering, skills, memory files). Entire attacks the *infrastructure layer* — arguing the forge should be the multi-agent brain, the CI should run at agent speed, and the review unit should be evals not diffs. That's the version of [[Cloud Software Factories]] and [[Software Factories, Light and Dark]] rendered as a product rather than an essay.

It also sharpens [[The End of Code Review]] and [[Agentic Code Review]]: if evals gate merges inside a Trail, review moves from post-hoc human reading to pre-merge machine checking — the same destination, reached by rebuilding the forge instead of adding a review bot. And its shared-team memory ("your team's agent memories live in one shared space") is a forge-native answer to the memory taxonomy in [[Agent Memory]]: episodic memory (sessions, checkpoints) stored exactly where the code it produced lives.

The open question the page doesn't answer: what happens when the intent record is wrong, confidential, or contested? Storing every prompt and tool call is an audit trail and a liability surface at once. The "protected by design" secret redaction acknowledges this at the credential layer, but not at the decision layer.

#tool #project #git #forge #agent-memory #ci

---
*Sources: [[raw/about]], [[summary/about]]*
*Last updated: 2026-12-01*
