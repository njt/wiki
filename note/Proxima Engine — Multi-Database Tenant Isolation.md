# Proxima Engine — Multi-Database Tenant Isolation

Proxima Engine is an open-source Rust data plane (~27,000 lines in one crate, `crates/proxima-engine`) that connects applications — keeping their existing database drivers untouched — to thirteen database backends and enforces cryptographic tenant isolation at the protocol level. It is the customer-side half of the commercial Agata Proxima product: a cloud control plane handles management, but every enforcement decision happens on the customer's own node. What makes it worth reading is not the SaaS wrapper but the security engineering: fail-closed parsing, signed tokens with bounded revocation leases, a hash-chained evidence ledger, and a formal isolation model shared across all thirteen providers.

---

## Architecture

**Cloud/Engine split with an explicit authority boundary.** The public repo is the Engine only. The control plane (organization-scoped resources, provider catalogue, encrypted credential delivery, deployment orchestration) is proprietary, and the interface between them is deliberately narrow: signed, node-bound configuration deployments that the Engine must validate and acknowledge, and signed heartbeats/evidence flowing back. `policy_deployment.rs` states the principle in a comment: *"A deployment is not enforceable merely because its document parses"* — cross-field consistency between deployment, assignment, target and provider key is checked before any policy becomes active.

**Two provider modes.** `native_provider_runtime.rs` dispatches between:
- **Protocol gateways** for networked databases: PostgreSQL wire (`session.rs`, `protocol.rs` — hand-parsed startup packets and frontend/backend frames), MySQL/MariaDB via a vendored `opensrv-mysql` (`mysql_gateway.rs`), MongoDB OP_MSG (`mongodb_gateway.rs`, 48 MB message cap, 100k-document sequence cap, SCRAM-SHA-256 brokered auth), Redis RESP2 (`redis_gateway.rs`), and SQL Server TDS 7.4 with LOGIN7 login assignment (`sqlserver_tds_gateway.rs`).
- **Native authorization integrations** for everything else: DynamoDB IAM `LeadingKeys` partition-key conditions (`dynamodb_tenant.rs`), Cassandra keyspace-per-tenant grants, Elasticsearch/OpenSearch tenant index namespaces + provider roles, SQLite as one database file per tenant with path controls, Oracle as a dedicated schema owner with least-privilege grants.

**A single monolithic binary, many faces.** `main.rs` (3,823 lines) runs the PostgreSQL data path plus reconcilers; separate `bin/` targets (`proxima-mysql-gateway`, `proxima-mongodb-gateway`, `proxima-redis-gateway`, `proxima-sqlserver-tds-gateway`, `proxima-kubernetes-controller`) run each gateway. A Helm chart and HAProxy/PgBouncer configs round out deployment.

**Durable runtime reconciliation.** `runtime_reconciliation.rs` models node configuration state as an explicit phase machine — `Empty → Staged → Applying → Applied/Failed/Revoked` — with the invariant that a decrypted bundle is *not* applied: the Applied transition requires provider runtime activation plus passing health/isolation checks. This is a Kubernetes-style desired-versus-applied pattern applied to security configuration.

## Key techniques

- **Signed tenant tokens, fail-closed.** `tenant.rs` verifies HMAC-SHA-256 `v1` tokens (≥32-byte secret, previous-secret rotation window), carrying tenant ID, expiry, a SHA-256 revocation fingerprint, and an emergency flag. Errors are an exhaustive enum (`TenantTokenError`); an unassigned tenant is a hard failure, not a default-allow.
- **The 20-second authorization lease.** Revocation works on a bounded lease: nodes hold a signed revocation snapshot with a 20-second lease; if the snapshot can't be refreshed, `main.rs` (line ~2771) *blocks new sessions and terminates active tenant sessions* rather than continuing on stale state. Late-arriving snapshots past their lease are discarded. Revocation propagation is therefore bounded by construction, not by best effort.
- **Parser-based operation classification, deny-by-default.** `operation_policy.rs` classifies SQL with `sqlparser` and rejects multi-statement input, unknown statement types, stored procedures and admin commands outright. CQL gets a cruder first-keyword classifier with the same fail-closed shape, and Cassandra schema administration is simply never admitted to tenant sessions. The allow-list semantics are subtle and documented: an *empty* list means "no custom restriction requested", not "everything allowed" — isolation itself is never weakened by an empty policy.
- **Formal isolation model as a test.** `tests/formal_isolation_model.rs` (595 lines) is a bounded, provider-agnostic state model — `Principal`, `Binding` with `Active/RevocationPending/Revoked` — that checks common invariants across all thirteen providers independent of database I/O. Each provider's acceptance suite then proves its adapter's native behavior separately. The layering (shared invariants formally, provider specifics empirically) is the most interesting verification idea in the repo.
- **Hash-chained attestation ledger.** `attestation.rs` appends hourly evidence blocks to a JSONL file with `previous_block_hash` chaining; before appending, it *re-verifies the existing chain and refuses to append if verification fails*. Delivery to the cloud (`main.rs`) handles the interesting distributed case: a CONFLICT response whose `expected_previous_block_hash` equals the local block hash is treated as a lost success (idempotent acceptance), while any other conflict stops delivery and preserves the evidence rather than rewinding.
- **Break-glass with replay protection.** Emergency tenant tokens are capped at 15 minutes, one-time-use with a disk-backed replay store, and every use emits a strict-schema `security.break_glass.used` event to an outbox. Isolation is never suspended — break-glass grants access, not exemption.
- **Session identity as an immutable binding.** In the MySQL gateway, the authenticated principal is immutable for the connection's life, upstream connections are established only after authentication, and a session's pool is retained but the checked-out connection is never returned to it — a per-session carve-out that avoids cross-tenant connection reuse even at the cost of pooling efficiency. Auth salt is built from raw UUID bytes (two UUIDs, 20 bytes) to keep the full 160 bits of MySQL nonce entropy.
- **Security circuit breaker and canary probes.** `security_breaker.rs` is a per-peer failure tracker (threshold 5, 60 s window, 300 s cooldown, 10k tracked peers, fail-closed by default); `canary_probe.rs` and `threat_detection.rs` add runtime health and anomaly checks feeding Prometheus metrics.

## Design decisions

The project optimizes for **verifiability over convenience**, everywhere. Parser allow-lists sacrifice SQL dialect coverage (a GenericDialect classification will reject legitimate statements) to guarantee no statement is *guessed* into a weaker class. The 20-second lease sacrifices availability (sessions die when the snapshot can't refresh) to make revocation a bounded-time guarantee. The never-returned pool connection sacrifices connection churn performance to make cross-tenant session contamination structurally impossible. Even the attestation ledger's refusal-to-append-on-broken-chain trades write availability for evidence integrity.

The Rust dependency list is a statement in itself: rustls/ring (no OpenSSL), zeroize for secrets, and one first-class client library per protocol (`tokio-postgres`, `mysql_async`, `mongodb`, `tiberius`, `scylla`, `rusqlite`, `oracle-rs`) — meaning the gateways are not just byte proxies but semantically-aware adapters. The trade-off is a very large maintenance surface: thirteen providers × protocol evolution × provider-specific revocation semantics, mitigated by the shared policy/model layer.

The commercial shape is also a decision: the enforcement plane is open source while the control plane is a paid cloud service, so a customer can audit the code that holds their tenant boundaries but must trust (and pay for) the configuration delivery path.

## Comparison notes

- [[A Convention Is Not a Constraint]] argued for backing tenant-isolation conventions with a physical constraint — a per-tenant PostgreSQL role whose grants confine the connection. Proxima Engine is that idea industrialized: the same role-and-grant mechanism, but token-signed, leased for revocation, and repeated across thirteen databases.
- [[Multi-Tenant Best Practices Can Backfire]] lists the trade-offs of implicit tenant context, global query filters and database-per-tenant. Proxima picks one of those trade-offs deliberately and repeatedly — per-tenant roles/namespaces/files/fileservers rather than shared-table row filtering — and adds the missing piece Comartin complains about: an explicit, verifiable enforcer in the path.
- [[Nubase]] approaches the same problem from the application-platform side (database-per-tenant inside a self-hosted backend); Proxima is the infrastructure-layer counterpart — driver-agnostic, protocol-aware, and provider-plural.
- The attestation ledger's hash chain and refuse-to-append-on-corruption behavior echoes the append-only, tamper-evident audit patterns in [[Safety and Governance for LLM Systems (Stack Overflow Blog)]], applied here to database tenancy evidence rather than agent governance.
- On the verification layering: the formal-model-as-test approach rhymes with [[Agentic Verification]]'s argument that property/formal checks beat spot testing — here formal invariants are shared across providers and empirical suites handle the provider-specific remainder.

#tool #project #security #databases #multi-tenant

---
*Sources: [[raw/proxima-engine]], [[summary/proxima-engine]]*
*Last updated: 2026-12-27*
