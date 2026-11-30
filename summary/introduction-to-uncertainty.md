---
url: https://chrhenning.com/blog/2026/introduction-to-uncertainty/
title: "Introduction to Uncertainty"
author: Christian Henning
date_fetched: 2026-12-01
date_published: 2026
topics:
  - ai-research-and-models
  - guardrails-and-feedback-loops
---

Christian Henning's tutorial on uncertainty in machine learning, built around one running example (predicting steering angle from a car camera at a road split) and one governing question: not "how do we quantify uncertainty?" but "when is an uncertainty estimate *faithful* enough to be useful for a decision?"

The core argument: every model makes an uncertainty assumption whether you chose it or not — a network trained with MSE already has a Gaussian with fixed variance as its implicit uncertainty model, and where the truth is bimodal (the middle lane, where drivers split left and right) the MSE-optimal prediction is the average: straight into the divider. The NLL decomposition into KL divergence plus the entropy of the truth shows that training pulls the model toward the truth, but the entropy term is unknowable, so NLL alone can never tell you how far away you still are. Faithful uncertainty therefore requires a model that *contains* the truth (here, a mixture of two Gaussians), enough data, and inductive biases that hold up where data runs out.

Henning then walks through Bayesian inference (posterior over hypotheses, approximation vs. approximation-error uncertainty, the trap of a confident-but-misspecified posterior), conformal prediction (a distribution-free coverage guarantee that says nothing about set usefulness), and two decision-theory case studies. Visual defect inspection turns out to need *neither* calibration nor a guarantee — the false-negative cost is unmeasurable and labels are inspector-relative, so a rank-ordered score tuned by hand is the honest answer. Wind-power reserve setting is the opposite: probabilities are taken at face value, the required quantile sits deep in the tail where data is thinnest, and a Gaussian tail assumption made shortages arrive twice as often as planned at the 1-in-100 level.

The closing point is the thesis: before investing in faithful uncertainty, ask what the decision gains from it — but know what "faithful" would mean so you can judge what your shortcuts cost.
