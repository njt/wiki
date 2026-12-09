---
url: https://buildwithchorus.com/
date_fetched: 2026-12-10
---

# Multiplayer agentic engineering.

Chorus is a shared development environment for AI-native product teams. It combines a common agent runtime, a connector gateway and a review surface built for agent work.

Get started## Software development is more collaborative than ever, but our tools are still built for individuals.

In the AI era, product development has to be collaborative. Teams move so fast that one person's decisions shape everyone else's work within hours. Agents now take on entire workflows by themselves, and the whole team needs to review the decisions they made along the way.

The previous generation of tools was built for a different model. The IDE assumes one person writing code, and code review assumes another person reading it line by line. That model doesn't hold up when agents do much of the writing and the whole team moves at their pace.

Chorus is building the infrastructure for shared, collaborative product engineering.

- ### A reimagined review surface- Every piece of work, from a person or an agent, lands in one change request with the problem, the evidence, a prototype, the spec and the actions it will take. 
- ### A shared agent runtime- Sessions anyone on the team can open and pick up, and custom agents that start on a schedule, an event or a request. 
- ### An MCP gateway to your team's tools- Connect GitHub, Linear, Figma, New Relic and about 200 more, with scoped credentials and a full audit log. Reach Chorus from your own editor. 
- ### Governance for unattended agents- Anything that writes to another system waits for a person, and every session runs inside a spend limit. 

## A review surface natively designed for AI engineering.

Every piece of work, from a person or an agent, comes together in a change request with the problem, the evidence, a prototype, the specs and decisions, and the actions it will take in your other tools. Product, design and engineering comment on the parts they own, pick up the sessions that built it and send the agents back with feedback. When the team approves and merges, Chorus runs the actions in order.

Change requestsCR-317

### Bulk invite from a CSV

Motivation

Admins who invite more than 20 people at once often give up. Inviting is one email at a time, and large batches time out. Let an admin upload a CSV, preview who will be invited and who is skipped, and send every invite from a background job.

6 specs, 2 other1 pull request

#### Changes

- Merges vendor-portal#479 Bulk invite from a CSV
- Updates the Users & Needs context: Workspace admins
- Move VEN-226 to Done in Linear

Activity

- **Onboarding agent**opened this change request2d ago
- Resolved · 2 comments
- **Tom**3h ago- Batching looks right. Add retries for failed sends. 
- **Tom**approved3h ago
- **Sam**approved3h ago

**Invites finished, by batch size**PostHog · last 30 days

**Large invite batches time out**New Relic

POST /invites · 504 Gateway Timeout38 in 7 days

**8 references**

- How it worksv3 · Onboarding agent · 20h agoSpec
- Decisionsv2 · Onboarding agent · 1d agoSpec
- API specv1 · Onboarding agent · 20h agoSpec
- Acceptance criteriav1 · Priya · 1d agoSpec
- Cost analysisv1 · Tom · 1d agoSpec
- Rollout planv1 · Onboarding agent · 20h agoSpec
- Bulk invite flowv1 · Onboarding agent · 1d agoDiagram
- Bulk invite previewv3 · Before and afterPrototype

**Action plan**All 3 ready

- 1ReadyMerge vendor-portal#479 github__merge_pull_requestGatedBefore: get_pull_request · CI passed and the pull request is approved 
- 2ReadyApply the Users & Needs change chorus__apply_model_changeGatedBefore: Chorus · The model change applies without a conflict 
- 3ReadyMove VEN-226 to Done linear__save_issueGatedAfter: get_issue · fields.status.name equals Done 

The actions run in number order when the team merges.

## An agent runtime built for collaboration.

Sessions run on isolated compute in the cloud or on a teammate's machine, with Claude Code, Codex or pi.dev inside. Anyone on the team can open a session, read how it went and pick it up. Agents reach your tools through the connector gateway, and people reach Chorus from their own editor over MCP.

The shared session fix-vendor-search, waiting for input: Priya asks for more, the agent asks how the search cache should react when a vendor moves region, and Omar has a message queued.

Shared with the project · Started by Maya

**Maya**

Vendor search shows old details after an edit. Find out why and fix it.

sentry__search_issues

linear__get_issue

42 tests passed · Opened CR-312

**Priya**

Vendors that move to another region still show up in the old region’s results. Can you cover that too?

How should the search cache react when a vendor moves to another region?

Answer

- OWhen this lands, add a line to the release notes.

CloudClaude Sonnet 5

Platform layers

Change requests bring the problem, the evidence, a prototype and the planned actions together for the team to review and merge.

Gated tools wait for an approval, spend limits cap cloud sessions, and analytics show where time and money go.

Agents start on a schedule, an event or a request, and open change requests like everyone else.

Each session runs in a fresh cloud sandbox or on a teammate's machine, with Claude Code, Codex or pi.dev inside.

Skills, the connector gateway and the shared context that every agent reads before it starts.

Connector gateway

42 tools: 30 Direct, 12 Gated. GitHub App on the larkspur organization.

Last call 07:06, denied because merging is Gated.

12 tools: 9 Direct, 3 Gated. OAuth as the Chorus bot user.

Last call 07:02.

16 tools: 16 Direct. Token scoped to the vendor-portal project.

Last call 07:04.

12 tools: 10 Direct, 2 Gated. Integration token, revoked in Notion on 23 Nov.

Agents cannot read Notion until someone reconnects it.

Audit log

07:02tool_calledTriage agentlinear__get_issue

07:04tool_calledTriage agentsentry__search_issues

07:06tool_deniedTriage agentgithub__merge_pull_request

nowcredential_updatedSamnotion

### Shared sessions

Each session starts in a fresh sandbox. Anyone on the team can open it, read the transcript and continue it.

### Work from your editor

Start sessions, review change requests and approve merges from Claude Code, Cursor, VS Code or any MCP client.

### Connector gateway

Agents reach GitHub, Sentry, Notion and the rest of the catalog through one gateway. Each connector has its own scoped credential, and every call goes in the audit log.

### Shared skills and context

Every agent reads the team's goals, architecture, quality bars and skills before it starts. They change only through review.

## Custom agents tailored to your team's workflows.

Each agent has a prompt, a set of connectors, a model and a trigger: a schedule, an event or a request from someone on the team. It works in the same shared runtime as everyone else, so anyone can open its session, ask it a question or take over. When it finishes, it opens a change request for the team to review.

Triage agent settings: Weekdays at 07:00 UTC, on Claude Sonnet 5 · 2 CPU · 8 GiB, with Sentry, GitHub, Linear.

**Edit Triage agent**

Give the agent a name.

Prompt

Every weekday, read the last 24 hours of Sentry errors for the vendor app and group them by root cause. Check open change requests first so you don’t open a duplicate. For each cause you can fix, open a change request with a pull request and the query that shows the fix worked. Never change customer settings. End with the causes that need a person.

Weekdays at 07:00 UTC · Next Nov 25

Session config

Triage agent's last 4 runs, each a session the team can open, and the project's 5 other agents.

**Triage agent** · sessions

Other agents

## Governance built for agents that work unattended.

Agents read freely through the connector gateway. Anything that writes to another system waits for a person, and every session runs inside a spend limit. Chorus records all of it in an audit log.

In CR-316, a Gated linear action waits for an approved merge. The linear connector has 12 tools: 9 Direct and 3 Gated.

CR-316Action plan · step 2Needs review

Move VEN-231 to DoneGated

Runs at merge, once someone approves CR-316. Merge checks it before and after it runs.

linear12 tools: 9 Direct, 3 Gated

get_issueDirect

list_issuesDirect

search_documentationDirect

save_issueGated

save_commentGated

delete_commentGated

### Gated tools wait for a person to approve them.

Chorus classifies every tool on every connector as direct or gated. Direct tools run when an agent calls them. Gated tools run only at merge, after a person approves the change request. An agent can't skip the gate even if it tries.

The weekly limit for cloud sessions: $412.50 of $550 spent, with Inbox alerts at 50, 75 and 90 percent.

Weekly limit · cloud sessions

**$412.50** of $550 spent this week

Inbox alerts at50%75%90%

Sent this week: the 50% and 75% alerts.

Resets Mon, 30 Nov 2026, 00:00 UTC. At the limit, Chorus refuses new cloud sessions until then.

### Spend limits cap what agents and sessions can cost.

Set a weekly limit for the project's cloud sessions. Chorus sends Inbox alerts at 50, 75 and 90 percent, and at the limit it refuses new cloud sessions until the week resets. You bring your own model keys and pay providers directly, with no markup on tokens.

**Cloud spend**Nov 18–24

**Spent**

$412.50

limit $550

**Per merged CR**

$10.86

−2.5%38 merged

**5-week trend**

from $267.30

### Analytics show what each person, agent and change request costs.

Chorus attributes the token spend of every cloud session to the person or agent that ran it and to the change request it worked on.

Network controls for agent sessions: smart filtering with the package registries preset, 4 domain rules, and 2 recently blocked requests.

**Network**Agent sessions · larkspur

Presets decide most requests. The domain rules below override them.

- registry.npmjs.orgAllowed
- pypi.orgAllowed
- api.github.comAllowed
- pastebin.comBlocked

Recently blocked

- 10:14pastebin.comdeps-20261124-1000
- 07:03hooks.slack.comtriage-20261124-0700

### Network controls decide what agent sessions can reach.

Admins can turn off network egress for agent sessions, allow or block specific domains, or use smart filtering with presets for package registries, docs and your connectors.

## Security built for the enterprise.

Agents run in isolated sandboxes, reach other systems through scoped credentials and wait for a person before they write anything.

- SOC 2 Type II
- Chorus undergoes regular Service Organization Controls audits (SOC 2 Type II).
- Bring your own keys (BYOK)
- Anthropic, Bedrock, Vertex, Foundry or OpenRouter. No markup on tokens.
- SSO and SCIM
- Sign in with Okta, Google Workspace or Microsoft Entra ID, and provision people automatically.
- Audit log
- Every agent action, approval and tool call is recorded and exportable.
- Sandboxing and network controls
- Each session runs in its own sandbox on a virtualized kernel. Network egress is off, or filtered by an allowlist or a blocklist.

## Chorus is open to a few teams at a time.

Tell us about your team and what you want to build. We reply to every request.
