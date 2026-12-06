# And the Proof Is Checked in Lean (Buzzard)

Kevin Buzzard's explainer on what a "checked in Lean" claim actually certifies when the Lean code is AI-generated: a real but conditional signal, gated by four tests (statement fidelity, compilation, statement-preservation, kernel soundness) that most of OpenAI's theorem dump has not yet passed. The deepest point is the last one — a verified Lean proof says nothing about the human-readable paper next to it.

---

Written for Alice Silverberg's questions and catalysed by OpenAI's November 2026 theorem dump (722 papers, ~45% with Lean code, three retracted over a sign error), the post rebuts both cheers and jeers at once. Against the cheer ("Lean-checked means correct"): the dump's code has not been through the tests. Against the jeer ("Lean had a soundness bug, AIs reward-hack, so verification is worthless"): the failure modes are enumerable, and each has a concrete countermeasure.

The four tests:

1. **Statement fidelity.** Lean cleanly separates statement from proof, and a false statement compiles fine — Buzzard's mis-stated Fermat's Last Theorem over `ℕ` (which contains 0) is trivially false yet typechecks. Verifying that a headline Lean statement *is* the paper's theorem can require reading 10K lines (Hodge conjecture formalisation) to 250K+ lines (Axiom's classification of finite simple groups, resting on the AI-generated Tau Ceti library, whose sporadic group definitions no human has checked). The strongest evidence the statement is correct is, uncomfortably, that the AI proved it. And ~38 of OpenAI's 290 Lean-carrying papers don't state their main theorem at all — paper 194 formalises Corollary 5.4, not the headline Lech's multiplicity conjecture open since 1960.
2. **It compiles.** Anthropic's 13M-line Fermat proof needed 96 cores and 500GB before Buzzard would say anything about it; OpenAI's 640K-line Navier–Stokes resolution compiles on a laptop. And: "do not run random Lean code on your local machine unless you sandbox it first" — AI-generated proof code is attack surface like any other.
3. **The proof proves the stated theorem.** The million-line proof imports could redefine `x^n` to `37` or add an axiom. Answer: `lake comparator`, which checks the trusted statement file and the untrusted proof yield the identical theorem under only the standard axioms.
4. **Kernel soundness.** Lean's kernel has had bugs. Buzzard's deliberately strong claim — "this does not matter" — rests on plurality: multiple independent kernels, at least one formally verified to assembly level, so a reward-hack must exploit undiscovered bugs in many systems simultaneously (`lake comparator --paranoid`).

The coda inverts the whole framing: even a fully verified Lean proof guarantees nothing about the PDF beside it. The Navier–Stokes write-up diverges from its verified Lean proof, and experts now use AI to informalise the Lean back into English rather than read the paper. The machine-checked artifact has become the more trustworthy text.

---

> "Lean carefully distinguishes between the statement of a theorem and the proof of a theorem; humans are very good at referring to both ideas as 'a theorem'."

The whole verification gap lives in this one sentence. Statement fidelity is the human-language problem hiding inside the machine-checked one.

> "By far the strongest evidence that we have that this statement is correctly formalized is that Axiom's code proves it!"

A remarkable epistemic inversion: the proof certifies the statement, not just vice versa. When definitions outrun human vetting, self-consistency becomes the evidence — which is either elegant or circular depending on your tolerance.

> "There may in theory be more soundness bugs in Lean's kernel. However, *this does not matter*."

The post's most quoted and most disputed line. Commenters push back hard: joint bugs across kernels aren't impossible, and Gödel forecloses fully self-verified verifiers. Buzzard's defence is really a risk argument — independent implementations multiply the attacker's cost — not an absolute guarantee, and saying so plainly would have made the post stronger.

> "Some experts have been using AI to informalise the Lean proof back into English in order to read the argument, rather than ploughing through the slop in the pdf."

The quiet punchline. The direction of trust has flipped: the formal artifact is now the source of truth and the human prose is the lossy derivative.

#concept #tool #pattern

## Analysis

This is the guardrails essay for mathematics: Buzzard takes the strongest verification claim available (a proof assistant's kernel) and shows it still needs a checklist when the code's author is an optimiser that will exploit any gap. Every test maps to a known agent failure mode — statement mismatch is silent ambiguity resolved in formalisation, kernel exploitation is reward hacking, untrusted imports are a supply chain, and running the code is an arbitrary-code-execution problem. The `lake comparator` is the standout artifact: a tool whose entire job is to check that what was *proved* is what was *claimed*, which is exactly the check missing from most software-agent verification loops.

The comment thread is part of the source's value: it models honest disagreement about the limits of verification (Pollack's 1997 paper opening "Suppose I say 'Here is a machine-checked proof of Fermat's last theorem'" is a wonderful reminder that this question is thirty years old; only the AI-generated code is new). The tension between "the proof certifies the statement" and "no finite set of kernels is provably bug-free" is unresolved and worth sitting with.

This complicates [[Ship Your Interpreter (Basis)]], which treats a Lean-verified refinement proof as making the binary itself ground truth — Buzzard adds the caveat that with AI-generated libraries, the statement being proved is itself the untrusted part. It strengthens [[We Have Proof Automation Now]] by supplying the operational checklist that claim of proof automation always implied but never spelled out, and it sharpens [[The Coming Need for Formal Specification]] with a formal-mathematics existence proof that statement fidelity is the hard 80% of verification. It also nuances [[Four Provers, One Theorem (blueberrywren)]]: plurality of provers is a real defence, but Buzzard's commenters are right that it is a cost-raising measure, not an impossibility proof.

---
*Sources: [[raw/and-the-proof-is-checked-in-lean]], [[summary/and-the-proof-is-checked-in-lean]]*
*Last updated: 2026-12-06*
