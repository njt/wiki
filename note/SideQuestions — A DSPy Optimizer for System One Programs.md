# SideQuestions — A DSPy Optimizer for System One Programs

Cmpnd's `dspy-side-questions` is a DSPy `Teleprompter` that improves decision-model programs (system one models like Jev) by having a reflection LLM invent extra yes/no questions, fitting a tiny regression that turns the original answer plus the side answers into a better final decision, and using GEPA to evolve the question list against the user's metric. It reports up to +49 accuracy points at roughly 2× cost and 1.0–1.2× latency — a bet that, for cheap parallel-question models, **eliciting more judgments beats reasoning harder**.

---

The core insight is specific to how system one models bill: one request has one shared state (task description + input), and the model reads that state once and answers *every* question in the request independently. Eleven questions cost about twice one question. So the optimizer can afford to ask a fan of cheap diagnostic questions — "does the review name a booking channel?", "does it tell a connected sequence of events?" — that the model can answer accurately in one pass but would never spontaneously connect to its verdict. The intelligence that the model lacks is moved into (a) the reflection LLM that writes the questions at compile time and (b) a small logistic regression fitted at compile time. At runtime the program is still a single fast decision-model call plus arithmetic.

---

## Architecture

A ~2,900-line Python package (`src/dspy_side_questions/`), mostly one compile pipeline:

- **`optimizer.py`** — `SideQuestions(Teleprompter)`. `compile()` splits data three ways (fit / search / check), runs the GEPA search, then builds three options per output field and picks among them greedily. `_Run` is the central object: it resolves the student's decision fields, holds the answer cache, and routes every candidate prediction through the student's real `forward()` to the metric — with `(example, prediction)` memoization, because the same pair gets scored dozens of times while options are compared.
- **`adapter.py`** — the GEPA adapter. A candidate is a single JSON string: **one shared list of side questions across all output fields** (`COMPONENT = "side_questions"`). Each field keeps its own fitted combiner, but the reflection LM evolves one list. `get_adapter_state`/`set_adapter_state` snapshot the *answer cache* into GEPA's checkpoint, which is what makes compile resumable.
- **`fitting.py`** — `FieldFit`: combiner fitting per question list, with stratified k-fold **cross-fitting** so fit-set search scores are held-out scores, and penalty `C` chosen per field+candidate from a 7-point grid by cross-fitted loss.
- **`combiner.py`** — the runtime model: L1 logistic regression for yes/no (`Noul`) and multinomial for `Choice`, Lasso for `Score`, over `[transformed original answer, side probabilities]`. Starts as the identity on the original answer, so an all-zero-weight question list is exactly the student.
- **`backend.py`** — `DSPyDecisionBackend` builds a `dspy.Predict` whose output fields *are* the questions (originals + side questions appended to the student's signature), so probing requests match what the optimized program will send. `Prober` caches answers per `(example, question-list)` — deliberately per-list, since adding questions can change a general LLM's other answers.
- **`program.py`** — `SideQuestionsPredict`, a drop-in `dspy.Predict` subclass that expands its signature with the side questions per request and applies the combiners to the raw probabilities. It records `fitted_on = prompt_id()` and warns when instructions/questions/demos no longer match what the weights were fitted on.

## Key techniques

- **Metric-only supervision, no gold labels needed.** Combiners are fitted from *metric targets*: for each training example the metric scores every possible answer to the original question (other fields at the student's answers), and `metric_targets` builds weighted rows from the margin between best and worst answers. A 0/1 metric over gold labels is just the special case of weight-1 rows at the gold answer.
- **Three-way per-field ablation on a held-out check set.** The final selection is not "did side questions help?" but per field: student / reanchored (DSPy's own threshold/cut refitting, no new questions) / side-question combiner. Greedy coordinate ascent over fields, a switch must strictly raise the check score, ties prefer the simpler option. This is the honest guard: the paper's gains survive because the optimizer is allowed to conclude *no*.
- **"Twenty questions with all questions written up front."** The reflection prompt (`reflection.py`) is unusually well-engineered: it forbids sequential adaptivity, demands coverage and non-redundancy, one judgment per question, affirmative phrasing, and gives the proposer the *current* question list with combiner weights so useless questions get replaced. This is few-shot prompt engineering as the actual algorithmic bottleneck.
- **Cross-fitting as eval hygiene inside an optimizer.** GEPA scores candidates on fit-set examples using out-of-fold combiner predictions, so the search doesn't reward overfit regressions — a detail most prompt-optimization work skips.
- **Resumable compiles.** `log_dir` checkpoints GEPA state plus the answer cache keyed by a hash of student signature, demos, question texts and example IDs; re-running with the same config restores the decision-model requests and even lets you raise `max_proposals` to continue a finished search.

## Design decisions

The authors optimize for **trustworthy compiles over impressive ones**: check-set ablation, cross-fitting, L1 sparsity (useless questions get exactly zero weight and are dropped from the shipped program), and a report dict recording what was chosen and why. The cost is compile-time compute — every candidate question list re-fits per-field combiners and the metric scores each possible answer per example — mitigated only by thread-pooled caching. Another trade: side questions are always binary `Noul`, sacrificing expressiveness for combiner simplicity and for the "one judgment per question" prompting discipline. And the shared question list across fields is a deliberate constraint: it keeps requests batchable when a program has several decision fields.

## Comparison notes

- It is the optimizer-shaped counterpart to [[Bag of Decisions (Doug Turnbull)]], which does the same move by hand: generate ~10 yes/no criteria per query, score each with Jev, combine. SideQuestions automates criterion generation and learns the combination weights from a metric instead of summing.
- Against [[DSPy Flex — Let the Model Write the Code]], it shows the conservative end of DSPy optimization: Flex lets GEPA rewrite program code; SideQuestions constrains the search space to a list of yes/no questions plus a regression, betting that for system one models the leverage is in *what to ask*, not *how to compute*.
- It takes [[System One Models and Jev]]'s "parallel questions over one shared state" property and treats it as an optimizer design constraint — and answers [[Jev Can't Be Calibrated]]'s local-recalibration advice with something stronger: not just recalibrate the threshold (the `reanchor_only` option does exactly that and often loses), but refit the whole decision on extra evidence.
- Where [[Decision Models for Evals (Hamel)]] warns to never ship the default 0.50 threshold, this goes further and makes threshold-tuning, ablation and question synthesis one metric-driven loop.

---
*Sources: [[raw/dspy-side-questions]], [[summary/dspy-side-questions]]*
*Last updated: 2026-12-29*
