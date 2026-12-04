# OpenAI Erlang SDK — Erlang Processes as AI Agents

Scalicon Inc.'s introduction of OpenAI Erlang SDK 0.1.0 (December 2026) makes the case that Erlang/OTP is a natural substrate for AI infrastructure: an open-source, dependency-light, native-Erlang client for the full OpenAI API surface, positioned not as an ML platform but as the reliable application layer for orchestrating agents inside fault-tolerant distributed systems. Its most provocative move is the architectural mapping of multi-agent systems onto the BEAM — one agent per process, supervisors as agent lifecycle management, message passing as agent coordination.

---

## What it argues

The SDK exists because Erlang/OTP shops currently pay an integration tax: bolting a Python or JavaScript AI service beside their BEAM systems means extra network hops, deployment pipelines, and maintenance. The SDK's bet is that direct native integration preserves existing architecture and practice.

The pitch is not "Erlang replaces Python for ML." The authors explicitly position it as *a technology for building reliable application layers, managing AI services, and orchestrating distributed intelligent systems* — the infrastructure side, not the model side.

## Key quotes

> "How do we handle thousands of concurrent AI requests? How do we isolate individual agent failures? How do we organize distributed data processing and component recovery without disrupting the entire system? These engineering challenges are familiar to the Erlang/OTP community."

The framing device of the whole piece: AI's orchestration problems are old problems wearing new clothes. Erlang solved them in telecom forty years ago.

> "Imagine a distributed system in which each AI agent is represented by an individual Erlang process. Agents communicate through asynchronous message passing, are managed by supervisors, and can operate across multiple nodes of a BEAM cluster."

The conceptual core. Agent-as-process is a strikingly clean fit: the actor model *is* an agent model, and supervision trees are exactly what "one agent crashed, restart it, the fleet survives" wants to be. But the authors immediately hedge — the SDK provides "one of the essential building blocks," not a framework. State management, coordination, resource control remain unsolved here.

> "OpenAI Erlang SDK is not a ready-made multi-agent framework."

Honest scoping, and rarer than it should be in agent-SDK announcements. What ships in 0.1.0 is API plumbing; the multi-agent vision is research direction, not product.

## Key themes

#tool #concept #pattern

## Critical analysis

This is a vendor announcement (with "AI assistance" disclosed), and its structure betrays it: a checklist of enterprise domains, a roadmap promise, links to GitHub and Hex. The engineering claims are credible but thin — no benchmarks, no production war story, no comparison of what the intermediary-service approach actually costs. The interesting part is the *argument*, and the argument is genuinely worth taking seriously.

The agent-as-Erlang-process idea deserves more than the two paragraphs it gets. The agent literature is dominated by orchestrators built on Python asyncio, queues, and ad-hoc state machines — all reimplementing, badly and from scratch, what OTP has had for decades: cheap isolated processes, `let it crash`, supervisors, transparent distribution. Compare [[Agent Substrate]], which achieves per-agent isolation and checkpoint/restore with gVisor and micro-VMs at enormous engineering cost — Erlang gets the same semantics for free at the language level. Where it falls short: agents are not purely concurrent actors; they have long-lived conversational state, large context blobs, and heavy I/O to remote APIs. A BEAM process holding a million-token context is an odd fit, and the article never addresses memory/context engineering at all — that whole dimension is absent (see [[Agent Memory and Context]]).

There is also a training-data wrinkle the authors don't mention: Erlang is a low-resource language for LLMs. If the [[The GUS Stack — Go, Unix, SQLite]] thesis holds — pick technologies dense in training data so agents produce idiomatic code — Erlang is nearly the worst choice for agent-built software, even as its runtime is arguably the best *substrate* for agent fleets. The SDK itself may well be agent-written; Erlang shops are small and this is exactly the kind of plumbing AI is used for. The irony is unremarked.

Finally, the piece is a useful counterweight to Python-centric framing of agent infrastructure. It strengthens the case in [[All Your Agents Are Going Async]] that asynchronous message passing is the natural coordination primitive for agents — but the BEAM version says: don't build the message bus, you already live inside one.

## Related pages

- [[Agent Substrate]] — Google's Kubernetes actor-runtime solves with VM checkpointing what OTP gives free; this SDK makes the BEAM a credible alternative substrate for agent fleets.
- [[The GUS Stack — Go, Unix, SQLite]] — the training-data-density argument for boring stacks; Erlang complicates it: superb runtime, terrible agent-codegen corpus.
- [[All Your Agents Are Going Async]] — the async-message-passing case for agent coordination, here taken to its logical extreme: message passing as the language, not the middleware.
- [[21 Years and Counting of Eight Fallacies of Distributed Computing]] — the SDK's distributed-agent vision is exactly the terrain where those fallacies bite; supervisors hide failures, they don't dissolve them.

---
*Sources: [[raw/openai-erlang-sdk-introduction-81fbfaa0f77a]], [[summary/openai-erlang-sdk-introduction-81fbfaa0f77a]]*
*Last updated: 2026-12-04*
