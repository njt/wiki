---
url: https://www.nimzo.com/
date_fetched: 2026-12-27
---

### It starts with a request.

A developer or an agent requests infrastructure. An IaC stack is created, as usual. Nothing new to learn.

Nimzo is an infrastructure factory. A request goes in. Running infrastructure comes out, deterministically checked against your rules and fixed where needed.

IaC on GitHub · Nothing to migrateRuns on OPA · No Rego required

Works with what you already run

Every infrastructure request by developers or AI agents is captured. Your rules, written in English or learned from your repos, are *enforced deterministically*, and auto-fixed when required. Nimzo, the factory, either ships it if safe, or fixes it if needed.

A developer or an agent requests infrastructure. An IaC stack is created, as usual. Nothing new to learn.

Your standards in plain English, imported from Rego, or drafted by Nimzo from your own repos, turned into policies. You approve each rule with a passing and a failing example.

A deterministic policy engine decides, not a model. The same change gets the same answer, whoever or whatever wrote it.

A change that breaks a rule gets a committable fix that names the rule. Nimzo checks its own fix before offering it.

The check passes, the pull request merges, and your own pipeline applies it. Nobody waited on a review.

Write a rule in a sentence, bring your Rego, or let Nimzo draft rules from what your repos already do.

Source: Pull request comments

Ask: “Nobody opens SSH to the internet.”

Start by watching. Turn on blocking stack by stack, when you are ready.

Connect a repo and see what breaks your rules today, by stack and by policy.

Terraform, OpenTofu, CI/CD and the tools around them stay as they are.

A developer and an agent get the same check and the same answer.

Nimzo is a cloud infrastructure factory with governance for platform teams that let developers and AI agents build infrastructure without reviewing every change. Write your rules in plain English, import the Rego you already have, or let Nimzo find the rules your repos already follow. Every infrastructure change is checked against them, whoever or whatever wrote it. Compliant changes ship on their own, fixable ones come back fixed with the rule and reason attached, and exceptions go to a manager as a waiver. It runs through your own Git, CI/CD and cloud. Nothing to migrate.

Not for teams that don't want to use infrastructure as code yet, or for security teams looking for a scanner.

No. Nimzo decides with a deterministic policy engine, not a model. A model helps at three steps only: turning a request into code, drafting a rule from your plain English or your repos, and drafting the fix when a change fails. That code is checked like any other change. You approve every rule with its pass and fail examples, and every fix is checked against the same rules before you see it. Same change, same rules, same verdict, every time, and each one traces back to the rule that produced it.

Yes. Nimzo checks every change the same way whoever or whatever wrote it: Copilot, Claude Code, Cursor, an in-house agent or an engineer. The change goes through the same rules and gets the same verdict and the same fix. You do not have to trust the agent. You trust the verdict, and you can trace it to the rule.

What those tools lack is the part after the check: a scanner reports, and Azure Policy says no at apply time, after the work is done. Nimzo decides whether a change ships before it merges, fixes what failed with the rule and reason attached, and sends exceptions to a manager as a waiver. It also drafts the rules you never codified from your own repos. If your setup already clears most changes without a person reading them, you may not need Nimzo.

Nimzo can import Rego, and cloud provider policies, so they become Nimzo rules without a rewrite.

No. Nimzo replaces the person reading every change, not your tools. Terraform or OpenTofu, Git, CI/CD and your state backend stay as they are, and so do Spacelift, Scalr or HCP Terraform if you run them. Nimzo runs as a check on the pull request, finds your stacks as they are, and clears what passes to merge through your own pipeline. No wrappers, no new folder structure, no Nimzo syntax in your Terraform.

Read access to your Git repositories, so it can see every change and run the checks, and write access only to commit the fix to the pull request. Cloud access is optional and read-only, used to compare your code with what is running. Nimzo never needs write access to your cloud to give a verdict. If you let it run delivery, it needs the permissions your CI/CD has today, no more.

Whoever hit the block requests a waiver, and a manager reviews the waiver, not the change. Every waiver is recorded with who approved it and why, so exceptions do not become permanent. If the rule itself is wrong, change the rule and it applies the same way everywhere. Governance that blocks everything gets switched off; waivers keep it on.
