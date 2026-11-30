# Hopper — Alan's Internal Coding Agent

Alan's Hopper is the rare write-up of an internal agent that escaped the engineering department: built in spring 2026 as a codebase Q&A tool, it now serves 80% of the company and authors 25% of merged PRs. The interesting decisions are architectural: one agent for every job, a single MCP Gateway for all tool access, sessions as the shared unit of work, and permissions as a day-one design problem rather than a retrofit.

---

## What it is

Hopper runs sessions in the cloud, reachable from web, Slack, Linear or GitHub, with access to repos, the data warehouse, and everyday tools. It began as a "how does this code work" Q&A for engineers — and, importantly, for non-engineers who had never been able to ask the codebase anything. Build Mode followed in summer: from a Slack message or Linear issue, make the change, run tests, open a PR. Within two weeks, 13% of commits were Hopper-co-authored.

Then users dragged it past its brief: PMs prototyping flows, designers sharing mock-ups, security engineers publishing reports, analysts building live dashboards. The post's honest framing is that each step came from users pushing it, and each step forced an engineering decision.

## The load-bearing decisions

**One agent, not one per job.** The obvious path when non-builders arrived was a data assistant, a product assistant, an ops assistant. Alan kept a single loop, arguing that what changes between jobs is context and tools: shell and repos for code, warehouse and metric definitions for data. Tools, versioned **skills** (in Git or an internal registry, maintained by the teams who own the work), and connectors through one MCP Gateway.

**The Gateway.** Every tool call from Hopper *and from approved local agents like Claude Code or Codex* goes through one Alan endpoint that decides visibility, whether a call is allowed or needs confirmation, and which credential to use (org connection vs the person's own account), then logs the result. This is the same gateway pattern Uber built, arriving at enterprise scale.

**Tool search, not tool dumps.** Hundreds of tool definitions would fill context and degrade selection, so the agent gets two tools: search the permission-filtered catalog, call what it finds. The cost is an extra round trip before the first new-tool call.

**Sessions outlive conversations.** Work is the unit, not the chat: sessions continue when the laptop closes, and can be handed between people. Outputs land in PRs, issues, Notion, Slack — plus two native artifacts. **Sites** are hosted interactive pages with comments anchored to page elements; 1,700+ exist, and many teams now build a site *instead of writing a spec*. **Dashboards** keep SQL visible and editable and refresh without any model in the loop — a sharp division of labor: agent builds, deterministic code runs.

**Shared by default, safe by construction.** Radical transparency applies to sessions (private only for HR/sensitive work). One permission model covers sessions, sites and dashboards; a dashboard built in a private session inherits its visibility. Session visibility also limits what the agent can read — public Slack channels only unless the session is private, so the agent can't copy private messages into a public history. The Gateway resolves the *acting* user from the run in progress, never the session owner, and refuses if it can't identify one.

**Health data raises the bar.** The path from inference to temp files is designed toward French HDS certification, run through AWS Bedrock and Azure deployments meeting European retention rules — which rules out some models "regardless of their benchmark scores." A reminder that compliance, not benchmarks, is often the real model selector.

**Architecture followed usage.** Every session originally ran inside its own dev sandbox beside the repo; fine for code, wasteful for a Notion question. In October the agent loop moved to the backend, with sandboxes spun up only when a task needs filesystem, shell or browser — halving median time-to-first-response.

## What's still hard

Their open list is refreshingly honest: PR share says nothing about a dashboard that changed a decision or a prototype that killed a bad idea (they need value metrics, not activity metrics); 1,000+ new sites a month need organization beyond a list; sharing beyond Alan and viewer-scoped dashboard data are unsolved; health-data use cases await.

---

## Key quotes

> "We did not set out to build a tool for the whole company. Each step came from users pushing Hopper past what we had designed for, and each step forced an engineering decision."

Adoption as an emergent property rather than a roadmap item — and the architecture was forced to chase it, not lead it.

> "Code is where an agent can check its own work, by running the tests, starting the app, and taking a screenshot. We call that 'proving the work'."

The choice of code as the beachhead domain was about verifiability, not engineers being the paying users.

> "The SQL is visible and editable, so anyone can check what a chart actually measures. And refreshing a dashboard does not involve a model."

A quietly excellent pattern: the agent earns its keep in construction, deterministic code takes over in operation. The opposite of "AI in the loop forever."

> "Continuing someone's session never gives you their access."

One sentence that closes an entire privilege-escalation class, by resolving the actor from the run, not the session.

## Themes

#project #pattern #tool

## Take

This is one of the better internal-agent write-ups because it refuses the two usual failures: it neither claims the model did everything nor hides the platform work. The strongest idea is that Hopper's success came from *shared artifacts*, not agent intelligence — sites replacing specs and sessions continuing across people mean the agent's output becomes organizational memory. The tension the post glosses over: radical transparency is a culture Alan already had, and shipping "everything visible by default" to a company without that norm would look very different. Also, the honest admission that PR-share is a weak North Star deserves more than a bullet — they've scaled a metric they know is wrong.

## Related pages

- [[Uber's MCP Gateway]] — same architectural conclusion reached independently: one enterprise endpoint controlling permissions, credentials and audit for every agent tool call; Hopper extends it to approval flows and actor resolution.
- [[Paper — the Connected Canvas for Teams Shipping with Agents]] — both treat the agent session as a shared, persistent team artifact rather than a private chat; Paper stays a canvas, Hopper generalizes to sites and dashboards.
- [[The Case Against Building Your Own Agent Platform]] — Hopper is the strongest counterexample in the wiki so far: a platform team that did build its own and shipped it to 80% of the company, though with the same warnings about maintenance cost.
- [[How Intercom Uses Claude Code]] — another org-level adoption write-up, but scoped to engineers; Hopper shows what happens when the same agent is opened to everyone.

---
*Sources: [[raw/hopper-we-built-an-internal-coding-agent-now-80-of-alan-uses-it-9c11e5b62ca5]], [[summary/hopper-we-built-an-internal-coding-agent-now-80-of-alan-uses-it-9c11e5b62ca5]]*
*Last updated: 2026-12-01*
