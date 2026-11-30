# Introduction to Uncertainty (Henning)

Christian Henning's tutorial argues that every ML model carries an uncertainty assumption whether its designer chose one or not, and that the interesting question is not how to quantify uncertainty but when that quantification must be *faithful* — close to the true conditional distribution — for the downstream decision to survive it. Through a running example (steering-angle prediction at a road split) and two case studies (factory defect inspection, wind-power reserve setting), he shows that faithfulness takes real work: a likelihood that can represent the truth, enough data, and inductive biases that hold up where data runs out — and that some decisions need none of it.

---

## The argument

The centrepiece is the lane-split example. A single-Gaussian model trained with MSE on human driving data predicts the *average* steering angle in the middle lane — straight into the divider — because every hypothesis in the model has one peak and the truth has two. Fixing it means enlarging the model class (a mixture of Gaussians), which is the modeller's job, not the optimiser's.

> "A network trained with mean squared error already has an uncertainty model, even if nobody chose it on purpose."

This is the quiet thesis of the piece and its most portable idea: the likelihood is never optional; silence is itself an assumption. Anyone training regressors without thinking about output distributions has picked aleatoric structure by accident.

The NLL decomposition into KL divergence plus the entropy of the truth gives the epistemics: training moves the model toward the truth, but since the entropy term is unknown, "the NLL alone cannot tell us how far away we still are." Fitting loss is a distance metric with an invisible zero point.

The Bayesian section adds a third source of uncertainty beyond aleatoric and approximation: how well the *learned* hypothesis approximates the best hypothesis in the model. His sharpest warning:

> "A misspecified model can still have a confident posterior: it is confident about the least wrong hypothesis it contains."

Confidence and correctness are orthogonal, and the failure is worse than miscalibration — the posterior concentrates, then points at the wrong thing.

On guarantees: conformal prediction delivers distribution-free coverage under exchangeability, but the guarantee "does not say whether the sets are useful" — a poor model just gets wider sets with the same coverage. And the inspection case study dissolves the calibration question entirely: labels are inspector-relative (borderline parts get different calls from different inspectors), the false-negative cost is unmeasurable and not even a single number, so the honest answer is a rank-ordered score tuned by an operator, not a calibrated probability.

The wind-power case is the mirror image: there the probabilities *are* taken at face value, the required quantile sits at 99%, and the Gaussian tail assumption makes shortages "come more than twice as often as planned" — because at the quantiles that matter, "we have the least data, and the assumptions built into the model decide the answer."

## Key themes

#concept #pattern

## Analysis

This is the best short treatment of uncertainty I have seen for practitioners, precisely because it refuses the usual menu format ("here are 5 ways to get uncertainty estimates") and instead asks what the estimate is *for*. The two case studies are chosen to pull in opposite directions — inspection ends up needing neither calibration nor guarantees, wind power needs both and can't fully have them — which teaches the meta-lesson better than any single example could: the decision, not the model, determines what "good uncertainty" means.

Two honest limitations. First, the treatment stays classical: no LLMs, and the framing "truth is a fixed joint distribution, data are samples from it" sidesteps the situations practitioners actually face now, where the label process itself is contested — though his inspector-relativity point quietly anticipates exactly that. Second, his own conclusion is anti-climactic by design: "ask what you gain from faithful uncertainty" is correct but requires the judgement he spent the essay showing is hard. The essay equips you to ask the question, not to answer it.

The deepest connection to this wiki is that agent systems are extreme versions of his tail problem: escalation thresholds, confidence gates, and reserve-style decisions are all τ-quantiles of model beliefs, taken at face value, in regions where data is sparsest and assumptions decide everything.

## Related pages

This gives the statistical backbone that [[Asking an LLM for Confidence Is Not a Measurement]] argues from: rumple shows a verbalised confidence score was never calibrated anywhere; Henning shows what calibration and faithfulness actually cost to earn, and that some decisions should never buy them — together they replace "is the number real?" with "does this decision need a real number?" It sharpens [[Jev Can't Be Calibrated]]'s distribution-dependence argument: Henning's inspector-relativity example (borderline parts, one label per part) is the ground-truth version of Molas's claim that calibration is a property of model *plus* population. It extends [[Decision Models for Evals (Hamel)]]'s threshold-tuning thesis into decision theory proper — the c_FP/c_FN threshold derivation is exactly the principled version of Hamel's "tune the threshold," with Henning adding the crucial caveat that the costs in the formula are usually unknowable. And it complicates [[The Lifecycle of LLM-as-a-Judge]]-style verification work: Henning's conformal section shows that a guarantee (coverage) and usefulness (tight sets) are separable properties — a distinction that maps directly onto eval suites that pass while measuring nothing.

---
*Sources: [[raw/introduction-to-uncertainty]], [[summary/introduction-to-uncertainty]]*
*Last updated: 2026-12-01*
