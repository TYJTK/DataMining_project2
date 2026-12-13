# PantryAware: Pantry-Aware Recipe Recommendation

STAT4073 Data Mining — Project 2, Group 13

## 1. Project overview

This project studies how personalized recipe recommendation can balance ranking relevance with ingredient availability. It combines Food.com user–recipe interaction data, ingredient association rules, graph-based recommendation and pantry-aware ranking. Warm-start and cold-start experiments compare baseline and advanced models. A three-recipe meal-set experiment examines whether joint selection can reduce the number of distinct missing ingredients. An independent K-means analysis explores ingredient preference patterns using training-period data only.

## 2. Data and environment

The original dataset is [Food.com Recipes and User Interactions](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions). The supplied `archive.zip` is the exact input used by the project; its identity and required CSV members are recorded in `docs/raw_data_identity.json`. Keep it compressed. The main pipeline reads `RAW_recipes.csv` and `RAW_interactions.csv` directly from the ZIP.

The data are split chronologically: training before 2017, validation in 2017 and testing in 2018. Ratings of at least 4 are treated as positive interactions. The package includes cleaned data, saved model weights and experiment results. Three large cleaned CSV tables are stored as lossless XZ files and restored by `prepare_submission.py` with SHA-256 verification.

The reference environment is Python 3.13.5 on Linux with CPU PyTorch. A virtual environment is recommended. Install the dependencies from the project root:

```bash
python -m pip install -r requirements-pinned.txt
python prepare_submission.py
```

On macOS/Linux, use `python3` if `python` is unavailable. The pinned PyTorch CPU wheel is platform-specific; if it is unavailable for your operating system, consult the PyTorch installation instructions and install a compatible CPU build. A different dependency environment may affect exact numerical reproduction and cannot be used to resume an existing run without passing the runtime checks.

## 3. Directory structure

| Path | Contents |
| --- | --- |
| `src/` | Data cleaning, FP-Growth, graph ranking, model training, warm/cold evaluation, meal-set planning, statistical analysis and quality checks |
| `data/processed/` | Cleaned recipe and interaction data, chronological splits and synthetic pantries |
| `results/` | Saved metrics, per-user results, association rules, model weights and experiment records |
| `extensions/` | Independent exploratory K-means experiment |
| `visualizations/` | Figure suites, plotting scripts, chart inputs and figure catalog |
| `notebooks/` | Data-quality and experiment-result analysis notebooks |
| `tests/`, `validation_tests/` | Research regression and package validation tests |
| `tools/` | Raw-data verification, consistency checks and resume-integrity tools |
| `docs/` | Experiment runbook, experiment index, data identity and source references |
| `verification/` | Preserved reproduction evidence and package acceptance records |
| `data_collection/` | Optional pantry-data collection templates and evaluation script |

Main entry points: `reproduce_full_staged.py` runs the complete experiment; `run_pipeline.py` provides the original pipeline interface; `generate_figures.py` regenerates plots. The report and presentation are submitted separately.

## 4. Run the complete experiment

Extract the code ZIP and place the original data archive either inside the extracted project folder or alongside it:

```text
Group13_Project/
├── archive.zip
└── PantryAware_Project2/
    ├── RUN_FULL_WINDOWS.bat
    ├── RUN_FULL_MAC_LINUX.sh
    ├── reproduce_full_staged.py
    ├── src/
    ├── data/
    └── results/
```

All commands below are run from `PantryAware_Project2/`. They assume the raw archive is in the parent directory; replace `../archive.zip` with `archive.zip` if it is inside the project.

**Windows (Command Prompt)**

```bat
RUN_FULL_WINDOWS.bat --dry-run
RUN_FULL_WINDOWS.bat
```

The batch file can also be double-clicked for the complete run.

**macOS/Linux**

```bash
sh RUN_FULL_MAC_LINUX.sh --dry-run
sh RUN_FULL_MAC_LINUX.sh
```

The launchers locate the raw archive, install dependencies, restore the cleaned CSV tables, run tests and validate the release before starting the 16-stage experiment. The dry-run option lists the stages without training. Set `PANTRY_SKIP_INSTALL=1` only if the required packages are already installed. `PANTRY_PYTHON` can select another Python executable, and `PANTRY_OUTPUT` can select a separate output directory.

For manual execution after environment setup:

```bash
python tools/verify_raw_data.py ../archive.zip --require-exact
python verify_release.py --raw ../archive.zip
python reproduce_full_staged.py --zip ../archive.zip --output new_full_run --dry-run
python reproduce_full_staged.py --zip ../archive.zip --output new_full_run
```

The default output directory is `new_full_run/`; the submitted results and weights are not overwritten. If a run is interrupted, use the same launcher again, or run:

```bash
python reproduce_full_staged.py --zip ../archive.zip --output new_full_run --resume
```

Resume checks the original data, code, environment and completed output hashes. If these have changed, start a fresh output directory rather than bypassing the checks. The stage ledger is `new_full_run/results/STAGED_FULL_RUN_STATUS.json`. Detailed stage commands and parameters are in `docs/EXPERIMENT_RUNBOOK.md`.

## 5. Methods and evaluation

| Module | Main source files |
| --- | --- |
| Data preprocessing and temporal splitting | `src/clean_data.py`, `src/quality_audit.py` |
| FP-Growth association rules | `src/fp_growth.py` |
| Popularity, PageRank and ingredient Jaccard baselines | `src/evaluate.py`, `src/extended_eval.py` |
| LightGCN | `src/train_lightgcn.py` |
| Cold-start evaluation and inductive BPR | `src/evaluate_cold_start.py`, `src/inductive_cold_bpr.py` |
| Joint three-recipe meal-set planning | `src/meal_set.py` |
| Candidate integrity and cold-user eligibility | `src/audit_holdout_candidates.py`, `src/audit_cold_population.py` |
| Seed robustness and uncertainty analysis | `src/model_seed_robustness.py`, `src/model_seed_memory_safe.py`, `src/analyze_results.py` |
| Exploratory ingredient-preference clustering | `extensions/exploratory_clustering.py` |

The recommendation experiments evaluate NDCG@10, Hit@10, pantry coverage and missing ingredient types. The meal-set analysis measures the union of missing ingredient types across three recipes. The main cold-start comparison uses 93 users; the 92-user legacy comparison is kept separately. Sampled unlabeled recipes are not necessarily disliked recipes.

The supplementary K-means experiment uses 17 features derived from pre-2017 positive training interactions. It is independent of the main recommendation models.

## 6. Use the saved results and regenerate figures

No full model retraining is required to inspect the submitted experiment tables or regenerate plots from the packaged results.

```bash
python -m pip install -r requirements-figures.txt
python prepare_submission.py
python generate_figures.py --suite all
```

The supported suites are `core`, `yellow_green`, `vivid`, `legacy` and `supplementary`. Use, for example, `python generate_figures.py --suite core` to render only the main figures. New figures are written to `generated_figures/` by default. The figure catalog (`visualizations/figure_catalog.csv`) records the associated generators and data sources.

To rerun the independent clustering experiment:

```bash
python -m pip install -r requirements-supplementary.txt
python prepare_submission.py
python extensions/exploratory_clustering.py --data data/processed --out new_clustering
```

For notebooks, install `requirements-notebooks.txt` and use the notebooks in the extracted project. For the optional Vivid input rebuild, the original archive must also include `PP_recipes.csv` and `PP_users.csv`:

```bash
python tools/verify_raw_data.py ../archive.zip --vivid
python visualizations/vivid/prepare_data.py --raw ../archive.zip --out new_vivid_inputs
```

## 7. Verify the submission

Before changing any packaged files, verify the original code ZIP (replace the example name with the actual ZIP filename):

```bash
python verify_package.py ../Group13_Project_coding_Final.zip
```

This checks ZIP member integrity and the per-file SHA-256 inventory. To check the extracted project and run its current regression tests, after installing the pinned dependencies:

```bash
python verify_submission.py
python -m pytest -q tests validation_tests
python verify_final.py
```

To additionally verify the supplied original archive:

```bash
python verify_final.py --raw ../archive.zip
```

The complete release check (`verify_release.py --raw ../archive.zip`) also repeats the raw-data quality audit. These verification commands do not constitute a fresh full model training run.

## 8. Research scope and references

The submitted results preserve the previous full-budget research evidence and the current supplementary clustering results. New runs may show small floating-point differences across platforms. Synthetic pantries and ingredient-feasibility metrics are proxies; they do not establish actual food-waste reduction, nutrition outcomes or real household behavior.

For detailed experimental settings, see `docs/EXPERIMENT_RUNBOOK.md` and `docs/experiment_index.csv`. Method and library attribution is listed in `docs/source_code_references.csv`; original dataset provenance is in `docs/raw_data_identity.json`. The team roster and reported contributions are in `TEAM_IDENTITY_AND_CONTRIBUTIONS.md`.
