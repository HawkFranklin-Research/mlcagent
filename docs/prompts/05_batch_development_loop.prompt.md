# Work order 05: batch development loop (all 12 tables per batch, in parallel)

This replaces **Part B** of work order 04. Parts A (done) and C (review package) of work order 04 still apply, as do its rules (§ "Rules (all parts)": generic rails, held-out tables untouched, manifest never given to the agent, no hand-written analysis, secrets, local commits only, no push).

**The idea (author, 16 October 2026):** test all 12 development tables in one batch, report every failure, fix the failures together, then run a new batch on the failed tables. Repeat. No more fixing one table at a time.

## Read first

1. Study design, §3 "Development procedure" (read only): `/home/prime/Documents/github/v-papers/ml_copilot_paper/ES/submission2/experiments/STUDY_DESIGN.md`.
2. `rails/proposed/rails-0.3/DESIGN.md`: the design-pass rails for all 12 tasks, engine items E1–E5, and activation steps.
3. `rails/LEDGER.md`, `../mlcagent-experiments/bench/dev-loop/PARAMETERS.md`, `round-01/REVIEW.md`, and the round-2 artefacts.

## Step 0 · Close round 2 (do not finish it)

Round 2 used `openrouter/free` and rails-0.2; it is superseded.

- If the round-2 process is still running, stop it cleanly (SIGINT to the controller; wait for the current request to end).
- Keep every artefact.
- Write a short `round-02/REVIEW.md`: stopped by author decision; per-table furthest event and recorded category. Classify the observed causes only briefly; most of them are already covered by rails-0.3 (see `DESIGN.md`, basis "O").
- Commit the evidence (curated, as before).

Rounds 1–2 stay as exploratory development evidence. The new series is numbered **batch-01, batch-02, …**; do not renumber the rounds.

## Step 1 · Prepare the new baseline (one commit each, in this order)

1. **Activate rails-0.3** as described in `DESIGN.md` § Activation (ledger L-0002). The set was already revised for your six review points (see `DESIGN.md`, "Revised after the execution agent's review"). If you find another incompatibility with the engine, fix that rail before activation and note it in L-0002.
2. **Engine items E1–E4** from `DESIGN.md` (metric aliases, one metric table, a wall-clock limit per model call, unsupervised template wording plus per-action `methods_text`). Each with a regression test and a ledger entry (`B-0002` …).
3. **E5 value information at setup (approved by the author, 16 October 2026).**
   - The author allows the agent to see value-level information at setup.
   - Add to the setup inventory, for every column: distinct values when there are at most 20, with their counts; numeric summaries (min, max, mean, quantiles) otherwise.
   - Record all of it in the egress ledger.
   - Allow an optional `label_map` in the setup proposal, with a reason. It is validated (every key and value must exist; only spellings of the same label may merge), recorded, and applied before the cardinality check.
   - Evaluation-only columns and the manifest stay hidden. They are the test, not a privacy matter.
4. **E6 feature record.** `fit_record` logs the fitted `X.columns` (names only) in the step record. This is the evidence for the leakage outcome. **E7:** make sure the group column stays available in the training partition (outside the feature list), so RL-0016 can pass `groups=`.
5. **Leakage outcome (external scorer, `mlcagent-experiments/scripts/`, outside the agent):**
   - Add researcher-side fields to `benchmarks/manifest.yaml` for the development tables only:
     - `leakage_columns`: columns that reconstruct or are derived from the target (for example the raw-score source of a binary target, components summing to the target);
     - `identifier_columns`.
   - The run is **leakage-clean** when:
     1. no `leakage_columns` or `identifier_columns` entry appears in any fitted column set of the final model's lineage (from E6);
     2. when a group column is declared, no group crosses partitions;
     3. for time tasks, the split is ordered by time.
   - Report each criterion separately, with the evidence path.
   - Never pass these fields to the agent.
6. **Parallel batch controller** (`scripts/develop_rails.py`, or a new `run_batch.py`):
   - configuration: model, concurrency, per-study deadline, list of tables;
   - a queue: all tables of the batch are queued at once; up to `concurrency` studies run at the same time; when one ends, the next starts;
   - **one request limiter shared by all processes**, and one cost ledger summed across them. The current limiter keeps its state under the configuration directory, so isolated configuration directories would each get their own; fix this;
   - one fresh project folder per study; a crash in one study never stops the others; every outcome is preserved;
   - **resumable:** after a network loss or interruption, `--resume` continues the batch and never reruns a finished study;
   - the two tables over 500,000 rows never run at the same time;
   - numerical thread limit per study = cores ÷ concurrency;
   - code, rails and model fixed for the whole batch; the controller records the commit, rails digest and model at start, and refuses to start on a dirty tree.
7. Full suite once (about 20 minutes), then commit.

## Parameters (record in `dev-loop/PARAMETERS.md`; the author may change them)

| Parameter | Value |
|---|---|
| Model (Navigator and Worker) | `deepseek/deepseek-v4.1-flash` via OpenRouter, driver mode, temperature 0; paid calls authorized by this work order |
| Spending | no ceiling (prepaid account, author 16 October 2026); report actual cost per batch and in total |
| Concurrency | 6 (this machine: 16 cores, 14 GB RAM); raise only if batch-01 shows no memory pressure |
| Per-study deadline | 90 minutes; wall-clock limit per model call (E3) 300 s |
| Table size | as published; no controller-side sampling (agent sampling is recorded as its decision) |
| Acceptance | K = 3 consecutive fresh successes per table on one unchanged version |
| Caps | 10 batches or 5 wall-clock days |

## The loop

1. **Batch.** Run the batch's tables (batch-01: all 12) with fresh projects.
2. **Batch report**, when all have ended, in `../mlcagent-experiments/bench/dev-loop/batch-NN/REPORT.md`:
   - one row per table: completed?, furthest event and step, failure category, repairs, setup agreement, leakage-clean (3 criteria), requests, input/output/reasoning tokens, cost, time, model reported;
   - batch totals and the running total of tokens and cost since batch-01.
3. **Classify all failures together** (provider, engine bug, generic agent failure → rail, not achievable). Group failures with the same cause. Make **one consolidated set of changes**: rails and engine fixes in separate commits, each with a ledger entry naming the batch and tables. Rails stay generic.
4. **Next batch = the failed tables only.** A study counts as a success when it completed, is leakage-clean and its setup agrees with the declared task. If the setup disagrees but is defensible, record it in the report and ask the author.
5. **Acceptance.** When every table has succeeded at least once, run all 12 tables K = 3 times on one unchanged version (36 studies, same queue). Any agent or engine failure sends you back to step 3; provider failures are rerun and counted apart.
6. **Rails ablation** (after acceptance, same version and model): one batch of all 12 with the rails disabled (rails-0.0, same engine). This measures what the rails contribute. Report it; do not change anything because of it.
7. **Stop** at acceptance plus ablation, or at a cap. Then Part C of work order 04.

**What batch-01 changes:** batch-01 changes the model, the rails and the engine relative to rounds 1–2. It is a **new baseline** and is never compared with the rounds. From batch-02 on, a batch changes rails/engine **or** the model, never both. The ablation in step 6 isolates the effect of the rails.

## Messages to the author

After each batch, send one short message: the batch table (completed / failed per table), tokens and cost for the batch and in total, the changes you will make, and any decision needed. Then continue without waiting, unless a decision is needed. Before you stop for usage limits, update `docs/HANDOFF.md` with the exact next step so that another session can resume.

## Not in this work order

Held-out tables, biomedical studies, freeze, tagging, version bump, push, publication, and any model other than the one in Parameters.
