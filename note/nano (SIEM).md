# nano (SIEM)

nano is a self-hosted, open-core SIEM written in Rust: Vector parses incoming security logs into the OCSF schema and writes them to ClickHouse, `nano-api` handles rules/alerts/users on PostgreSQL, `nano-search` executes analyst queries in nPL (a Splunk-style piped query language), and `nano-jobs` runs scheduled detections. It matters to this wiki as a rare, fully-readable example of a production log-analytics query engine — a piped-language parser, a SQL generator tuned to ClickHouse's index structures, and a distributed rule scheduler — plus an unusually serious take on shipping infrastructure as a coding-agent skill.

---
Tag: #tool #project #database #security #observability

## Architecture

A Docker Compose service topology (diagrammed in the README):

```
Vector (parse to OCSF) → ClickHouse (events)
nano-api :3000 → PostgreSQL (rules, alerts, users, audit)
nano-search :3002 → ClickHouse (queries, field stats)
nano-jobs → scheduled detections, Git rule sync
```

Both databases are mandatory — the stack refuses to start without either. The Rust workspace (~640K lines total) splits:

- **`nanosiem-core`** (~470K lines, 109 modules) — everything: the query engine (`query/`), detection scheduling (`detection/`), OCSF schema (`schema/`), Vector parser config generation (`parsers/vector_config/`), auth, crypto, feeds, health.
- **`nanosiem-api`** (~78K lines) — pure HTTP request handling via axum; background jobs deliberately live in a separate `nanosiem-jobs` binary.
- **`nanosiem-search`** (~14K lines) — the search service, with its own admission control, inflight limits, cache and IP allowlist layers.
- **`tools/`** — a synthetic-event generator (`event-core` with attack-scenario profiles: lateral movement, exfil, persistence), a load tool (`log-blaster`), and an injector that replays kill-chain scenarios. The test tooling treats attack simulation as a first-class artifact.

## Key techniques

- **Piped query language compiled to ClickHouse SQL.** `nanosiem-core/src/query/parser.rs` parses nPL with nom combinators (EBNF documented in the header); `query/clickhouse_sql_gen.rs` (~6,300 lines) compiles the AST to SQL. The generator emits `hasToken()` for keyword searches specifically to leverage ClickHouse's `tokenbf_v1` bloom-filter indexes, falling back to `position()` for tokens with special characters, and uses JSONExtract for metadata field access.
- **Paranoia-grade parser limits.** Max 25 pipe commands (each pipe becomes a SQL CTE stage — unbounded pipes means CTE-explosion DoS), max nesting depth 50, and a bounded operator-chain length with an explicit comment explaining that unbounded LEFT-NESTED ASTs stack-overflow the worker process via *uncatchable abort*. Subsearch results are clamped to 10,000 rows (max 100,000 via `maxout`) to prevent OOM from unbounded JOINs. This is a query language designed assuming hostile users.
- **Data-driven OCSF field resolution.** `schema/ocsf.rs` loads a promoted-field manifest (`docs/ocsf/events/promoted.json`) into a `OnceLock` registry at startup rather than generating a Rust enum at build time. Promoted dotted paths (`src_endpoint.ip`) resolve to physical columns; everything else resolves to JSONPath against the stored `event` JSON column; unknown vendor data goes to an `unmapped` column. A consistency test gates the manifest against the DDL.
- **Two detection latencies.** Scheduled rules run through a distributed scheduler; simple IOC-matching rules are additionally compiled into ClickHouse materialised views (`detection/materialized_view.rs`) for 10–30 second detection. Writers are serialised across nodes with a PostgreSQL advisory lock plus a local semaphore, keyed by rule UUID, with the connection closed on drop so a cancelled task can't leak the lock back into the pool.
- **Leaderless scheduling via `SELECT FOR UPDATE SKIP LOCKED`.** `detection/distributed_scheduler.rs` replaced an advisory-lock single-leader scheduler: every API node claims batches of due rules, executes them concurrently, and stale claims from crashed nodes are reclaimed automatically — self-healing without leader election. Per-rule outage trackers (one per failing rule, bounded) prevent one broken rule from escalating or masking others.
- **SQL round-tripping.** Alongside nPL→SQL there is `query/sql_to_npl/convert.rs` (~2,400 lines) converting SQL *back* to nPL, plus a `generated_sql_tripwire` test module — the generated SQL is itself under test.

## Design decisions

- **Optimising for the bloom filter, not the benchmark.** The whole SQL generator is shaped around one physical detail: tokenbf bloom indexes on the event table. Keyword predicates are rewritten so index pruning actually fires; a comment cites a specific ticket (NAN-1381) where `lower(col)` orphaned every bloom index and caused full scans. The trade is generator complexity in exchange for predictable scan behaviour.
- **Security product, security posture.** The parser treats queries as attacks; the search service has admission control, inflight caps, denied-source audit logging and IP allowlists as separate wiring-tested layers; a Nano Pipe preview worker runs in a sandbox with "nothing inherited" (started before tracing, config, or pools exist). Notably, generated-SQL tripwire tests enforce that the query layer can't drift into dangerous SQL silently.
- **Open-core with a clean seam.** AGPL core, enterprise features (HA, object-storage tiering, Kubernetes, air-gapped) behind a license checker compiled in via feature flags (`#[cfg(feature = "enterprise")]`), with in-place conversion between tiers.
- **Operators deploy it with an agent.** `skills/nano-deploy/SKILL.md` is a full deployment skill for Claude Code/Codex: preflight is read-only and aborts on any FAIL, every mutating step needs its own confirmation, destructive commands (`docker compose down -v`, `rm -rf`, `helm uninstall`) need a separate explicit yes, secrets never appear in output or on command lines, and rule 5 flatly forbids weakening security (`sudo install.sh`, skipping TLS preflight) to make a check pass. It is one of the most concrete published examples of safety rules written *for* an agent operating production infrastructure.

## Comparison notes

- Unlike [[chDB]], which embeds ClickHouse as a library, nano treats ClickHouse as a remote columnar backend and invests its engineering in the layer above: query language, index-aware SQL generation, and detection scheduling — the parts ClickHouse doesn't give you.
- [[Postgres CDC in ClickHouse, A Year in Review]] covers the ingest side of the same ClickHouse/Postgres pairing; nano instead uses Postgres only for control-plane state (rules, users, audit) and Vector for the data plane, a cleaner split than CDC bridging.
- [[QueryBrew — System-Agnostic SQL-to-SQL Query Optimization]] optimises SQL across engines generically; nano's generator is the opposite bet — deeply ClickHouse-specific (bloom indexes, `toStartOfMinute` bucketing, CTE-per-pipe-stage) because it owns both the language and the storage schema.
- The `nano-deploy` skill's read-only preflight and per-step consent rules are a production-grade instance of the guardrail instincts in [[The Agentic Product Standard v2.0]] and [[Agent Skills Library (dzhng)]] — infrastructure vendors are now shipping their own agent harnesses as product surface.
- The distributed scheduler's SKIP LOCKED work-claiming is the same pattern family as the queue-based designs discussed in [[Queues Don't Fix Overload]] — here used for horizontal scaling of rule execution rather than overload absorption.

---
*Sources: [[raw/nano]], [[summary/nano]]*
*Last updated: 2026-12-13*
