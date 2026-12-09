---
url: https://marcelouemura.dev/posts/when-coding-agents-change-their-own-rules/
date_fetched: 2026-12-10
---

# When coding agents start changing their own rules

Field notes from a one-person lab: why pull-request diffs break at agent speed, what held up, and what is still unsolved.

For the past several months I have run a small, instrumented laboratory on my own day-to-day operations (email triage, task reconciliation, home infrastructure, purchases, and code reviews), operated continuously by coding agents over a version-controlled markdown vault and small scripts. Once agents can generate clean refactors and rule edits faster than I can read diffs, automating execution stops being the limiter; safely evolving the system’s own behavior without drowning in approvals becomes the hard part.

## 1. Why diff review breaks when agents edit their own rules

My initial safety model was standard software engineering. Anything an agent executes or obeys (scripts, settings, hooks, instructions) went through a pull request and waited for my review before merging. That works at a few PRs a day. It breaks down when agents open twenty clean-looking changes in an afternoon.

Three properties of agent-speed work defeat line-by-line diff review:

- Volume trains rubber-stamping. When nine out of ten approval prompts are routine clicks, human attention turns into reflex approval, and the reflex clicks straight past the tenth change that opens a dangerous door.
- Some risk only appears in composition. One PR adds a scheduled job on a host that pulls and runs the latest scripts from `main`. Another lets an agent session merge or push changes without a prompt. Each diff looks routine in isolation; together, any compromised session can run arbitrary code on that host.
- Time invalidates old approvals. A configuration that was safe at merge time becomes unsafe months later when a new feature adds remote access or when the same workflow begins reading untrusted external email. Diff review only runs when files change, never when the surrounding environment shifts.

(Markdown diffs make all three worse: changing one word in a prose rule either highlights an entire paragraph in red and green or buries the edit hundreds of characters off-screen in horizontal scroll, though `--word-diff` softens that locally.)

In a normal business application, routine transactions do not go through a code diff for an executive to inspect. The application puts validation in its forms and database schemas so invalid states are rejected at write time, reserving review for schema, policy, and high-value exceptions. Standard Git guardrails only go partway toward that model. Branch protection, `CODEOWNERS`, and policy-as-code help at merge time, but `CODEOWNERS` only recognizes human user accounts or teams (not GitHub Apps, and GitHub’s terms cap free machine accounts at one),1 merge-time checks do not restrict ambient read access across a local checkout, and static path rules cannot track prose invariants that keep changing. When I tried to relieve the friction by adding prose exceptions to my automated PR reviewer (*“do not ask about verbatim moves, path-only renames, or same-meaning rewordings, except in settings, hooks, or manifests”*), the reviewer prompt swelled past 50 kilobytes of legalistic carve-outs.

To stop reading noisy prose diffs after the fact, I tried agreeing on a short **decision card** before any code is written: seven fixed rows stating what the change should do, its bounds, what data leaves the machine, what permissions it widens, and how to undo it. For example, letting an agent resolve trivial Git merge conflicts on its own:

| Field | Statement | 
|---|---|
| `Intent` | Trivial Git merge conflicts (two branches adding separate lines to a log or index) resolve without stopping to ask me. | 
| `Does` | When no lines overlap, the agent keeps both additions, commits the merge, and pushes the PR branch. | 
| `Bound` | Any conflict in a script, rule, or settings file—or any line edited by both sides—aborts the merge and asks me. | 
| `Non-example` | The agent silently resolves a conflict in a permissions file by keeping its own branch. | 
| `Leaves` | Only commits on the PR branch go to GitHub; no new external service receives data. | 
| `Grants` | Allow `git merge`,`git commit`, and`git push`on the current PR branch without a confirmation prompt. | 
| `Undo` | Remove those allow-list entries from settings; merges go back to prompting. | 

After implementation, a separate blind reader checks the raw diff against that card before ever seeing the author’s PR description. That cuts down on diff noise, yet it has not solved understanding. Even a short card is still a static specification: it forces me to mentally simulate how the system will behave, so I still fall back to asking the agent questions. That carries its own friction, fails whenever my attention slips (moving rubber-stamping upstream from merge time to design time), and is hit-or-miss in practice: a model will often answer the literal question accurately—frequently in its own internal jargon—while missing the reason I was asking, leaving the broader implication buried unless I already knew which follow-up to ask. Nor does a per-change card fix the rest of the problem above: it is still a merge-time check, so it misses cross-PR composition, time-shifted risk, contradictions with older documents, and blind spots shared when author and reviewer run on the same model family.

## 2. Context-bounded generalists

A common pattern in multi-agent tooling copies human role specialization: a Coder agent, a QA agent, a PM agent, a Researcher agent. That mirrors human biology. People spend years acquiring narrow skills inside one skull, so companies organize around stable job titles and route decisions to specialists.

Language models have the opposite profile: general competence, bounded context. A frontier model works competently across Python, accounting, security analysis, and technical prose; what it lacks is situational context (local rules, history, constraints, and active goals), and loading everything into one prompt degrades both accuracy and cost. Organizing around context-bounded generalists turns hierarchy into context and authority allocation: each unit (I call it a **scope**—purchases, home networking, a blog) owns a bounded set of responsibilities, state, scripts, and interfaces. Even specialized roles like a blind reviewer sit inside that structure rather than replacing scope ownership. As agents get faster and more capable, boundaries do not fade: values, principal identity, and irreversibility remain external to model competence, so the ratio of mechanical constraints to prose instructions has to rise, narrowing what actions are reachable rather than asking a human to read more prose.

## 3. Two patterns that ran, and one baseline

Running this setup daily and discarding ideas that looked tidy on paper left two patterns that held up in regular use and one baseline measurement that shapes where delegation goes next.

### A. A four-outcome contract with an upward verb

Every component in the system—a 40-line Python script, a prose skill, a subagent, or me—returns one of four outcomes to its caller:

| Outcome | Meaning | 
|---|---|
| `OK` | Completed within scope; structured result returned. | 
| `KNOWN:<code>` | Anticipated edge condition the callee should not resolve alone, with structured facts. | 
| `UNFORESEEN` | Something the author never anticipated: raw inputs, offending output, failed step; never a silent fallback guess. | 
| `PROPOSE:scope` | The callee can solve the problem, but doing so would widen its declared scope. It attaches the proposed change without executing it; the parent answers grant, relocate (to another scope), or deny. | 

`KNOWN` and `UNFORESEEN` are checked and unchecked exceptions applied consistently across scripts and prompts. The piece that changed how the system evolves is `PROPOSE:scope`. Existing authorization systems already have upward paths (access-request queues, break-glass flows, incremental OAuth consent), but they ask for permission on an isolated action. Attaching a structured scope-change proposal directly to the failed call—paired with an explicit `intent: bug-fix | drift` tag, since a diff alone cannot tell whether an old rule was always wrong or merely outlived the world it described—lets a lower scope negotiate its own boundary when reality moves.

That also keeps the hot path deterministic: code calling code. Pure scripts are cheap but brittle, while keeping an LLM in the hot loop is expensive and noisy. Treating `UNFORESEEN` as a breakpoint splits the difference: scripts call scripts across scopes with lightweight tracing, and inference wakes up only when reality breaks an assumption (or on `PROPOSE:scope`), routed owner-first (who knows the code) and caller-next (who knows the intent). Each resolved failure bundle updates the script or rule and becomes an offline regression test, turning runtime exceptions into the system’s evolutionary loop without paying inference cost on the normal path.

### B. Gradual formalization, and what breaks when you prune prose

Formal enterprise modeling (CASE tools, rigid ERPs) tends to fail because it demands completeness on day one, and real operations are never complete. A language model works as a general runtime adapter for unmodeled gaps, which makes a gradual compilation ladder practical inside one system: prose when a requirement is new or rare, small typed classifiers when a triage judgment repeats at volume, deterministic code once the rule stabilizes (and always for safety invariants), and decompilation back to prose when external drift breaks a brittle script.

Over time, I stopped opening Obsidian to read or edit markdown files and started asking the model what is in the vault instead, much like asking a teammate. That tempted me to delete descriptive prose the model could regenerate directly from the scripts, removing documentation drift at the root.

Testing how far that could go hit a clear limit: you cannot prune all prose away once code exists. In a single-lab experiment asking an agent 18 questions about a subsystem from its spec alone, its code alone, or its code plus a pruned spec, the spec alone scored only 4/8 on *“how does this work today?”* because prose had already drifted from the scripts. Code paired with the pruned spec jumped to 8/8 on *“how”* and 4/4 on *“why”*, yet scored 0/4 on *“what is this supposed to do?”*, answering *“not in source”* three times and confidently misreading silence as *“there is no rule”* on the fourth.2 Regenerate the “how” from code; keep invariants in prose until each invariant is compiled into an actual check.

### C. Escalation economics (baseline and plan)

My attention is the tightest constraint in this setup. Tracking automation coverage or tasks completed misses the operational health metric I care about: escalations reaching me trending down over time without rising regret (changes I later have to revert, broken invariants, or surprises I wish I had caught).

To test whether delegation is actually safe, every question an agent prepares for me can be logged in a question ledger alongside a blind prediction (hidden from me so it does not anchor my answer) of what I will choose and why. In a manual baseline audit of 107 questions sampled from 15 of my own sessions, roughly 41% were already settled by rules and principles I had previously written down, and another 10% belonged at the moment of the original request rather than at review time.3 That is a single-rater baseline, not a measured trend yet, and this part is still being built. The plan is to track blind agreement and miss causes per `(scope, decision kind)`—with occasional reworded probes to measure my own consistency ceiling—so delegation can graduate from *ask*, to *decide with independent post-hoc audit*, to *decide within rate caps and circuit breakers*, while keeping hard floors (control-plane widening, sensitive data egress, irreversible external actions) permanently with me.

None of this eliminates trust, any more than a company operates on line-by-line inspection of every employee. Where the analogy breaks is speed and skin in the game: an agent can be rewritten, not sent to jail for fraud, and untrusted external data can turn it at machine speed. That is why trust only works inside mechanical boundaries and independent checks.

## 4. Four walls that are still unsolved

Four open problems remain—and the first two are why composition and time-shifted risk from Section 1 still have no clean answer at the pull-request layer:

- **Flat checkouts and ambient authority (composition and time-shifted risk).**A standard Git checkout gives any agent running inside it ambient read/write visibility across the entire tree. Prompt rules and merge gates are soft walls that only run at commit or merge time; they cannot enforce runtime isolation between untrusted inputs and sensitive data, nor catch two safe configurations composing into an unsafe path months apart. Real containment means moving credentials, network egress, and scope boundaries out of the agent’s process into dedicated tool-less gates or a capability broker, and checking the composed security posture continuously rather than only per diff.
- **External agent identity.**An agent cannot serve as a trusted approver if another session can impersonate its claim in text. Identity has to be observed from outside the workload (host, container, socket, broker) and cryptographically bound to recorded decisions so a reviewer verifies authority mechanically rather than reading a commit message.
- **Correlated drift on model upgrades (time-shifted risk across every scope at once).**Replaying versioned prose rules on a newer model lets you regression-test against last quarter’s decisions before Day 1, which you cannot do when onboarding a human. Human turnover, however, is asynchronous and uncorrelated. A vendor model update shifts every scope simultaneously in the same direction, including the reviewer, unless you maintain cross-family model diversity and stamp- `(rule_version, model_id)`on every recorded decision.
- **Tests that mask requirement drift.**Docs, schemas, code, and tests sit on separate clocks. When a requirement changes, a passing unit test enforces the old rule and hides the drift. Treating a test as a statement tied to explicit premises (- `requirement@version`)—so a passing test flips to- *possibly stale*when its premise moves—is still a design on paper, not running infrastructure.

Even if all four walls above had clean answers, one harder question remains: in a system that adapts to external signals (a vendor changing an API, a carrier rewriting its notices) without waking the human every time, how do you tell a legitimate change in requirements from a sophisticated prompt injection?

## Footnotes

- 
GitHub Docs, About code owners (user accounts and teams with explicit write access) and GitHub Terms of Service — Account Terms (at most one free machine account alongside one free personal account), both read 2026-12-09. ↩ 
- 
Single-lab observation, one run per arm on one 42 KB specification and its two implementing scripts (102 KB): 18 questions (8 *how*, 4*why*, 4*supposed to do*, 2*who decides*) graded against an answer key with citations stripped. Three of the four*supposed to do*items were invariants not yet enforced in code. Treat as a concrete failure mode, not a general benchmark. ↩
- 
Single-lab, single-rater manual classification of 107 questions drawn from 342 questions across 15 interactive sessions (August–November 2026): ~41% settled by previously recorded rules, ~10% belonging at the moment of the ask, and ~49% requiring human judgment (floors, new principles, priorities, or private context). ↩ 

## Discussion

Or reply directly by email: marcelo@marcelouemura.dev
