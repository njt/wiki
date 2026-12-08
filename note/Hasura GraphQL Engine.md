# Hasura GraphQL Engine

Hasura is an open-source engine that turns existing databases into a single, composable, permission-aware GraphQL API. This repo holds both generations of that engine — a mature ~141K-line Haskell monolith (V2) and its ~115K-line Rust rewrite (V3) built around a data-connector protocol — and, unusually for a database product, an exemplary set of agent-facing documentation: a root `AGENTS.md` and a `v3/CLAUDE.md` that reads as a harness spec for a coding agent working in the codebase.

---

## What it is

Hasura sits between your databases and your frontend. You point it at Postgres (and its flavors), MongoDB, ClickHouse, or MS SQL Server, and it generates a GraphQL schema from the database schema at runtime, with row- and column-level authorization expressed as predicates baked into the compiled queries. V3 extends this to arbitrary sources through the Native Data Connector (NDC) spec, with official connectors open-sourced separately (ndc-hub) and custom connectors writable in TypeScript, Python, or Go SDKs.

## Architecture

The mono-repo holds two engines plus a shared console, CLI, and metadata types:

- **V2 (`server/src-lib/Hasura/`, Haskell)** — a 528-file server organised by concern: `Backends/`, `GraphQL/`, `Metadata/`, `Authorization/`, `Eventing/`, `RemoteSchema/`, `Cache/`. Metadata (RQL) is resolved into a compiled in-memory schema with a cache layer (`Cache/`), invalidated on metadata changes. V2 executes queries directly against Postgres via its own IR, and supports remote-schema joins and event triggers.
- **V3 (`v3/crates/`, Rust)** — a workspace of ~20 crates: `open-dds` (the Open Data Domain Specification types), `metadata-resolve` (validation and staged resolution into `stages::Metadata`), `plan` and `plan-types` (query planning: filters, order-by, aggregations, `JoinLocations`, `QueryExecutionTree`), `execute` (execution of the tree against NDC agents, including `remote_joins` and `remote_predicates`), `auth`, `graphql`, `jsonapi`, and a plugin system.

**The V3 innovation is delegation.** The engine never touches a database. It compiles metadata into an execution tree, sends an abstracted query IR over HTTP to a NDC agent, receives row sets, and stitches joins itself — including *remote predicates*, where a filter that references a different data source is pushed into the execution plan (`replace_predicates_in_query_execution_plan`). Authorization lives centrally in the engine (`crates/open-dds/src/authorization.rs`, `permissions.rs`), so permissions are enforced identically regardless of what the connector executes.

Plugins are lifecycle hooks resolved from metadata (`LifecyclePluginConfigs`): pre-parse, pre-NDC-request, pre-NDC-response, pre-response, pre-route — a middleware pipeline around query execution, shipped with example connectors to make the contract concrete.

## Key techniques

- **Metadata as the product.** The GraphQL API is a pure derivation of OpenDDS metadata. `metadata-resolve/src/lib.rs` is explicit that nothing outside `stages::resolve` may know the internal structure of resolved metadata — a hard module boundary that makes the resolver testable in isolation. This is spec-driven development applied to an API surface: the spec (OpenDDS + NDC) is the durable artifact, the engine is a compiler for it.
- **Two-phase planning.** `plan-types` separates `QueryExecutionPlan` from execution; `JoinLocations` tracks where the engine must stitch connector responses together. Cross-source predicates are rewritten into the plan rather than executed per-row, so authorization filtering of remote joins happens structurally, not post-hoc.
- **Protocol-versioned connectors.** NDC has v0.1 and v0.2 (`NdcVersion`, `NdcV01CompatibilityError`), and the test infrastructure runs both versions side by side — the connector boundary is treated as a real, versioned API, not an internal detail.
- **Agent-facing test documentation.** `v3/CLAUDE.md` maps every test suite to the behavior it validates ("will catch / will not catch"), names the coverage gap in `routes.rs` outright, and gives exact snapshot-update commands (`UPDATE_GOLDENFILES=1`, `cargo insta review`). This is the same discipline as turning review comments into lint rules: institutional knowledge encoded where the agent will actually read it.

## Design decisions

- **Rewrite, don't evolve.** V3 abandons Haskell and V2's direct-execution model rather than incrementally migrating. The cost is two engines in one repo indefinitely; the gain is that the connector protocol could be designed clean, and multi-source support stopped being a special case.
- **Correctness over raw speed in V3 tooling:** clippy pedantic warnings enabled workspace-wide, `print_stdout` banned, codegen-units=1 for release builds — a team optimising for a large contributor surface, including agents, rather than build times.
- **Deferred maturity:** the repo openly labels specs "unstable until officially released" (dc-agents) and documents what its own test suite *misses* — a candid trade of polish for velocity during the V3 transition.

## Comparison notes

- [[Cobalt — GraphQL from TypeScript]] also generates a GraphQL API from typed artifacts, but from code the developer writes; Hasura derives the API from *data* itself, making the database schema the source of truth and the API a compiled artifact.
- [[Malloy]] attacks the same "typed API over databases" problem from the query-language side; Hasura's answer is protocol + compiler, Malloy's is a semantic modeling language — both bet that the durable artifact is the model, not the query.
- The repo's `AGENTS.md`/`CLAUDE.md` pair is a live example of the pattern [[Steering Claude Code]] taxonomises (steering files plus tool-specific conventions) and matches [[The Clanker Constitution]]'s "protect existing work" ethos: hard-wrap commits, never rebase-merge, run the full cabal build as a final pass before concluding.

---

#tool #project #database #graphql #rust #haskell

---
*Sources: [[raw/graphql-engine]], [[summary/graphql-engine]]*
*Last updated: 2026-12-08*
