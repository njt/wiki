---
url: https://gdb-engines.com/blog/how-neo4j-built-a-graph-database/
date_fetched: 2026-12-03
---

# How Neo4j built a graph database in 20 years and 10 weeks

What the newest embedded graph database shows us about building infrastructure and products with agents.

Back in April, Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007’s CEO Emil Eifrem was on the Latent Space podcast and listened as AI prognosticator swyx dismissed graph databases as overkill for agentic memory:

In theory graph databases are fantastic for memory. In practice it might be overkill… probably fits in a single file.


Seven months later, Neo4j released RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026: an open-source graph database for agents that fits in a single file.

Why would a database company that is nearly 20 years old, earning more than $200M a year and having raised over half a billion dollars, decide to build a brand new database, free and open source, with a fresh name and branding? And how was it built and released in fewer than three months?

Let’s take a closer look.

## Another day, another database

As maintainer of GDB-Engines.com, I’ve been kept quite busy this last year as it seems like everyone (and their coding agents) have decided to release a graph database. It’s not just the new entrants that are turning to Claude and friends: across the 90 open-source graph databases I track, one in six of all new commits in the 12 months to 16 November declare AI help. In 2024 the same repositories had none.

Over the same stretch, a number of databases have pivoted slightly to emphasise their nimble, embedded capabilities.

- LadybugDBLadybugDB#12 of 162Property graphEmbeddedOpen sourceA community fork of Kuzu.Profile →Website ↗Since Nov 2025 calls itself “DuckDB for graphs”: an embedded, columnar engine under the MIT licence that runs in-process or as a server, reaches into Postgres, DuckDB and lakehouse data through extensions, and offers agents a filesystem view of the graph.
- In November 2025, FalkorDBFalkorDB#5 of 162Property graphServerSSPL-1.0A property graph database that runs as a Redis module, formerly RedisGraph.Profile →Website ↗Since Jul 2018 built on redislite to release FalkorDBLiteFalkorDBLite#70 of 162Property graphEmbeddedSSPL-1.0An embedded property graph database for Python that bundles a Redis server with the FalkorDB module into a zero-configuration package.Profile →Website ↗Since Oct 2025, which bundles a Redis server and the FalkorDB module into a single `pip install`.
- ArcadeDBArcadeDB#10 of 162LPG + RDFServerOpen sourceA multi-model database inspired by OrientDB, supporting graphs, documents, key-value, time-series, and search.Profile →Website ↗Since Sep 2021 has run embedded since day one, added embedded Python bindings in November 2025, and now has a page pitched squarely at KuzuKuzu#45 of 162Property graphEmbeddedOpen sourceAn embedded property graph database built for fast analytical workloads, developed as the successor to Graphflow.Profile →Website ↗Since Nov 2022 refugees.
- MemgraphMemgraph#3 of 162Property graphServerBUSL-1.1An in-memory property graph database with ACID transactions and strong consistency.Profile →Website ↗Since May 2020’s homepage now calls it “The Graph Engine for AI Context”, and in October it launched AI Memory, a one-line install that records your coding agents’ sessions into a Memgraph graph.

One thing I didn’t expect was to hear of a new graph database from the original property graph database company, Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007.

RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026 is licensed under Apache 2.0 and the GitHub repository gives us an unusually transparent (if partial) backstory behind their new database tooling.

## Neo4j

The appeal of graph databases is their potential to accurately model the connections and interdependencies we understand to be all around us. Network requests, financial transactions, transit systems: these are just three of the innumerable use-cases for modelling and working with graph data. I’ve also long assumed the prevalence of graph data visualizations has provided marketing intrigue and fueled misplaced promise that viewing graph data in a “natural” format will lead to instant insight.

For the unfamiliar, Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007 is a graph database written in Java. Touted as the original property graph database, Neo4j are rightfully credited with bringing graph storage and processing to the mainstream. Part of this credit is due to the extensive client support across platforms, as well as the seamless Neo4j Browser with intuitive network visualization. But the true lever for Neo4j’s success as a niche database player was their ability to evangelise graphs through the intuitive Cypher query language.

Cypher is intuitive because the queries look a lot like little ASCII graphs. When we define “path traversals” with Cypher it’s almost enjoyable, especially when compared to the bloated JOIN JOIN JOIN of trying to query graph structures with traditional SQL.

Neo4j, along with a consortium of parties passionate about syntactic sugar, shaped GQL, the ISO standard graph query language published in April 2024. Nearly half of the active databases on GDB-Engines speak fluent Cypher, with many adopting GQL as a bet on the future of the ISO standard.

Yet another reason Neo4j was able to capture the market interest in graph was through their open-source credentials.Wikipedia shows the story to be a little more complicated. Neo4j’s Community Edition has been GPLv3 since version 1.3 in 2011, but Enterprise was only ever AGPLv3 or commercial: Neo4j added the Commons Clause to it in 2018, then stopped publishing its source that November. When a company forked the AGPL Enterprise code without the clause, Neo4j sued, and won. Still available as a community edition (albeit in a less user-friendly distribution package), Neo4j rode the wave of passion and interest in open-source technology long before our fears that the economics behind open source were, ultimately, unsustainable.

The Mario to Wario’s labelled property graph model, RDF is the W3C’s model for linked data, where every fact is subject–predicate–object stored in triple stores and are queried with SPARQL. The academic, rigorous world of triple stores and RDF databases value consistency and semantic rigour above all else. In comparison, Neo4j’s “just put properties on the nodes” approach to data modelling was, for better or worse, much more accessible to novices.

## So what is Relate?

RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026 is described as an

AI-native, open source, in-memory and in-process embedded database built in Rust for AI Agents and Agentic Systems.


In this instance, embedded means that it runs inside your application’s own process, with no separate server to install or connect to. Rust is a (to put it lightly) popular, memory-safe language that LLMs can write effectively.

This provides a lot of flexibility, especially in comparison to the Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007 architecture. No need to provision a server, worry about uptime and do any JVM tuning. The database starts when your program opens it and stops when the program exits: it’s ephemeral.

The word ephemeral may be a surprise to some readers in the context of databases: one of the core ideas of a database is that it should be a safe and reliable way to store data for retrieval. But in this instance it’s not the data that’s ephemeral, it’s the runtime surrounding it: a little `.rl` file on disk is all you need to maintain a store of graph data.

This isn’t a new concept. DuckDB is the current Data Engineering poster child for flexible, ergonomic data wrangling. It runs inside your process like SQLite, but for analytics, querying Parquet and CSV files where they sit. It also argues that most data isn’t that big. Amazon’s own analysis of its Redshift data warehouse fleet found that “most tables have less than a million rows and the vast majority (98 %) has less than a billion rows” (via MotherDuck). KuzuDBKuzu#45 of 162Property graphEmbeddedOpen sourceAn embedded property graph database built for fast analytical workloads, developed as the successor to Graphflow.Profile →Website ↗Since Nov 2022 played the same part in the graph world, which is why Apple buying it last year left a gap for LadybugDBLadybugDB#12 of 162Property graphEmbeddedOpen sourceA community fork of Kuzu.Profile →Website ↗Since Nov 2025 to fill. AWS has since done the same with DuckDB, buying DuckLabs, the company behind it, in August, though DuckDB itself stays MIT-licensed under its foundation.

In many ways these little ephemeral database engines are downstream from the schema-less model promulgated by Neo4j and the famous “move fast and break things” ethos that has only intensified due to the rapid increase in agent adoption.

## Why now?

So if Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007 (currently #1 on the leaderboard) is the de facto choice for graph database and tooling, why release a new graph database? Isn’t there a risk that an open-source offering cannibalises sales of their existing database and signals doubt for the future of the product?

Like everything recently the answer has everything to do with AI, and in particular the promise of AI agents. Eifrem has his own theory of when database companies get made, from a talk at HumanX:

Database companies can only ever be built in exactly one moment in time in technology, which is when you have a platform fit.


His list runs from Oracle and client-server, through MySQL and the web, to Neo4j and MongoDB in the cloud. Agents are the next shift, and by his own rule, the moment for a new database.

For most of its history, Neo4j’s growth has followed the usual open-core path. A developer downloads the community edition, builds something on their laptop, and a few years later their employer signs an enterprise contract. This is the classic “land and expand”, for those who speak fluent Salesperson.

Agents are changing where first contact happens. A developer’s first graph is now less likely to be a server they chose to install, and more likely to be a file an agent tool created in their project folder without fanfare, using whichever embedded database the tool’s authors picked as a default. If that default isn’t Neo4j, the funnel starts somewhere else. Seen that way, cannibalisation is a smaller risk than not being contacted at all.

Eifrem’s own talks show how far that funnel had slipped out of view. Across his talks since 2017, developers were the group he talked about most from 2020 to 2024. After that, the enterprise took over, and startups only come back in 2026, after Neo4j launched a $100M AI investment and startup programme in October 2025. RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026 fits neatly into that correction.

He’s candid about the trade-off. On the same Latent Space episode:

We said okay, 100% what we need to do is lean in on the enterprise, and that was the right business decision. My CEO hat, love it, was super successful […] My founder hat was a little bit sad, right? Because startup people are my people.


## A database for agents…

It’s not just data engineers who appreciate the flexible, embedded nature of these databases.

The rapid development of new agentic best practices is hard to track, but one thing that everyone knows from working with these tools is that they are more akin to goldfish than elephants; dependable agentic memory is an – as yet – unsolved problem.

The interconnected nature of code and sessions means that there’s a gold rush to apply graph thinking and engineering to the goal of getting your chat bot to remember the context that’s most relevant.

A model’s context window is its working memory. Anything that isn’t in the prompt doesn’t exist, and every new session starts from scratch. Agent memory tools try to fix this by pulling facts out of conversations, code and documents, storing them, and handing the relevant ones back at the start of the next task.

Those facts are rarely standalone. A customer reported a bug, the bug was traced to a config flag, and someone on another team switched the flag off yesterday. That’s entities, relationships and change over time, which is to say a temporal graph.

As the truth behind these facts drifts and changes over time, it’s no surprise that the popular memory layers lean on graphs. Graphiti, the open-source engine behind Zep’s hosted memory service for agents, builds temporal knowledge graphs on a graph database you bring: Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007, FalkorDBFalkorDB#5 of 162Property graphServerSSPL-1.0A property graph database that runs as a Redis module, formerly RedisGraph.Profile →Website ↗Since Jul 2018 or Amazon NeptuneNeptune#15 of 162LPG + RDFServerProprietaryA fully managed graph database service from AWS supporting both property graph and RDF models.Profile →Website ↗Since Nov 2017. mem0, which pulls facts out of an agent’s conversations and stores them for later sessions, used to plug its graph memory into Neo4j, MemgraphMemgraph#3 of 162Property graphServerBUSL-1.1An in-memory property graph database with ACID transactions and strong consistency.Profile →Website ↗Since May 2020, Neptune, KuzuKuzu#45 of 162Property graphEmbeddedOpen sourceAn embedded property graph database built for fast analytical workloads, developed as the successor to Graphflow.Profile →Website ↗Since Nov 2022 or Apache AGEApache AGE#28 of 162Property graphExtensionOpen sourcePostgreSQL extension providing graph database functionality with openCypher query support, enabling graph and relational queries on the…Profile →Website ↗Since Jul 2020, before folding it into its own store this year. Cognee stores its graph in an embedded LadybugDBLadybugDB#12 of 162Property graphEmbeddedOpen sourceA community fork of Kuzu.Profile →Website ↗Since Nov 2025 file by default. Letta takes a different route, giving the agent memory blocks that it edits itself.

Even Anthropic’s own example points this way. When MCP launched in November 2024, its reference servers included a Knowledge Graph Memory Server: about 400 lines of TypeScript that keep an agent’s memory as entities and relations, saved to a single file.

Then there’s where these agents actually run. A lot of agent tooling now lives in the terminal, or in short-lived sandboxes with no infrastructure of their own. A database that needs a provisioned server, a running JVM and some heap tuning is a poor fit there. One that’s a library and can serialise to file on disk fits nicely. Embedded tools also flip the usual efficiency question: rather than being tuned to a target server, they tend to claim as much of the device as they can get. DuckDB, for one, defaults to 80% of the machine’s memory and a thread per CPU core.

## … written by agents

So we’re building databases for agents. How are we building them?

As RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026 is open source, we can see how it works, but we can also see how they *want* it to work: the source code includes a rich collection of architectural decisions.

So what does it show?

The repository’s public history starts on 6 November, but the first formal design document in the repo is dated in August. Considering the expertise and use of agentic engineering, I’m reasonably confident this is the start of the development of the database.

That’s not to say that the plans for Relate weren’t discussed at length before August – I’d bet that they were, extensively – but when it comes to putting code and decisions to the record it started in earnest in August.

### Back in my day

You’ll recall that the original Neo4j release had open-source credentials. It’s fascinating to look back at what we can see on GitHub for the original database. Like Relate, there was a period of development that landed in the public repository in one batch. One difference: from the repo we can see that Neo4j was in development for about seven years before its first public commit in May 2007. Relate? About ten weeks.

Here’s a chart comparing the first 11 days of public history for each project. We’ve highlighted the commits that self-disclose the use of AI. This is a lower bound for the amount of AI-assisted development; anecdotally many of the other commits look extremely likely to be AI-generated due to the volume of code and density of the accompanying descriptions.

- AI listed as co-author
- No AI co-author
- Release bot
- 10, 100, 1,000 lines

## Data table

| Project | Commits | AI co-author | Median lines added | 
|---|---|---|---|
| Neo4j, from 24 May 2007 | 21 | 0 | 12 | 
| Relate, from 6 Nov 2026 | 453 | 365 | 217 | 

In those first 11 days, 365 of the 453 changes merged into Relate’s main branch (81%) had an AI co-author listed on the commit or somewhere on its pull-request branch.

### Collaborating and keeping everyone on the same page

Architectural and technical drift is a core challenge when engineering with agents. It’s not just the agents you have to worry about, it’s also your colleagues and collaborators also using *their own* agents. It’s too early to suggest we have anything resembling best practices but the Neo4j team’s approach to engineering context management is reasonable.

A core part of the Relate approach is the use of Architecture Decision Records. These take a number of forms. Most record a decision before the code is written, in a fixed shape: the context, the decision, the alternatives considered and why each was rejected, and the consequences. Others undo earlier ones: 32 of them mention withdrawing something. The rule is that an accepted record is never edited; a later change gets a new record, and the old one gains a Later references

 note pointing to it. This practice is key for retaining a clear lineage of the decisions that were made and the context behind any change in approach.

## Data table

| Day | New records | Total | 
|---|---|---|
| 28 Aug 2026 | 23 | 23 | 
| 29 Aug 2026 | 1 | 24 | 
| 30 Aug 2026 | 3 | 27 | 
| 31 Aug 2026 | 5 | 32 | 
| 1 Sept 2026 | 8 | 40 | 
| 2 Sept 2026 | 3 | 43 | 
| 4 Sept 2026 | 1 | 44 | 
| 7 Sept 2026 | 2 | 46 | 
| 9 Sept 2026 | 1 | 47 | 
| 12 Sept 2026 | 1 | 48 | 
| 16 Sept 2026 | 4 | 52 | 
| 17 Sept 2026 | 4 | 56 | 
| 18 Sept 2026 | 5 | 61 | 
| 19 Sept 2026 | 8 | 69 | 
| 20 Sept 2026 | 3 | 72 | 
| 21 Sept 2026 | 4 | 76 | 
| 22 Sept 2026 | 4 | 80 | 
| 23 Sept 2026 | 12 | 92 | 
| 24 Sept 2026 | 8 | 100 | 
| 25 Sept 2026 | 9 | 109 | 
| 26 Sept 2026 | 13 | 122 | 
| 27 Sept 2026 | 9 | 131 | 
| 28 Sept 2026 | 16 | 147 | 
| 29 Sept 2026 | 15 | 162 | 
| 30 Sept 2026 | 9 | 171 | 
| 1 Oct 2026 | 6 | 177 | 
| 2 Oct 2026 | 4 | 181 | 
| 3 Oct 2026 | 4 | 185 | 
| 4 Oct 2026 | 3 | 188 | 
| 5 Oct 2026 | 8 | 196 | 
| 6 Oct 2026 | 10 | 206 | 
| 7 Oct 2026 | 10 | 216 | 
| 8 Oct 2026 | 9 | 225 | 
| 9 Oct 2026 | 9 | 234 | 
| 10 Oct 2026 | 3 | 237 | 
| 11 Oct 2026 | 10 | 247 | 
| 12 Oct 2026 | 11 | 258 | 
| 13 Oct 2026 | 17 | 275 | 
| 14 Oct 2026 | 12 | 287 | 
| 15 Oct 2026 | 3 | 290 | 
| 16 Oct 2026 | 37 | 327 | 
| 17 Oct 2026 | 8 | 335 | 
| 18 Oct 2026 | 5 | 340 | 
| 19 Oct 2026 | 7 | 347 | 
| 20 Oct 2026 | 16 | 363 | 
| 21 Oct 2026 | 4 | 367 | 
| 22 Oct 2026 | 4 | 371 | 
| 23 Oct 2026 | 3 | 374 | 
| 24 Oct 2026 | 4 | 378 | 
| 25 Oct 2026 | 5 | 383 | 
| 26 Oct 2026 | 2 | 385 | 
| 28 Oct 2026 | 7 | 392 | 
| 29 Oct 2026 | 10 | 402 | 
| 30 Oct 2026 | 4 | 406 | 
| 31 Oct 2026 | 14 | 420 | 
| 1 Nov 2026 | 13 | 433 | 
| 2 Nov 2026 | 9 | 442 | 
| 3 Nov 2026 | 13 | 455 | 
| 4 Nov 2026 | 14 | 469 | 
| 5 Nov 2026 | 2 | 471 | 
| 6 Nov 2026 | 10 | 481 | 
| 7 Nov 2026 | 7 | 488 | 
| 8 Nov 2026 | 10 | 498 | 
| 9 Nov 2026 | 8 | 506 | 
| 10 Nov 2026 | 9 | 515 | 
| 11 Nov 2026 | 12 | 527 | 
| 12 Nov 2026 | 11 | 538 | 
| 13 Nov 2026 | 8 | 546 | 
| 14 Nov 2026 | 9 | 555 | 
| 15 Nov 2026 | 1 | 556 | 
| 16 Nov 2026 | 3 | 559 | 
| 17 Nov 2026 | 6 | 565 | 
| 18 Nov 2026 | 4 | 569 | 
| 19 Nov 2026 | 4 | 573 | 
| 20 Nov 2026 | 6 | 579 | 

The records are on their way to becoming data. A record proposed on 18 November treats the folder of records as a Relate database. Relate can already open a folder of markdown files as a graph, reading each file’s frontmatter as properties and its `[[wikilinks]]` as relationships. Loaded that way, an agent can ask with one Cypher query which decisions a record depends on, or which ones a withdrawal undid. Here are the records as that graph, linked wherever one references another:

A key challenge when working with agents is that of context management, but one symptom of bad context management is an agent inaccurately disclosing whether or not they were able to use or access a piece of context.

Relate’s own launch checklist caught one: the agent skill it ships to users described the vector index as an approximate HNSW index, while every docs page said it was an exact scan. It might not sound like much but there are countless potential conflicts hidden from view in all agent-driven codebases.

The Relate team also leaned on the usual approach for AGENT law enforcement – their 665-line “agent contract” AGENTS.md contains the usual requests and pleas to avoid typical agentic pitfalls. Note that guidance in AGENTS.md is advice to the agents and doesn’t prevent them from misbehaving. For this the developers have to turn to deterministic constraints.

The guidance in decision records isn’t limited to engineering decisions. Human direction shows up in them as the maintainers want…

, because AGENTS.md bans people’s names from the records (roles, not people

). My favourite is one about the shell: The maintainers want light client-side delight in the interactive shell.

 This resulted in mascot Archie, who also runs, jumps and ducks through the shell’s easter eggs as pixel art.

Archie arrives in a season of agent mascots: OpenAI’s dots, xAI’s Grok Bots and Meta’s Jolly all launched this autumn.

The delight extends to a text adventure: `relate-dungeon`, a sidequest of a Relate extension storing gamestate in a graph. It was written in Python first, tested statement by statement against the engine, then ported to Rust, and along the way it turned up real engine bugs that are cited by ticket in its source.

### Marketing is on their own

When we think of company product context, there’s a desire for product marketing positioning to be in sync with the engineering capabilities shipped by the team. Therefore, it’s logical for marketing collateral and websites to be colocated in the same repository as the core product.

For Relate, however, the marketing site was split out from the rest of the repo just before launch. Its own repository was created on 4 November, and on 8 November the cookbook and the browser playground followed it out. The records give practical reasons: the site’s tooling sat beside the engine

, every recipe edit ran this repository’s CI

, and each deploy rebuilt the engine for a single page

. My guess is that the artefacts, guardrails and build processes of the main product repository are too heavyweight for the typical marketing flow, even if banished to a sub-repository. The split is likely also a firewall, limiting the damage a stray vibe-coding GTM team can inflict on the core product and pipelines. It also leaves the marketing free to drift from the reality of the codebase, usually in the flattering direction.

### Archie dreams of the night shift

In our new agentic reality, a 24/7 engineering team is the dream.

Relate’s plan gives agents 03:00 to 07:00 Berlin time, when the team is usually offline, to work through what AI code review has left open, one small batch a night. A backlog autopilot would take small tickets all the way to a merged pull request, with its limits already set: Budget spent and not green → the give-up path. Never a sixth round.


We’re not there yet. The tooling has been in the repo since its first public commit, but the design record is still marked proposed, the workflow is switched off and has never run, and so nothing from the night has shipped.

For now, the night shift is the team. The commits in those early hours come from people working with their agents.

## Data table

| Hour | Commits | 
|---|---|
| 00:00 | 66 | 
| 01:00 | 62 | 
| 02:00 | 61 | 
| 03:00 | 56 | 
| 04:00 | 27 | 
| 05:00 | 11 | 
| 06:00 | 8 | 
| 07:00 | 11 | 
| 08:00 | 15 | 
| 09:00 | 39 | 
| 10:00 | 38 | 
| 11:00 | 25 | 
| 12:00 | 38 | 
| 13:00 | 25 | 
| 14:00 | 39 | 
| 15:00 | 56 | 
| 16:00 | 43 | 
| 17:00 | 31 | 
| 18:00 | 33 | 
| 19:00 | 26 | 
| 20:00 | 29 | 
| 21:00 | 34 | 
| 22:00 | 43 | 
| 23:00 | 64 | 

### Model Behaviour

Here’s an example of something that takes up a lot of consideration today but I suspect won’t be as important in a year or less: model selection.

In the Relate repo, a variety of models are used for different purposes. In the 453 commits of its first 11 public days, the co-author credits name Claude Sonnet 5.5 169 times, Claude Code 99 times, Cursor 9 times, Claude Fable 5.2 5 times and Claude Opus 5.5 3 times.

So far, so frontier, but this isn’t the full picture. The AI code reviewers default to open-weight models served by Fireworks, which is cheaper inference: Fireworks’ `glm-fast-latest` router, which sends each request to whichever GLM model Fireworks currently serves as its fast option. The reviewer can change underneath them without a commit.

LLMs and new decision models are extremely capable classifiers. It’s therefore natural that they are strong when matching tasks to the most appropriate model. There’s work to be done here before this is commoditised, but it’s already a shift we can see in the ADR trail: one record pinned Kimi K3 for reproducibility, then a later one switched to a GLM router and accepted the drift.

### Magpie development and architecture

A core revolution in the development of software now is that you can point agents at an existing implementation or, the whiff of an existing implementation, and, given a good enough (generally-available) model and sufficient tokens (aka money), they’ll be able to build it.

The Relate ADRs are a little cagey about mentioning competitors but there are a few obvious technical decisions borrowed from the neighbours.

Columnar storage and compressed sparse row (CSR) adjacency, both familiar from analytical engines like KuzuKuzu#45 of 162Property graphEmbeddedOpen sourceAn embedded property graph database built for fast analytical workloads, developed as the successor to Graphflow.Profile →Website ↗Since Nov 2022, show up early: snapshots are columnar Parquet tables and live records are a typed CSR.

The repository also cites specific precedents:

- MemgraphMemgraph#3 of 162Property graphServerBUSL-1.1An in-memory property graph database with ACID transactions and strong consistency.Profile →Website ↗Since May 2020’s parallel index build
- The query-latency suite borrows its 30 benchmark queries from Prashanth Rao’s graph-benchmark-ldbc and its secondary indexes from LadybugDBLadybugDB#12 of 162Property graphEmbeddedOpen sourceA community fork of Kuzu.Profile →Website ↗Since Nov 2025’s build script.
- The spatial index uses the `rstar`crate.

DuckDB is the most cited out of all other systems, along with a few mentions of SQLite. The very first storage decision opens: The engine should feel like DuckDB.


Relate even borrows quirks from… Neo4j. Integer division at the 64-bit limit deliberately reproduces a Neo4j quirk (a silent, mathematically wrong wrap) for cross-engine portability

. Neo4j is also the referee: expected test results are verified against a real Neo4j instance, so that a model-written implementation cannot self-confirm against model-invented expectations

.

Other paths were abandoned along the way. The first design stored Parquet snapshots on S3; engine S3 support was later removed because it coupled every embedded copy to AWS dependencies, and object storage for the managed service belongs to memorydb-cloud

. An earlier runtime called GraphStore, backed by Lance with a direct sync to Neo4j, was withdrawn because keeping two runtimes split the language coverage.

## Some real craft

RelateRelate#48 of 162Property graphEmbeddedOpen sourceAn embedded, in-memory property graph database written in Rust by Neo4j for AI agent memory and sandboxes, released as an experimental…Profile →Website ↗Since Nov 2026 shows a team with deep database experience using agents to squeeze years of work into weeks. As GDB-Engines attests: if Neo4jNeo4j#1 of 162Property graphServerOpen sourceA property graph database that stores data as fixed-size records in linked lists for index-free adjacency traversal.Profile →Website ↗Since 2007 can do this, anyone can. So what separates databases now? For the moment, expertise, brand recognition and an existing user base, and Neo4j has plenty of all three.

Eifrem himself doesn’t think a database is vibe-coding territory. On Latent Space: “Especially as a database company, like man, there’s some real craft in that.”

swyx agrees in part: “you guys test very well… because you can test so much, then you can vibe code more.” Relate’s tests are checked against a real Neo4j.

Follow the line a bit further into the future, though, and the vendor release starts to look optional. If an agent can be pointed at an existing implementation and build it, it can be pointed at a task and build only as much database as that task needs: an embedded store with appropriate indexes, just enough query language support for the odd human who will care to take a look. When the task outgrows it, the agent extends it, just in time, the way it would extend any other bit of code.

There are wider questions around technology selection. We’re at an inflection point where it’s not possible to determine if the process by which your agent chooses a technology is steered by model familiarity, post-training or the impending prevalence of generative AI #ads.

Anyone with experience running a company will Relate to Neo4j’s dilemma. Staying relevant to the bots meant going back to their roots and embedding themselves (quite literally) into the agentic developer workflows of tomorrow, with a fresh product built by the very same agents it’s hoping to win over.

Eifrem put the logic plainly on a podcast in January, ten months before Relate shipped:

I look at it as I have to win this next thing because if I don’t, whatever I’ve built to date I may not have left to protect.
