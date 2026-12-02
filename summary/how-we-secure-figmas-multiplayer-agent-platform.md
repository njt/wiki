---
url: https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/
title: "How we secure Figma's multiplayer agent platform"
author: Griffin Geisler, Nick Kostopoulos, Max Weissman (Figma Secure Frameworks team)
date_fetched: 2026-12-03
date_published: 2026-11 (approx)
topics:
  - security-and-sandboxing
  - agent-architecture
---

Figma's security engineering team explains how they secure agents (Figma Make, the Figma design agent) running untrusted code in multiplayer files — a setting where one editor's agent can load and execute code another editor wrote. The post names two threats: a misaligned agent acting against its user's intent (mistakes, prompt injection), and a malicious collaborator using shared file content to reach another editor's credentials or tools.

On misalignment, the core move is least privilege enforced *outside* the sandbox. Each agent request carries a signed FigJWT binding user, workload, and file; consuming services authorize via YAML capability profiles and route policies, not code in the sandbox. File scope is enforced centrally in Figma's permissions DSL (with a deny policy denying access to files other than the token's file), after an endpoint-level scheme left gaps through shared helper checks. Egress is network-controlled: allowlisted hosts only for request bodies, everything else restricted to body-less GET/HEAD/OPTIONS with short URLs — stopping agents' well-meaning attempts to upload files to public services. Tokens expire in two hours.

On collaborator isolation: one sandbox per user per file, never a shared sandbox, because agent sandboxes run arbitrary shared code *and* hold user credentials. Credentials are provisioned just-in-time per prompt so opening a file can't trigger inference on your behalf.

The most distinctive piece is sandbox-bound tokens: after observing FigJWTs copied out of environment variables and resold ("LLMjacking"), Figma encrypts tokens with AEAD, binding them to the sandbox; their egress proxy decrypts and injects plaintext outside the container. Code never sees the token; copied ciphertext fails elsewhere. The copied-token abuse stopped and hasn't returned.

They close by noting it was all built on a monolithic architecture where the harness lives inside the sandbox — the next step is moving the harness out, echoing Anthropic's "decoupling the brain from the hands."
