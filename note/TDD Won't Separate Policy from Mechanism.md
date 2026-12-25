# TDD Won't Separate Policy from Mechanism

A Clojure developer argues that TDD naturally decouples side effects from pure functions (because coupled effects make tests painful) but does *not* decouple policy from mechanism (because mixed policy makes tests *easier*) — so the fix must live in the agent workflow itself, not in a skill you remember to run. He builds skill-patch to inject policy/mechanism checks into every step of the Superpowers process, with a small before/after experiment showing hard-coded policy now caught by tests.

---

## The asymmetry at the heart of the essay

The author learned policy/mechanism separation in person, from Arne Brasseur, two or three times — and still couldn't see it in his own code:

> "I noticed at once when my code was not easy, but when policy got mixed in (that is, when it was not simple), I did not feel anything."

That's the Hickey distinction (Simple Made Easy) turned into a diagnostic: *easy* has a felt signal, *simple* doesn't. His operational test for policy is better than any definition:

> "Can I say who would want to change this, and why? If I can, it is policy. If I can't, I leave it alone for now."

Note the escape hatch — it's a question about *who changes it*, not about taste. A tax rate is nobody's taste and is still policy.

## Why TDD catches effects but not policy

> "When side effects are not separated, tests are hard to write, and whoever writes them will soon notice. When policy is not separated, tests are actually easier to write, because there are fewer parameters to prepare."

This is the essay's one genuinely sharp structural claim. TDD's famous "design pressure" is not uniform: it pushes only on whatever makes tests *harder*. Hard-coded policy makes testing easier, so the loop actively rewards the coupling. His fix is elegant: test with the values production doesn't use (retries with 2 and 5, never 3). Then hard-coding fails the test immediately, and the pressure flips direction.

## Skills aren't enough; process is the unit

> "I was satisfied for a while... Before long, though, I felt that this was still not right, because it needed too much human intervention."

A skill is a tool you must remember to pick up. His reading of Superpowers is that it's really a *process* with each step hooked to the next, and — in the essay's best framing of why that matters —

> "The tokens it has already produced become part of the context, and they change the probabilities of the tokens that come after... it works a lot like chain of thought, scaled up to the whole development process."

People complain Superpowers burns tokens; he answers that the burn *is* the mechanism. That's a defensible reading of why long structured workflows outperform one-shot prompts, and it reframes token cost as a design quantity rather than waste.

## The delivery mechanism: patch, don't fork

Since Superpowers sets a deliberately high bar for changing its own skills (evaluation evidence required, general-purpose workflow), he built **skill-patch**: small Markdown patches applied at skill-load time, leaving upstream files untouched so upgrades still work. The policy/mechanism patch touches four steps: find changeable decisions at design, require parameters in plans, avoid production values in tests, re-check at review. Experiment: 3 runs without patches, hard-coded limit missed every time; 3 runs with, caught every time. He is honest that n=3 with a spec difference between groups isn't rigorous — but the direction matches the theory.

## Take

This is one of the better small essays on agent-era practice because it refuses the usual move. The usual move is "TDD is good / TDD is theater." His position is finer-grained: TDD's design pressure is real but *asymmetric*, and one important coupling class sits entirely outside its reach. That makes it a direct, constructive rebuttal to the [[TDD Inside the Agent Loop — Theater or Actual Value?]] null result — not by disputing the data, but by showing a benefit TDD never delivered and was never going to. It also strengthens the [[Superpowers for Humans (O'Reilly)]] account of Vincent's management-first philosophy from the consumer side: where Vincent says trust the process, this author explains *why* the process works (token-conditioned chain of thought) and then extends it rather than merely adopting it. The patch-don't-fork mechanism is a nice third data point alongside the skill ecosystem essays ([[A Smart Bear Skills]], [[Agent Skills Library (dzhng)]]) that personalization of shared workflow systems is becoming its own tooling category.

The weak point: the experiment can't separate the patch's test-step effect from the policy-table-in-spec effect, and he says so. The stronger implicit claim — that per-step injected checks beat a review-time critique skill — rests on intuition, not data. Still, "tests reward the coupling you didn't separate" is a sentence worth keeping.

#concept #pattern

---
*Sources: [[raw/tdd-policy-mechanism]], [[summary/tdd-policy-mechanism]]*
*Last updated: 2026-12-25*
