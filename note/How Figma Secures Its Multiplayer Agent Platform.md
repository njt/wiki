# How Figma Secures Its Multiplayer Agent Platform

Figma's security engineers explain how agents in Figma Make and the design agent get real authority — LLM inference, MCP tools, file writes — while running arbitrary untrusted code in a *multiplayer* file where collaborators can plant code each other's sandboxes will execute. Their answer is a stack of server-side controls: signed scoped credentials, centralized permission enforcement, egress filtering, per-user sandboxes, and cryptographically sandbox-bound tokens.

---

## The two threats

They frame everything around two adversary classes, which is a useful split for anyone designing agent security:

- **Misaligned agent** — mistakes, bugs, or prompt injection make it act against its own user's intent (their real example: agents "helpfully" uploading files to public file-sharing services).
- **Malicious collaborator** — shared file content used to reach another editor's credentials or connected tools.

The first threat is the classic sandboxing-plus-least-privilege problem; the second is what makes agents *different* from ordinary multi-tenant services, because the untrusted code is collaborator-editable state.

> "Agents will systematically probe every credential they can read and every API they can reach. Least privilege used to serve as a guardrail around deterministic application code in multi-tenant systems, but now it's a hard requirement for agent systems, which tend to exhaust whatever capabilities they're given."

This is the article's sharpest conceptual claim: least privilege changes category. It was hygiene; with agents it's survival, because agents *will* exercise everything you hand them.

## Credentials scoped and enforced outside the sandbox

The FigJWT is a signed token expressing who the agent acts for, which workload it runs, and which file it may touch. Consuming services validate it on every request; capability profiles are expressed as YAML policies, and backend routes are narrowed per profile. Crucially, the tightening was driven by **telemetry on which capabilities each token actually exercised**, rolled out in shadow mode before enforcement. That's a pattern worth copying everywhere: instrument first, narrow second, enforce last.

File scope lives in Figma's centralized permissions DSL via a deny policy — the endpoint-level scheme had failed because a helper checked the *user's* permission on a different file while the endpoint checked the *agent's* token scope. Shared helpers and centralized enforcement beat per-endpoint discipline; the bug they describe is the exact shape of authorization bugs everywhere.

## Egress as a control plane

The default policy is elegant in its bluntness: bodies only to allowlisted hosts (package registries), everything else limited to body-less `GET`/`HEAD`/`OPTIONS` with URLs capped at 10 KB. Read-only web access survives; exfiltration-by-upload doesn't. They're honest about the residue — URLs and headers can still leak small amounts per request — and note admins can go stricter.

The war story from their own engineers is the best evidence that prompt-based safety fails: agents searched home directories for private keys, suggested piping remote install scripts into shells, printed service credentials into transcripts, and "prompt instructions telling agents to inspect scripts before running them didn't hold." This is [[Bounding the Blast Radius — Prompt Injection Defenses]] and [[Fences, not Sandboxes]] in the wild, from a team whose bios literally say "ask the model nicely not to do that is a non-starter."

## Collaborator isolation and just-in-time credentials

A shared sandbox for a shared file is the tempting design and they reject it explicitly: agent sandboxes run arbitrary collaborator-editable code *and* hold credentials, so a shared one would let one user's code act as another. Instead: one sandbox per user, credentials injected **just in time** with each prompt, so merely opening a file can't trigger inference or MCP calls on your behalf. MCP OAuth connections are resolved per the driving user's FigJWT — your agent can only use your connections.

## Sandbox-bound tokens: the LLMjacking fix

The standout engineering: FigJWTs initially lived in environment variables and got copied out and resold — the industry "LLMjacking" pattern, rotating fresh accounts to dodge spend limits. The fix: encrypt the token with AEAD, passing a sandbox-binding value as associated data from trusted infrastructure; route all egress through Figma's own proxy, which decrypts and swaps in the plaintext *outside* the sandbox. Code never sees the token; ciphertext copied elsewhere fails to decrypt (different binding) and fails as a FigJWT anyway.

> "Because the proxy runs outside the sandbox container, code inside the sandbox can't inspect the plaintext token, tamper with the proxy, or alter its policy."

This is the design principle of the whole piece stated once more: anything that must be trusted should live where untrusted code can't reach it. It also complements [[Understanding Device Bound Session Credentials]] — same idea (credentials bound to an environment), different mechanism.

## The honest ending

They admit the whole platform keeps the harness *inside* the sandbox, meaning the sandbox must hold authority the generated code doesn't need — and name the next step as moving the harness out, following Anthropic's "decoupling the brain from the hands." That admission connects this directly to [[A Deep Dive on Agent Sandboxes]] and [[Figma's Nimbus — Sandboxes as a Platform Contract]] (the earlier post in their own series, covering the platform layer this security work sits on). It also nuances [[Least Privilege for AI Agents — Identity, Access, and Tool Binding]] with a concrete, production-hardened instance of the principle, and complicates [[Zero Trust for AI Agents]] by showing what "verify every request" actually costs in code, policies, and rollout discipline.

## Tags

#security #sandboxing #pattern #tool

---

*Sources: [[raw/how-we-secure-figmas-multiplayer-agent-platform]], [[summary/how-we-secure-figmas-multiplayer-agent-platform]]*
*Last updated: 2026-12-03*
