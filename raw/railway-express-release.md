---
url: https://blog.railway.com/p/railway-express-release
date_fetched: 2026-12-25
---

# Railway Express: Give the Agents the Whole Cloud

From the beginning our mission has been to eliminate friction from the process of shipping ambitious products. We go to pretty extreme lengths to do that, like building a custom cloud from bare-metal up.

Today, we power ambitious companies and more than 5m+ users, shipping everything from their first POCs to mission critical systems.

The biggest source of friction today comes from agents building products on legacy infrastructure, which was made for humans working at human speed. The mismatch between old and new creates bottlenecks, desyncronization, fragility, slowed progress and start/stops in the development loop.

Today we’re introducing Railway Express: Give each agent a fork of your production environment, where it can build and test changes across your entire stack. When you're ready, it can ship those changes, observe the results, and fix issues while you keep iterating on whats next.

Agents pull towards sandboxes to write code in, or full computers (VMs) for bigger tasks, but to build ambitiously and operate across the full development loop, they need an entire cloud that can match their pace.

With testers internally and externally, we have seen teams ship around 5x faster compared to the standard MCP + repo-driven workflows, while also accelerating how fast users can iterate. We've radically improved all parts of the Railway experience for you and your development workflows.

## Let agents work on your whole product across the full loop

Today, you can run a few agents on your Macbook at a time. You can run a singular agent against staging (assuming your coworker isn't already running one there).

We find this unacceptable, and we're fixing that pattern.

Fixing it starts with allowing agents to work safely, in parallel, with the full loop. With Express, you can give an agent the parts of your Railway project it needs to build, test, ship, observe, and fix a feature.

We call that working copy, a **Virtual Production Environment**, or VPE.

Your agents can take a request, generate an exact working copy of production and fulfill that request on top of the "Virtual Production". When you're happy with the result, it's deployed and the agent can look at real traffic, and let you know if the change performed as intended. If verification fails, or causes regressions, that same agent can find the issue, and pull a PR to fix it.

## The Loop

Remove all friction from development, including the cost. This means architecting Railway and our new Railway Agent around the way people and agents are working together.

As such, we have built Railway Express around five stages.

### Build and Test

You can now start working with Railway Agent directly from the Dashboard, from Slack or Discord, or from your preferred coding agent.

If you're already working in Claude Code or Codex, your agent can inspect your Railway project alongside your codebase. It can see which services you have running, how they operate, and spin up a VPE to work in.

Railway then automatically saves a prepared development environment for your repository. Subsequent agents start with your toolchain installed, dependencies available, and caches hot.

Each agent gets its own machine, can run its own tests, and can connect directly to the services in its fork.

We've been using this extensively at Railway. It can be called from anywhere, we have internal members using it in Discord, from their phones, in their harness. Anywhere.

### Preview and Review

One of the first things we realized when we started using agents heavily was that reviewing their work is work in itself.

As such, we've integrated these workflows directly in the product.

The agent in the dashboard opens a preview, walks through the same steps a user would take, and even shares screenshots and recordings in your conversation.

You can see that proof directly in Slack or Discord as well.

We added a dynamic pane with a browser preview, code diff viewer, and the status of your CI checks, while integrating with the staged changes flow to keep you in the driver's seat.

If those checks fail, the agent can read the logs alongside your configuration and code changes while suggesting and committing the fix getting you to green if you so desire with Autofix.

### Rollout and Rollback

Once you are happy with a change, you can decide how it goes to users. When you ask it to "rollout", the agent will use all the tools it has available to ship it safely, such as feature flags, liveliness checks, and more. It'll watch traces and logs while the rollout is progressively completed. It'll even notify you along the way, and resolve issues as they come up.

Our platform engineering team also improved workload scheduling making deployment scheduling go 10x faster having rollouts go out in mere seconds in some cases.

Feature flags in Railway can be enabled just for your team, a handful of customers, or gate it on percentage. You can even customize runtime values such as rate limits, all without redeploying.

Eventually, the entire lifecycle of a feature flag will be something you can delegate to the Railway agent, right down to removing it from the codebase.

### Observe and Scale

We've also used this as an opportunity to radically improve metrics and logs.

For agents to work autonomously, they need high-definition data with the right cardinality. So we built **RailQL**, a query language that gives you and your agents access to the telemetry generated by your application.

Combined with **Railway Tracing**, the agent can drill into slow requests with full APM.

### Secure and Automate

Finally, we expose best in breed security features, granular access control, and GuardRails to prevent agents from doing things they shouldn't. All of this is human (and agent) configurable. There's so much to cover here so more on this later!

Finally, we let you create automated "loops" on the above.

With Railway Automations, you can start an agent on a schedule, when a monitor fires, or when someone opens a pull request.

**Since our Beta just a month ago, 1,000's of teams are already using Railway Automations to operationalize their work.**

Ask Railway to set up a runbook on metrics, triggers, or a cron. You can then decide what permissions those runs are allowed to do.

And then you can have the Railway Agent do it again. And again. And again.

## Under the hood: the Railway VPE

Railway creates an isolated, running copy of the services your agent needs for the task in a Cloud Agent. We call this a Virtual Production Environment (VPE).

If your application uses a web server, a background worker, Redis, and Postgres, the agent can have its own instances of all four, connected over a private network. It can change the database schema, break the worker, or take down the entire application without affecting production. *(For now, databases start empty. We're working on support for forking your data volumes, too.)*

Because we operate the underlying infrastructure, we can bill only for the compute your agents actually consume, down to the minute. You pay for the CPU and memory you use, with no need to think about provisioning machine size.

If you're going to give hundreds of agents their own development environments, the cost of running those environments needs to be negligible.

A 20-minute agent task averaging 1 GB of memory and 30% of a CPU core costs approximately **1.5 cents in sandbox compute**. You can run a hundred tasks like these for $1.50.

As for tokens, Railway Agent's model usage is billed separately at provider's published token rates, with zero markup. You can also bring your own model account such as your OpenRouter API key, your ChatGPT subscription, or your Anthropic Enterprise billing.

## Security and control

Giving agents more capabilities meant investing considerably more in security.

With Railway Guardrails, organizations can set policies that govern deployment sources, public network access, and infrastructure access organization-wide, regardless of whether the change was made from the dashboard by a user or using our tools by an agent.

We've expanded SSO and SCIM, enabling organizations to control Railway access through their existing identity management solutions.

We've also developed Railway Lockpick powered by Claude Mythos, an agent-driven red team that 24/7 red teams the platform independently simulating potential vulnerabilities.

We've additionally overhauled our Secret Vault infrastructure, and improved the auditing of encryption and decryption operations platform-wide.

Finally, but by no means exhaustive, we upgraded our CDN to support hybrid post-quantum key exchange. On compatible TLS 1.3 connections, Railway combines X25519 with ML-KEM-768 to protect today's traffic from future decryption by a quantum computer.

## Availability

The Railway Express update is available today.

**Everyone who signs up for Railway will get the new experience by default. Existing users can opt in whenever they're ready via the dashboard button.**

We have a lot of people using Railway day to day. While we perform the rollout for existing users, we want to let you adopt these changes at your own pace, with an eventual migration coming in early 2027.

Environment forking is rolling out in beta.

## Where software is going

When we started Railway, we thought every company was going to become a software company. The distinction of someone who uses software to someone who builds software to do their job is ending remarkably quickly.

It’s now trivial to create anything. Agents have made it so. You have streamers building games by yelling at a voice model.

We believe that every knowledge worker will become a developer. We believe that these “Citizen Developers” need tools such that they can work on real, production systems safely.

We think the industry is building partial answers for what knowledge work needs for the next era.

Collaboration tools must get rapidly, rapidly better to be able to share context across teams and systems so that the models can work this way, without you or your agents “running over” your coworkers.

We have built these tools and intend to share them with the world.

This is the start of a new era. The Express Era.

Welcome to Railway Express.
