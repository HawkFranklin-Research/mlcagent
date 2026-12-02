# Work order 04: autonomous agent, rails, new problem types, and the rails development loop

You build what MLCA needs to run autonomously from a bare dataset to a report. Then you run it, repeatedly and live, on the 12 development tables. Every time it fails, you find the generic cause and add a **rail**. You are the main designer of the rails. The author reviews all of them at the end. Work through Parts A–C in order, without waiting between them. Stop at the end of Part C, or earlier on a real blocker.

## Read first

1. `AGENTS.md`, then `plan.md`, section "Organized plan (15 October 2026)" (items O1–O9).
2. The study design (read only): `/home/prime/Documents/github/v-papers/ml_copilot_paper/ES/submission2/experiments/STUDY_DESIGN.md`, especially §2–§4.
3. `benchmarks/README.md`, `benchmarks/manifest.yaml`, `benchmarks/DOWNLOAD_REPORT.md`.
4. How a run works today:
   - `src/mlca/api.py` (Session) and `src/mlca/engine/` (`turn.py`, `guided.py`, `options.py`, `questions.py`, `checks.py`, `split.py`, `scope_guard.py`);
   - `src/mlca/roles/` (Navigator, Worker, prompts) and `src/mlca/runner/` (`run_step.py`, `static_checks.py`);
   - `src/mlca_runtime/` and `src/mlca/evaluation/` (`bench.py`, `metrics.py`, `failures.py`);
   - `templates/tabular_classification/`, `templates/survival/`, `docs/templates.md`, `docs/metrics.md`.
5. Earlier live development evidence, to learn the failure patterns:
   - `../mlcagent-experiments/bench/validation/2026-10-15-nemotron/` (REPORT.md, failure-details.json, patches v1–v4);
   - `../mlcagent-experiments/bench/SMOKE_*.md`.

## Rules (all parts)

**Rails**
- **A rail is generic.** It may not name a dataset, file, column, value or domain. "After a preprocessor is fitted, transform each partition once; never re-transform transformed data" is a rail. "Drop `num` in heart disease" is not.
- A rail is one of:
  - an **instruction** (text in the Navigator or Worker prompts, scoped by role, event and problem type);
  - a **check** (deterministic engine code: a static check, runtime validation or data-review rule);
  - a **default** (deterministic engine behaviour).
- A rail **never weakens** an engine rule (test lock, train-only fitting, sandbox, scope guard, evidence citations) to make a run pass. If a check is wrong (a false positive, like the `"/"` path check fixed in `387d277`), fix it as an engine bug, with a regression test, and log it as a bug fix, not as a rail.

**Data**
- **Never touch the held-out tables** (`benchmarks/heldout/`): no runs, reads, profiling or headers. Only the development tables are used.
- **The manifest is not given to the agent.** `benchmarks/manifest.yaml` (targets, evaluation-only columns, known traps) is for scoring and for you. It must never be readable by a run, passed in a prompt or used by engine code at run time. The only exception is the loop driver (outside the engine), which reads the evaluation-only column names to pass `--exclude-columns`. The agent sees only the registered data file, minus those columns.
- **No hand-written analysis.** Never pass a hand-written analysis script off as the agent's work, never edit run outputs, and never delete a failed run. Every run is kept, including failures and provider failures.

**Secrets**
- The OpenRouter key comes only from the `OPENROUTER_API_KEY` environment variable, or the secure keyring entry the author configured. Never print, log, copy or commit it. If no key is available, stop and ask.
- Do not open files named `*keys*`.

**Git**
- **No push, remote change, publication or upload.**
- **Local commits are authorized** by this work order: one commit per rail or fix (its ledger entry names the commit), and one commit per finished part, in `mlca-revized` and `mlcagent-experiments`.
- Never commit `*.local.md`, `*.local.yaml`, `.mlca/private`, `.mlca/env`, `.mlca/data`, `data_prep/` or `benchmarks/datasets/covertype_uci.csv` (75 MB; its storage is the author's decision).
- Commit the existing uncommitted dataset work (work order 03) first, as its own commit, without Covertype.

**Tests**
- Focused offline tests for each change.
- The full suite (`uv run pytest -q`, about 20 minutes) at the end of Parts A and B and before each commit that touches the engine.
- No long offline acceptance runs: the live runs are the acceptance.

---

## Part A — build (offline, fake or scripted providers in tests)

### A1 · Rails layer and ledger (O3, O4)

- **Location:** `rails/` at the repository root, beside `templates/`, shipped as package data like the templates. One YAML file per rail:
  ```yaml
  id: RL-0001
  kind: instruction            # instruction | check | default
  roles: [worker]              # navigator | worker | engine
  events: [preprocess, model]  # or [all]
  problem_types: [all]         # binary | multiclass | multilabel | regression | multioutput_regression | clustering | representation | survival | all
  text: "..."                  # for instructions; short, imperative
  check: mlca.rails.checks.no_double_transform   # for checks/defaults: code reference
  reason: "..."                # the generic failure it prevents
  ledger: L-0001
  added_in: rails-0.1
  ```
- **Loading and snapshot:**
  - A loader validates rails (unknown fields, scopes and duplicate ids are errors).
  - Instruction rails are injected into the Navigator and Worker prompts for matching role, event and problem type, in id order, under a fixed heading.
  - Check and default rails run at fixed engine points.
  - The rails set is snapshotted into each project at init (`.mlca/rails/`, hash-checked on open, like the template snapshot).
  - Its version and SHA-256 go into `RunSnapshot`.
  - A check rail that fires writes a log record with the rail id, so the metrics can count it.
- **Baseline:** today's prompts and templates at the starting commit are **rails set `rails-0.0`**. Do not refactor existing prompt text into rail files unless a ledger entry needs it.
- **Ledger:** `rails/LEDGER.md` (or `rails/ledger.yaml` plus a generated `LEDGER.md`). One entry per rail or engine bug fix:
  - id and date;
  - failure evidence: run path in `../mlcagent-experiments`, dataset id, `model_reported`, event, step, failure category, and a one-line error with no data values;
  - generic diagnosis;
  - change: rail id or "engine bug fix", files, commit;
  - verification: which fresh runs passed afterwards.
- **Genericity test:** `tests/unit/test_rails_generic.py` fails if any rail text or reason contains a development dataset id, a file name, or a column name from the development tables in `manifest.yaml`. Read the development CSV headers only, never `heldout/`.
- Tests: loader validation, prompt injection by scope, snapshot hash on open, rail-fired records, the genericity test.

### A2 · Templates for the new problem types (O5)

Add templates beside `tabular_classification` (binary, multiclass) and `survival`. Follow `docs/templates.md`: short goals, sub-goals checked by code, the same engine rules. Keep each template small. The rails loop will improve them, and a template change during the loop is logged in the ledger like a rail.

| Template | Covers | Essentials |
|---|---|---|
| `regression` | one or more numeric targets (abalone, bike sharing, energy efficiency) | baseline linear model plus one alternative; primary metric chosen and recorded at validation (RMSE by default; Poisson deviance or MAE allowed with a recorded reason, e.g. for counts); multi-output: per-target and averaged metrics |
| `multilabel_classification` | several categorical targets per row (anuran calls) | per-label and joint metrics (macro F1, Hamming loss, subset accuracy); group-aware split available |
| `clustering` | no target (seeds, online retail) | features may need to be built from a transaction table (one row per entity); fit on training rows; internal metrics (silhouette, Calinski–Harabasz, Davies–Bouldin, stability across resamples) choose k; **required output:** cluster assignment per row with row identifiers |
| `representation` | unsupervised embedding (optical digits) | fit on training rows (PCA and an autoencoder; scikit-learn first, torch only through a package approval); reconstruction error on validation and test; **required output:** embeddings per row (training and test) with row identifiers |

**Decided 2026-10-15 (author):** evaluation-only columns never enter the project, and the engine rules stay unchanged. The agent's clustering and representation workflows are fully unsupervised. External metrics are computed after the run by a separate, labelled **evaluation scorer** in `../mlcagent-experiments/scripts/`, beside the inference scorer:
- clustering: ARI and NMI;
- representation: a linear probe fitted on training embeddings and scored on test embeddings.

The scorer measures the agent; it is never reported as the agent's work.

**Engine support:**
- **Evaluation-only columns:** removed at registration (they never enter the project, a prompt or a step input); their names come from the run configuration, never from the agent. The evaluation scorer joins them back by row identifier after the run.
- **Time-ordered split:** a time split policy, if no template action exposes it yet.
- **Several targets** in the brief and state.
- **Gates and checks:** generalise the ones that assume a single target.

Tests: a scripted synthetic run per template to `report`; evaluation-only columns absent from the project, prompts and every step input; the evaluation scorer reproduces ARI, NMI and probe scores on a synthetic run.

### A3 · `mlca run <path>` (O1)

`mlca run <file-or-folder> [--brief TEXT] [--autonomous | --halt-window SECONDS] [--out DIR] [--runs N] [--config FILE]`

- Creates a fresh project and registers the data. A folder may hold one table, or a primary table plus others; if unclear, the agent asks (see below).
- **Inference by the agent (Navigator), recorded with reasons:**
  - problem type and template;
  - target column(s) or none;
  - unit of observation and repeated subjects;
  - group and time columns;
  - identifier and leakage suspects.

  (Evaluation-only columns are not inferred. The loop driver, which is outside the engine, passes their names with `--exclude-columns`, and the engine removes them at registration; see A2.)

  The engine validates each proposal (columns exist, types fit the template) and records it. Reuse the existing AI-assisted study setup, study-field proposals and data review (`engine/questions.py`, MX2) rather than building a parallel path.
- **Asking only when unsure:** the agent may ask a question with options and its recommendation. In autonomous mode the recommendation stands, and the record says so (an auto-resolved question).
- **Running:** the guided turn loop (P15), with approvals answered by an autonomous policy, recorded with a policy principal distinct from humans. Ends at `report` or a terminal failure, writes `mlca metrics`, exits non-zero on failure.
- **`--runs N --out DIR`:** N independent fresh runs, reusing the `mlca bench` machinery (pacing, cooldowns, summaries). Equivalently, allow a bench task card with only `data` and `mode` (no brief or target) to run through the same inference path.
- **Inference scoring** (outside the run): a script in `../mlcagent-experiments/scripts/` compares the recorded inference with `manifest.yaml`: correct problem type, target(s), group and time columns.
- Tests: scripted end-to-end from a bare CSV; inference records present; manifest never read by the run (test by placing a poisoned manifest next to the data).

### A4 · Halt window (O2)

- Each agent decision (inference proposals, option choices, auto-resolved questions, approvals the policy would answer) opens a decision window.
- **TUI:** a visible countdown with a Halt key. **CLI:** a single-key prompt.
- Halting lets the human pick another option, give a scoped instruction, or confirm. On expiry, the agent's choice stands.
- `--autonomous` sets the window to 0. Default 60 s, recorded in `RunSnapshot`.
- Records: window opened, halted or expired, override, timings, principal.
- Tests with a fake clock.

The development loop runs autonomously, so A4 is not exercised in Part B. Build it now so that the code is complete before the freeze.

### A5 · Measures (O7)

Add to `mlca metrics` and the bench summary:
- halts and overrides (by event);
- auto-resolved questions;
- inference choices (and, through the scoring script, inference correctness);
- rails version and hash;
- rails fired (by rail id);
- `model_reported` distribution per run, since the free router changes model per request.

Unknown values stay `unavailable`, never 0. Update `docs/metrics.md`.

**End of Part A:** full suite passes; `docs/rails.md` (concept, file format, genericity rule, ledger), `docs/templates.md` and the README updated; one local commit per item.

---

## Part B — the rails development loop (live; authorized by this work order)

> **Superseded on 16 October 2026 by `05_batch_development_loop.prompt.md`** (all 12 tables per batch in parallel, DeepSeek V4.1 Flash, rails-0.3). Kept for the record.

### Setup

- **Model:** `openrouter/free` (the free router) for Navigator and Worker, in driver mode. Pacing 16 requests/min.
- Record `model_reported` for every request. The router's model mix is part of the evidence, not a defect.
- **Before the first round:** check the account's free-request limits (OpenRouter's key endpoint) without printing the key. Estimate requests per round from the first runs. If the daily free limit cannot carry a round, stop and report to the author (more credit, or a slower schedule).
- **Outputs:** `../mlcagent-experiments/bench/dev-loop/round-NN/<dataset-id>/run-NNN/`, one fresh project per run, plus `round-NN/SUMMARY.md` and the bench summary files.
- Commit run evidence per round, never private, environment or data folders.

### Parameters (the author may change them; record the values used in `dev-loop/PARAMETERS.md`)

| Parameter | Value |
|---|---|
| Acceptance: consecutive fresh completions per table, unchanged rails | K = 3 |
| Cap: maximum rounds | 12 |
| Cap: maximum wall-clock days | 5 |
| Table order within a round | simple → complex, as in the manifest |

### Loop

1. **Round.** Run every development table once with `mlca run --autonomous` (fresh project each run). Skip no table.
2. **Classify every failure** into exactly one of:
   - **provider** (rate limit, outage, empty response): rerun later; never a rail;
   - **engine bug** (MLCA code wrong, including a wrong check): fix with a regression test, log as a bug fix;
   - **agent failure with a generic cause** (wrong inference, invalid code pattern, wrong method for the problem type, ignored contract): add or refine a rail, with an offline regression test reproducing the failure through scripted model output where possible;
   - **not achievable** (a genuine limit of the approach or the free models): record it as a limitation with evidence; no rail.
3. **Check genericity** before committing a rail: would it be correct on any table of this problem type? If it only makes sense for one table, it is not a rail.
4. **Bump the rails version** (`rails-0.N`), commit, update the ledger.
5. **Next round.** Rerun the failed tables and at least half of the passing tables, so that a new rail cannot silently break them.
6. **Acceptance round.** When every table has completed at least once on the current rails: run K fresh runs per table with no changes. Any agent or engine failure sends you back to step 2. Provider failures are rerun and counted separately.
7. **Stop** when the acceptance round passes, or at a cap. What still fails at the cap is reported as a limitation, not patched around.

Also track, per round:
- completion per table;
- failures by category and event;
- repairs per step;
- inference correctness;
- requests, tokens, `model_reported` mix;
- time split.

---

## Part C — report and review package (then stop)

- **`rails/REVIEW.md`, for the author's review:** every rail with its kind, scope, text or check, ledger cause (with evidence paths), the rounds before and after it, and a line on why it is generic. Engine bug fixes listed separately. Rails you considered and rejected as dataset-specific, with the reason.
- **`../mlcagent-experiments/bench/dev-loop/REPORT.md`:**
  - the parameters used and whether acceptance was reached;
  - a per-round table: tables completed, failure categories, rails added;
  - the final per-table status with remaining limitations;
  - inference correctness;
  - requests, tokens and `model_reported` mix;
  - provider failures reported apart from agent failures.
- **Status docs:** update `docs/HANDOFF.md`, `docs/IMPLEMENTATION_STATUS.md`, `plan.md` (status of O1–O8; O9 freeze not started) and `CHANGELOG.md`.
- **Do not freeze, tag, bump the package version, publish or push.** The freeze is the author's decision after reviewing the rails.
- **Final message:**
  - what was built;
  - rails count by kind;
  - acceptance result;
  - the list of local commits;
  - anything left uncommitted;
  - the full-suite result;
  - every blocker or decision needed from the author.
