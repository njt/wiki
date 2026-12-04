# Build AI Agents with Claude (Product Compass)

A PM-first playbook for building **embedded agents** — customer-facing agents inside your product — using the author's own four shipped agents (invoices, billing, subscriber Q&A) as the worked example. Its central claim is a two-tier discipline: hopes belong in prompts, but anything touching customer data or money must be enforced in code the agent cannot override.

---

The article's most useful move is the workspace/embedded split. Workspace agents (Claude Code, Claude Desktop) fail privately; embedded agents fail publicly, with customer invoices and your company's reputation as the blast radius. That asymmetry is why the same "just prompt it" intuition that works for personal productivity is malpractice in a product. The author's Invoice Agent is the reference case: it can list invoices, but the code injects the authenticated user's identity, so it physically cannot fetch someone else's — a far stronger guarantee than any instruction.

The **Agent Card** is the quiet highlight: a pre-build specification with typed tools (read / propose / mutate), explicit "can never do" rules, cost and rate limits, and — crucially — a per-rule marking of *what is enforced and how*. This makes the agent card a risk-allocation document, not just a design doc. The contrast with the low-risk Articles Agent shows the framework's proportionality: only one code-enforced rule (the agent sees only what the reader can see), everything else in instructions, and an honest acknowledgment that a prompt-injected newsletter issue could still confuse it — it just has no tools to do damage with.

The three-runtime comparison (Messages API / Agent SDK / Managed Agents) is refreshingly concrete: Messages API wins on cost and portability and is Claude's own suggested default, and subscription API credits ($100–$200/mo) make experimentation essentially free. The final section (paywalled) promises adversarial security testing rather than evals — testing whether the agent *can* violate its rules, not whether it performs well.

**Key quotes:**

> "Some rules can live in prompts, and we hope agents will follow them. They usually do. **Other rules require guardrails enforced in code, in a way the agent can't override.**"

The whole article in one sentence. "They usually do" is doing a lot of honest work — this is a probability framing of prompt compliance that most agent writing avoids stating so bluntly.

> "The agent can propose a change, but the change is displayed to the person and requires a physical click, which the agent can't make. Once the person approves it, the code executes it exactly as presented, without the agent."

Note the second half: the *execution* is also taken away from the agent, not just the approval. That closes the gap where an agent "gets approval" for one thing and does another.

> "In theory, it can make a mistake: for example, follow instructions injected inside an issue. But it has no tools to retrieve invoices or create financial documents."

The cleanest statement of containment-over-prevention: accept that the agent may be confused; ensure confusion is inert.

**Themes:** #pattern #concept #tool

**Critical take:** This is the practitioner version of a pattern the wiki keeps circling — draw a hard boundary between what the model decides and what deterministic code decides, and shrink the model's authority until its failure modes are harmless. It is more valuable than most architecture essays precisely because it's written by a PM who shipped, and it names the thing teams skip: reviewing the specification *before* saying "go". Its limits: the worked examples are small and single-tenant; the article asserts "you don't need to pay for the API" for testing but doesn't address production cost modelling; and the human-in-the-loop pattern assumes a UI with a human present, which doesn't cover batch or background agents. The paywalled final section also means the testing half of the playbook is teas­er-only in this source.

**How this connects:**

- It strengthens [[The Agentic Product Standard v2.0]] with an independent, PM-side articulation of the same discipline — typed tool authority, enforced-vs-prompted rules, cost limits — arriving at the same shape from a product direction rather than an engineering one.
- It nuances [[Abliterated Models and Agent Governance (Eve Security)]]: where Eve Security argues governance must move to the action layer, this source shows the cheapest version of that move — parameter pinning and tool-list restriction — working in a real shipped product.
- It complicates [[Ramp — Lessons from Building a New AI Product]]: Ramp ran a single agent with thousands of tools and evals from day one; this author runs many small agents with a handful of pinned tools each and adversarial rule-testing instead. Two viable answers to the same scoping question.
- It sharpens [[Building Reliable Agentic AI Systems]]'s harness-engineering thesis with the specification artifact that precedes the harness: the agent card as a reviewable risk-allocation document.

---
*Sources: [[raw/build-ai-agents-with-claude]], [[summary/build-ai-agents-with-claude]]*
*Last updated: 2026-12-04*
