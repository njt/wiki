# SpannerCG — Code Graphs on Spanner for Cheaper Agents

Google's pitch for SpannerCG: stop paying agents to rediscover your codebase's shape every session, and instead index symbols, call paths and cross-repo dependencies into Spanner once, exposing them to any MCP-connected agent as deterministic graph queries — with claimed savings of up to 50% of tokens and 65% of tool calls.

---

Google Cloud's SpannerCG is the cloud-giant entry in a space this wiki has been tracking from the small end: pre-built code knowledge graphs that agents query instead of scanning. The economic argument is the sharpest part. Agents "spend 40% to 60% of their conversation turns and token budgets just searching for code," and because LLM sessions are stateful, "those tokens don't just cost you once, they are re-sent and re-billed on every subsequent conversational turn." Exploration waste compounds; a shared index amortises it across every developer and every session.

---

## What it is

- An **open-source code-graph indexer + MCP server** (`@google-cloud/spannercg`). The CLI parses repos — optionally consuming SCIP files for "compiler verified accuracy" — and writes a queryable graph into a customer-managed Spanner instance.
- **CI/CD-indexed, team-shared**: platform teams run `spannercg sync` on merge; every agent on the team queries the same incrementally-updated graph. The savings are explicitly a compounding, org-scale play, not a per-developer tool.
- **Source stays home**: parsing happens locally or in CI; only structural metadata lands in Spanner, under CMEK and residency configs. A sovereignty-first answer to the obvious objection to cloud code indexing.
- **Zero-checkout cross-repo navigation** across multi-repo architectures, plus "blast-radius analysis" — caller chains and test suites across hops — which doubles as a safety feature, not just a cost one.

## Key quotes

> "Using traditional file-search tools like grep, find, and full-file reads, agents often spend 40% to 60% of their conversation turns and token budgets just searching for code."

The framing is cost, but the underlying claim is about *what agents do with their time*: navigation, not transformation. That matches the practitioner consensus that retrieval, not generation, is where agent sessions go to die.

> "When an agent loads 50,000 tokens of raw files during early exploration, those tokens don't just cost you once, they are re-sent and re-billed on every subsequent conversational turn."

The stateful-session multiplier is the piece most token-cost discussions omit. It also explains why deterministic upfront structure beats on-the-fly exploration more than a naive per-query token count suggests.

> "up to 50% fewer tokens and make up to 65% fewer tool calls"

The asterisk is in the post itself: "(Savings varied based on codebase structure, language, model reasoning effort, and agent harness output limits.)" — and the benchmarks are Google's own internal A/B tests on repos Google chose. "Up to" is doing heavy lifting. Treat it as a ceiling, not a median.

## Critical take

This is a vendor post, and it reads like one: no benchmark methodology, no named repos, no baseline description beyond "standard agent file search." The 50%/65% numbers should be treated as marketing until reproduced.

But the *shape* of the argument is right and converges with independent findings. [[Context as Infrastructure (Knowledge Compilation for Agentic Retrieval)]] found structural artifacts showed no accuracy gain but real token savings — consistent with SpannerCG's framing of graphs as an *economics* play, not a quality play. And the deterministic-over-probabilistic instinct (SCIP compiler bindings, exact graph traversals instead of vector similarity) is the same bet as [[Zero-Mem — Zero-Token Memory Operations]]: structured retrieval needs no model in the loop.

The interesting strategic move is placement: this is a *database company* selling agent context as a database workload. SpannerCG positions the code graph as governed enterprise infrastructure — indexed once in CI, CMEK-encrypted, residency-pinned — rather than a dotfile or a local plugin. That's a bid to make agent context a procurement decision, which is either exactly right for enterprises or a way to sell Spanner instances.

## Key themes

- #concept — deterministic graph retrieval over file scanning; "similarity is not relevance" applied to code navigation
- #pattern — index-once-in-CI, query-everywhere: shared context infrastructure amortised across a team
- #tool — SpannerCG as an MCP server for Claude Code, Antigravity, Codex
- #concept — the stateful-session token multiplier: early exploration is re-billed every turn

---

*Sources: [[raw/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner]], [[summary/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner]]*
*Last updated: 2026-12-24*
