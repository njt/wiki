# Iceberg Is Finally Usable (Ritschel)

Nico Ritschel's field report on taking a 15-billion-row Kinesis clickstream table from AWS S3 Tables (managed Iceberg) to a nearly fully DuckDB stack: profiling why delete files choked DuckDB 1.5, landing the fix upstream via an AI-assisted optimization, and consolidating ingestion and transformation on DuckDB 2.x served through his own Duckflight Postgres-wire extension — with the thesis that a DIY query engine is now cheap enough to beat a managed warehouse on both cost and capability.

---

## What happens in it

Ritschel opens with a verdict — "We have finally made it to the promised land. After years of committees grinding through specs, Iceberg is finally usable" — and a personal arc: Spark/Scala and Hive Metastore a decade ago, then DuckDB "hit me in the face." He watched DuckLake iterate v1→v3 and the Quack protocol one-up Arrow Flight, but judged them unbettable: "DuckLake felt like more of a research project and only DuckDB enthusiasts... even really know about the Quack protocol, never mind BI tools." He speculates AWS's DuckLabs acquisition will funnel those innovations into Iceberg and Arrow proper.

So he bet on boring: Iceberg on AWS, S3 Tables as the sink for Kinesis Delivery Streams, motivated by "a single copy of data for the sake of simplifying privacy compliance." For a few hours everything worked. Then "the delete files piled up and queries simply did not finish." Trino, Spark and StarRocks worked; DuckDB didn't, and he "couldn't accept this."

## The fix

The diagnosis is the best part of the piece: equality deletes were being evaluated per row via bound expressions, "churning through millions of heap-allocated expression objects and std::unordered_map lookups." His replacement — a direct hash-probe fast path over a sharded flat hash filter — cut peak memory roughly 5x and took queries from 10+ minutes to 28 seconds on 15 billion rows.

He used Anthropic's Fable model to port optimizations from engines that worked. At the time DuckDB's contribution policy barred AI-written code, so he "patiently filed a few issues and toyed around with my forked extension" — a striking snapshot of the exact moment OSS governance collided with agentic contribution.

> "And then it struck me that no one was going to fix my specific problems with a query engine at the pace I needed."

That line is the pivot of the piece. It's not a complaint about the DuckDB team (he became a trusted contributor, with later PRs "accepted with less scrutiny"); it's the recognition that vendor-roadmap latency is now a solvable problem for a sufficiently motivated individual with an LLM.

## Where it lands

Months into DuckDB 2.x, all ingestion and transformation pipelines run on DuckDB. The one wrinkle: "S3 Tables' managed compaction occasionally fails, so I keep an ad-hoc Spark job around as a fallback." Duckflight (a year-old hobby Postgres-wire DuckDB server, wrapped as an extension, then as an MCP server) lets Claude and ChatGPT query "without a middleman," while dashboards stay in Hex. The coda is pure builder essay: "you can just do things," and the cost profile of DIY lets him run workloads he wouldn't hand a managed warehouse.

## Take

This is a good example of a genre that barely existed three years ago: the solo engineer out-engineering a platform team by forking the bottleneck. A few honest caveats. First, the "DIY stack is on autopilot" claim leans on managed AWS underneath — S3 Tables, Kinesis Delivery Streams, occasional Spark fallback — so this is DIY query compute, not DIY infrastructure; the cost story is real but narrower than the framing suggests. Second, the anecdote quietly indicts Iceberg's delete-file design: a format that ships an encoding (per-row equality deletes evaluated as bound expressions) that takes 10+ minutes on a table its own vendors' engines handle fine has usability debt the committee process didn't catch — which makes the "finally usable" thesis partly a story of one contributor's patch, not of the spec maturing. Third, the Fable-assisted port raises a provenance question he's transparent about but doesn't dwell on: how much of the 28-second result is his architecture, and how much is ported prior art from Trino/Spark codebases? Probably the porting mattered more, and he'd likely agree.

Still, the combination here — production lakehouse, 15B rows, AI-assisted upstream contribution, MCP as query surface, "you can just do things" — is a dense snapshot of where the data stack and the agent stack are colliding.

## Related pages

This strengthens [[DuckLake — SQL as a Lakehouse Format]] with the field counterpoint: DuckLake's author-side vision is elegant, but Ritschel explains why a practitioner still bet on Iceberg — ecosystem gravity and BI-tool inertia — and reports the AWS acquisition he expects to fold DuckLake ideas back into Iceberg. It complicates [[Open Table Formats (Databricks)]]'s vendor-neutral explainer with the grittiest part of the format's reality: delete files as a live query-engine performance cliff, and managed compaction that occasionally fails. It nuances [[DuckLake Performance Tuning (MotherDuck Webinar)]]'s "metadata in the wrong spot" case against Iceberg: here Iceberg's problem wasn't metadata but delete-file execution, and a single contributor's hash-probe fix closed the gap. And it echoes [[FastBCP vs DuckDB — SQL Server to Parquet Benchmark]]'s pattern of the DuckDB ecosystem being extended by practitioner-driven, AI-assisted tooling rather than vendor roadmaps.

---

*Sources: [[raw/iceberg-is-finally-usable]], [[summary/iceberg-is-finally-usable]]*
*Last updated: 2026-12-25*
