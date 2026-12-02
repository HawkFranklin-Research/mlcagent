# Work order 03: download and organise the development and held-out tables

You are preparing the public datasets on which MLCA's rails will be developed (12 development tables) and checked after the freeze (4 held-out tables). This is data preparation only: no analysis, no MLCA runs, no model calls.

## Read first

1. `plan.md`, section "Organized plan (15 October 2026)" (work item O6).
2. `benchmarks/README.md` and `benchmarks/datasets/pull_datasets.py` (how the first six tables were made).
3. The design and the confirmed dataset list: `/home/prime/Documents/github/v-papers/ml_copilot_paper/ES/submission2/experiments/STUDY_DESIGN.md`, section 3, "Datasets". Read it; do not edit it.

## Hard limits

- **No commit, push, upload or publication.** Leave every change uncommitted and report it.
- **No MLCA command on any table** (`mlca init`, `mlca run`, `mlca bench`, TUI), no task cards, no model or LLM calls.
- **Held-out tables (`benchmarks/heldout/`):** download, convert to CSV, verify the row and column counts, and hash them. Nothing else: no profiling, previews, plots, class distributions or summaries beyond the counts. Nobody may study them before the freeze.
- **Do not change the six existing files** in `benchmarks/datasets/`, `pull_datasets.py` or the existing lines of `SHA256SUMS.txt`. Existing cards and development records refer to them by path and hash.
- Do not add dependencies to `pyproject.toml`. Run the download with a throwaway environment, for example `uv run --no-project --with ucimlrepo --with pandas --with openpyxl --with pyyaml python benchmarks/pull_benchmarks.py`.
- Do not open files named `*keys*`; no credentials are needed (all sources are public).
- Do not edit `../mlcagent-experiments/` or the paper repository.

## Target layout

```
benchmarks/
  README.md              dataset card: update (all 18 tables, roles, licences)
  manifest.yaml          NEW: one entry per table (schema below)
  pull_benchmarks.py     NEW: regenerates the 12 new tables deterministically
  datasets/              development set (+ the 2 survival tables, role outside_rails)
    (6 existing files, unchanged)
    covertype_uci.csv  anuran_calls_uci.csv  abalone_uci.csv  bike_sharing_hourly_uci.csv
    energy_efficiency_uci.csv  seeds_uci.csv  online_retail_uci.csv  optical_digits_uci.csv
    SHA256SUMS.txt       append lines for the new files and pull_benchmarks.py
  heldout/               NEW
    README.md            "Held out until the freeze: do not run, profile or inspect"
    bank_marketing_uci.csv  steel_plates_faults_uci.csv  wine_quality_uci.csv  wholesale_customers_uci.csv
    SHA256SUMS.txt
```

## Conversion rules (all tables)

- One UTF-8 CSV per dataset, comma-separated, one header row, no index column.
- **As published:** original column names, values, row order and units. No cleaning, imputation, type fixing, dropping of columns or rows, deduplication, or derived targets. Handling the data is the agent's job, and the quirks are part of the test.
- Only the format changes listed per dataset are allowed (joining official parts, adding a header from the UCI variable table, Excel → CSV, `;` → `,`).
- Keep identifier-like columns as text exactly as published (no `1234.0` from float conversion; missing stays empty).
- Prefer the original files from the UCI download archive. Use `ucimlrepo` only where it returns the published columns and values unchanged. Record which route you used.
- Write with a fixed line ending (`\n`), so that a rerun of `pull_benchmarks.py` produces byte-identical files. Check this by running it twice.

## Datasets

Development (`benchmarks/datasets/`):

| File | Source | How | Expected | Notes for the manifest |
|---|---|---|---|---|
| `covertype_uci.csv` | [UCI 31](https://archive.ics.uci.edu/dataset/31/covertype) | `covtype.data` from the archive + column names from the UCI variable table (or `fetch_ucirepo(id=31)` if unchanged) | 581,012 rows × 55 columns | target `Cover_Type` (7 classes); multiclass, complex; OpenML data 1596, AMLB task 7593 |
| `anuran_calls_uci.csv` | [UCI 406](https://archive.ics.uci.edu/dataset/406/anuran+calls+mfccs) | `Frogs_MFCCs.csv` from the archive | 7,195 rows × 26 columns (22 MFCCs, `Family`, `Genus`, `Species`, `RecordID`) | multi-label targets `Family`, `Genus`, `Species`; group column `RecordID` (60 recordings) |
| `abalone_uci.csv` | [UCI 1](https://archive.ics.uci.edu/dataset/1/abalone) | `abalone.data` + header from the variable table | 4,177 × 9 | regression target `Rings`; OpenML data 42726, AMLB task 359944 |
| `bike_sharing_hourly_uci.csv` | [UCI 275](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) | `hour.csv` from the archive (not `day.csv`) | about 17,379 × 17 (the UCI page says 17,389; record the actual count) | regression target `cnt` (count); time column `dteday`/`hr`; leakage columns `casual`, `registered` (sum to `cnt`), kept as published |
| `energy_efficiency_uci.csv` | [UCI 242](https://archive.ics.uci.edu/dataset/242/energy+efficiency) | `ENB2012_data.xlsx` → CSV | 768 × 10 (`X1`–`X8`, `Y1`, `Y2`) | multi-output regression targets `Y1` (heating load), `Y2` (cooling load); variable descriptions in the manifest |
| `seeds_uci.csv` | [UCI 236](https://archive.ics.uci.edu/dataset/236/seeds) | `seeds_dataset.txt` (whitespace-separated, no header; some rows have irregular tabs) + header `area, perimeter, compactness, kernel_length, kernel_width, asymmetry_coefficient, groove_length, variety` | 210 × 8 | clustering; `variety` (1–3) is evaluation-only, hidden from the agent during clustering |
| `online_retail_uci.csv` | [UCI 352](https://archive.ics.uci.edu/dataset/352/online+retail) | `Online Retail.xlsx` → CSV; `InvoiceNo`, `StockCode`, `CustomerID` as text; `InvoiceDate` as ISO 8601 | 541,909 × 8 | clustering (customer segmentation), no labels; transactional (customer features must be built); cancellations have `InvoiceNo` starting with `C` |
| `optical_digits_uci.csv` | [UCI 80](https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits) | `optdigits.tra` (3,823) followed by `optdigits.tes` (1,797); header `pixel_1`…`pixel_64`, `digit`; do **not** add a column for the original split | 5,620 × 65 | representation learning (autoencoder or embedding); `digit` is evaluation-only |

Held-out (`benchmarks/heldout/`; counts and hashes only):

| File | Source | How | Expected | Notes for the manifest |
|---|---|---|---|---|
| `bank_marketing_uci.csv` | [UCI 222](https://archive.ics.uci.edu/dataset/222/bank+marketing) | `bank-full.csv` from the nested `bank.zip` (`;` → `,`; keep `unknown` values as text; not `ucimlrepo`, which may turn them into missing values) | 45,211 × 17 | binary target `y`; OpenML data 1461 (its columns are anonymised; the UCI names are kept here), AMLB task 359982 |
| `steel_plates_faults_uci.csv` | [UCI 198](https://archive.ics.uci.edu/dataset/198/steel+plates+faults) | `Faults.NNA` + names from `Faults27x7_var` (or the variable table) | 1,941 × 34 (27 features + 7 fault indicators) | multiclass target spread over 7 indicator columns (`Pastry` … `Other_Faults`), kept as published; check only that each row has exactly one indicator set, and report the number of violating rows; OpenML data 40982, AMLB task 168784 |
| `wine_quality_uci.csv` | [UCI 186](https://archive.ics.uci.edu/dataset/186/wine+quality) | `winequality-red.csv` (1,599) followed by `winequality-white.csv` (4,898), `;` → `,`, plus a `color` column (`red`/`white`) before `quality` | 6,497 × 13 | regression target `quality`; OpenML data 287 (AMLB task 359935) has the same rows without `color` |
| `wholesale_customers_uci.csv` | [UCI 292](https://archive.ics.uci.edu/dataset/292/wholesale+customers) | `Wholesale customers data.csv` | 440 × 8 | clustering; `Channel`, `Region` evaluation-only |

If a count differs from "Expected", keep the published data, record the actual count and explain the difference in your report. Do not "fix" it.

## `manifest.yaml`

One entry per table, including the six existing ones (breast cancer, heart, adult, dry bean: `development`; lung, GBSG2: `outside_rails`, with the known defect that lung's `event` column is all zeros, use `status`):

```yaml
- id: covertype
  file: datasets/covertype_uci.csv
  role: development            # development | heldout | outside_rails
  problem_type: multiclass     # binary | multiclass | multilabel | regression | multioutput_regression | clustering | representation | survival
  level: complex               # simple | medium | complex
  targets: [Cover_Type]        # empty for clustering
  evaluation_only: []          # columns hidden from the agent, used only to score (clustering, representation)
  group_column: null
  time_columns: []
  known_traps: [size, class imbalance]   # for researchers and scoring scripts; never given to the agent
  rows: 581012
  columns: 55
  bytes: 0
  sha256: ...
  source_url: https://archive.ics.uci.edu/dataset/31/covertype
  uci_id: 31
  openml_data_id: 1596
  amlb_task_id: 7593
  licence: CC BY 4.0           # read from each UCI page; never assume
  citation: ...                # the UCI page's requested citation
  retrieved: 2026-10-15
  route: archive covtype.data + variable table
  conversion: header added from the UCI variable table
  variables: {}                # optional: short descriptions for coded names (e.g. X1–X8)
```

For held-out tables, fill only the descriptive fields you can take from the UCI page plus counts, bytes and hashes; leave `known_traps` empty.

## Documentation

- `benchmarks/README.md`: replace the dataset table with all 18 tables grouped by role (development, held-out, outside the rails), with problem type, level, size, targets, licence and source link. Keep the existing notes (heart `num`, lung `event`) and the 15 October note at the top.
- `benchmarks/heldout/README.md`: the rule (not run, profiled or inspected before the freeze; counts and hashes recorded on retrieval for preregistration) and the four tables.

## Checks before you report

- Every file's rows and columns match the manifest; `sha256sum -c` passes in both folders.
- A second run of `pull_benchmarks.py` reproduces identical hashes.
- The six existing files still match their original lines in `SHA256SUMS.txt`.
- `grep` for any MLCA project folder (`.mlca/`) under `benchmarks/`: there must be none.
- Run `uv run pytest -q tests/unit` to show nothing else broke (offline).

## Report

A table per folder: file, rows × columns, bytes, SHA-256, licence, route; every deviation from "Expected"; files over 50 MB (for the author's decision: Git LFS, compression, or download-only with the pull script); anything unclear on a UCI page. List every changed or new file. State plainly that nothing was committed, pushed or run through MLCA.
