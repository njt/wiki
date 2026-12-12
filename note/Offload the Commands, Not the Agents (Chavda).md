# Offload the Commands, Not the Agents (Chavda)

Ajay Chavda's three-month write-up of his self-hosted agent factory, written as a point-by-point inversion of Dmitry Kudryavtsev's design: keep every agent on the desktop where you can see it, and offload only the expensive commands — tests, builds, lints — to six junk-drawer PCs behind a memory-aware queueing wrapper around `go`.

---

## What it is

Chavda runs a Go CMS and a Go+Vue SaaS app, one of whose generated files takes 6.4 GB of RAM to compile. Five or six parallel agents each running their own test suite in their own worktree sent his desktop into OOM freezes. His fix is not isolation but *admission control*:

- `~/.local/bin/go` shadows the real toolchain. Commands are classified heavy/light, reserve expected peak memory (7 GB heavy compile, 3 GB heavy-module work, 2 GB light), and route to the least-loaded host whose `reserved + need ≤ budget`.
- Remote execution is made transparent: rsync the worktree to the *same absolute path* (error messages stay coherent), reverse-SSH tunnels so `localhost:5432` just works, real exit codes and artifacts copied back.
- Hard-won details: `flock` so dead processes release locks, a `GO_QUEUE_HELD` escape hatch so nested `go build` can't deadlock on its own slot, systemd-scoped 14 GB caps, and a 3-jobs-per-host cap after load averages above 20 thrashed timing-sensitive tests.
- The numbers: 93,500 commands queued since October 22 (~38k test runs, 20k npm checks), 0.6s median sync overhead, and no desktop freeze since.

Around the queue sits a full pipeline — `sharpen → plan → execute → review + forge → push → Gate 2 → ship → cleanup` — in herdr lanes with file-based lane state (`DONE <PR> <sha>`, `BLOCKED <reason>`), Opus reviewers instructed to assume the diff is broken, a "disprove" cycle on P0 findings, forge workers that fix each confirmed finding with a failing test, and shell-script gates whose exit codes, not agent claims, decide what proceeds.

## Key quotes

> "An agent session mostly waits. It sends a prompt, waits for the model, reads a file, and edits a file. That takes very little CPU. What hurts is what it runs."

The essay's central observation, and a genuinely useful decomposition: agent *inference* is cheap to host locally because it's mostly waiting; the verification tail is where compute goes. Most "where do agents run?" debates skip this and argue about the wrong resource.

> "An agent's report that 'all tests pass' is a claim. The final output at every barrier is the exit code of `pipeline-gate.sh`."

Verification scepticism as architecture: gates are scripts with exit codes, not trust.

> "Screen-scraping was fragile, files aren't."

One line that settles a whole class of multi-agent coordination hacks: lanes write event files, a watcher reads them.

> "I know but this is a tradeoff I am willing to make for now." — on agents running as his user, holding his keys, while some timers read arbitrary web pages (i.e. prompt-injection-exposed).

The honest part of the essay. He scores his own design *below* Dmitry's on exactly the axis that matters for catastrophe — secrets and injection — and says so.

> "If your problem is **heat, RAM and test time**, do what I did... If your problem is **trusting agents with your keys**, do what he did."

A clean decision heuristic, and unusually generous for a rebuttal post: he lists the three things Dmitry's design does better and says he's copying them.

## Themes

#pattern — offload commands, not agents: admission control on the verification tail instead of VM isolation of the agent
#tool — the `go` queue wrapper, herdr lanes, Tailscale-only networking, systemd timers
#concept — claims vs exit codes; decisions ledgered up front instead of mid-run interruptions ("take the recommended option, otherwise the most reversible one")
#tradeoff — convenience and one-environment simplicity traded against least privilege and network segmentation

## Opinionated take

This is the best kind of factory post: one with a foil. Because it's structured as disagreement with a real alternative, every decision comes with its *reason*, and the author keeps score against himself. The technical core — a PATH-shadowing wrapper that turns the ordinary toolchain into a distributed scheduler — is the standout idea. It's scrappier than it sounds (auto-reboot when a host wedges, twelve dated backups of the wrapper script, "one for each time I learned something about my own machines"), and that scrappiness is the honest texture of personal infrastructure.

The cost-accounting section deserves more attention than it will get: 65% of spend was the orchestrating session, 53% was sessions over 300k tokens, 28% was rebuilding the prompt cache after idle gaps — so the harness now forbids the orchestrator from reading code (it sends a scout) and hands off at the context cap because resuming costs ~30k tokens versus carrying a bloated session. That is unit-economics-driven harness design in miniature.

Where I'd push back: the "nothing changes for the agent" claim is a bit rosy — routing latency, remote-host flakiness and SELinux tunnel breakage are all failure modes the agent now shares its fate with. And his own security section shows the trade he's made is live, not hypothetical: agents running as the user who holds deploy keys, reading scraped web pages, is a standing injection path to production. He knows it. That candour is why the essay works.

## Related pages

- [[Self-Hosted Sandboxed Agentic Software Factory]] — the other homelab factory in the wiki (Saunders' single sacrificial box); together with Chavda's six-PC farm it shows the same idea at two hardware scales, and both inherit from the same lineage of self-hosting-first design.
- [[Staying Under the Line — Maintenance of an Agent-Written System (Dmitry)]] — the Dmitry of this post's title, on the maintenance side of agent-written systems; Chavda's pipeline gates and ledgered decisions are the shipping-side complement to Dmitry's sweeps-under-the-line discipline.
- [[How I Work From Anywhere Without Losing My Place (Triplett)]] — Triplett's Tailscale-plus-tmux device-hopping stack; Chavda's "laptop and iPad as remote terminals only" is the same conclusion reached from the hardware side rather than the connectivity side.
- [[Fences, Not Sandboxes]] — complicates Chavda's security posture: he keeps agents privileged and fences nothing, betting on gates and worktree isolation where that essay argues for hard containment boundaries.

---
*Sources: [[raw/offload-the-commands-not-the-agents]], [[summary/offload-the-commands-not-the-agents]]*
*Last updated: 2026-12-13*
