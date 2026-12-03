# PQC — Post-Quantum Readiness Audit CLI

`pqc` (recursiveascent, v0.1.0, MIT) is a read-only Rust tool that audits machines and named endpoints for post-quantum cryptography readiness against the December 2026 NSA advisory and CNSA 2.0. What makes it worth wiki attention is not the crypto policy — it is that the entire CLI is designed as a *reliable instrument for a coding agent*: canonical JSON envelopes, unambiguous exit codes, prompt-injection-proof remediation packets, and an embedded agent skill that encodes the fix-and-verify workflow.

---

Two crates (~10k lines): `crates/pqc-core` (discovery, collectors, evaluator, store, report, packets) and `crates/pqc-cli` (thin binary). Data flows one way: **collect → snapshot → evaluate → report/prompt**.

- **Collectors** (`collect/local.rs`, `collect/ssh.rs`, `collect/tls.rs`, `collect/webconf.rs`) gather facts: `~/.ssh`, `sshd -T`/`ssh -G` output, cert bundles, `age`/`sops` identities, WireGuard/Tailscale, web-server TLS configs, and live SSH `KEXINIT` / TLS handshakes on hosts you explicitly name. Everything lands in a normalized evidence model (`evidence.rs`) whose `Role`/`Binding` enums capture how a key relates to its relying party (Accepted, Configured, Advertised, ProvedPossession, Unbound…).
- **Evaluator** (`policy.rs`) is pure — no clock, socket, database, or environment — so any snapshot can be re-scored offline under any profile. The policy is a data file, `policy/v1/bundle.json`, embedded via `include_str!`: each rule maps a wire alias to a verdict *per profile*, with citation of sources.
- **Store** (`store.rs`) is SQLite with immutable snapshots; collection happens outside transactions and each publication is one `BEGIN IMMEDIATE`, so a killed process publishes nothing. An OS file lock (`acquire.lock`) serializes active probes.
- **Packet generator** (`packet.rs`) and HTML renderer (`html.rs`) are the two output surfaces.

**Key techniques:**

- *Catalog ids instead of raw strings.* `Policy::recognize` maps every wire identifier (SSH KEX names, TLS groups) to a catalog id; unrecognized values become `UNKNOWN:<ns>:<digest>` so attacker-chosen remote text **never enters evidence**. This single move underwrites both the prompt-injection safety and deterministic diffs.
- *The weakest-anchor rule.* Adding a strong key to `authorized_keys` doesn't help while a weak one remains — the trust set stays `P0_CRITICAL` until every weak member is removed. A policy-as-data encoding of "an adversary needs only one accepted weak key."
- *Coverage is a first-class fact.* Every collector records explicit gaps; `pqc diff` marks a finding `resolved` only when the newer snapshot has full coverage of that context — otherwise `unobserved`. Exit code 4 (`partial`) exists precisely so an agent can't claim success on incomplete data.
- *Prompt-injection-safe packets.* `pqc packet` renders from a closed JSON schema of trusted templates (`policy/v1/templates.json`). Remote banners, certificate subject/SAN strings, key comments, and free-form notes have no field in the packet. Each packet carries exact `public_fingerprints` and a `verify_argv` command to re-check the fix.
- *Governance as schema.* Risk acceptances are append-only decisions with `expected_revision` optimistic concurrency, mandatory `expires_at` and `isolation_note`, reopening automatically when expired — NSA "Action 6" waivers as data, not Slack threads.

**Design decisions:** Strictly scoped inventory validation rejects wildcards, CIDRs, and relative paths — the inventory is *positive authorization*, nothing outside it is read or contacted. Fixed probe limits (5s connect, 10s handshake, 1s spacing) rather than configurable ones trade flexibility for safety. Findings owned by others (`known_hosts`, OS root CAs) report but don't fail the exit code unless `--strict`, with the skill explicitly warning against deleting root CAs to chase a green pass. The sacrifice: no remediation at all — `pqc` edits nothing; it only measures and instructs.

**Comparison notes:** This is the audit-side counterpart to [[What to Make of the NSA Advisory (Valsorda)]] — that page decodes the advisory's signal (256-bit ECC likely broken by a classical attack, ML-KEM/ML-DSA the destination, P-384/RSA-3072 the stopgap); `pqc` operationalizes exactly that reading as executable policy, including the same P-384 stopgap. Its agent-facing CLI design — versioned envelopes, deterministic output, embedded verify commands — belongs to the same family as the compiled [[Security and Sandboxing]] and [[Coding Agents and Frameworks]] themes in this wiki. The packet template approach is the most concrete anti-injection design I've seen shipped in a tool: unlike the model-layer defenses surveyed in [[CaMeL — Defeating Prompt Injections by Design]], which still need a trusted interpreter to enforce information flow, `pqc` sidesteps the problem by construction — untrusted remote text never has a channel into the instructions an agent will read.

Its local SQLite snapshots echo [[SQLite Is All You Need]] — a single-file durable state store for a single-operator tool, with one `BEGIN IMMEDIATE` publication transaction per run instead of a server.

#tool #project #agents #security #cryptography

---
*Sources: [[raw/pqc]], [[summary/pqc]]*
*Last updated: 2026-12-03*
