# How to check every number yourself

Everything in the paper can be recomputed for $0, no API keys needed.
Tested Nov 27, 2026 in a clean copy: all analysis outputs came out byte-for-byte identical.

## What is in this repo
- `src/`, `scripts/`: all code (data prep, judge calls, analysis, figures).
- `configs/frozen.yaml`: the close-call rules, locked before any judge ran (commit 71ac588, Nov 26, 2026 01:23 PT).
- `configs/prompts.yaml`, `configs/judges.yaml`: exact judge prompts and models.
- `results/judge_verdicts/<judge>/<task>.jsonl`: every verdict from all 6 judges, one row per item and answer order (run 1 and the repeat run `_r2`). The judges' written reasoning is left out to keep the repo small.
- `results/paid_cost_by_file.json`: what each judge actually cost.
- `analysis/`: every results table and stats output.

## Steps (about 2 minutes)
```
uv sync   # or: python -m venv .venv && .venv/bin/pip install -r requirements.lock
uv run python scripts/download_data.py      # public data, checked against data/raw/SHA256SUMS
uv run python src/prepare_data.py           # builds the items and close-call bands
uv run python scripts/analyze_judge.py --judge claude-sonnet-5-5   # one judge's headline numbers
uv run python scripts/phase6_analysis.py    # main results  -> analysis/phase6_run1.json
uv run python scripts/phase5b_retest.py     # repeat-run check -> analysis/phase5b_retest.json
uv run python scripts/appendix_sensitivity.py
uv run python scripts/appendix_tables.py
uv run python scripts/strictness_analysis.py  # Section 4.1: ties, strictness, AUC
uv run python scripts/make_figures.py       # figures 1-3 + cost table -> paper/figures/
```
Then `git diff analysis/ paper/figures/` should show no changes.

## Rerunning the judges (costs money)
`scripts/run_judges.py` and `scripts/run_batch.py` call the models again with your own keys.
Claude and OpenAI models can no longer be set to fully repeatable answers, so a rerun will be close but not identical; our own repeat run agreed with run 1 87-93% of the time.

## Revision analyses (Nov 30, 2026) — POST HOC and exploratory
These were added after an independent methods review. They are **not** part of the frozen plan
(`configs/frozen.yaml`, freeze commit `71ac588`). The definitions were written and committed first
(`analysis/revision_2026-11/definitions.md`, commit `27a1f82`) before any revision result was computed;
later fixes are logged at the bottom of that file. No API calls, $0. Frozen results are unchanged.

Run (after the download and `src/prepare_data.py` steps above; takes a few minutes, single CPU):
```
uv run python scripts/revision/run_all.py
cd analysis/revision_2026-11 && sha256sum -c SHA256SUMS
```
Outputs in `analysis/revision_2026-11/`:
- `definitions.md` (written before results), `SUMMARY.md` (plain-English findings, negative findings, limitations)
- Task 1, MT-Bench tie decomposition: `task1_mtbench_ties.json`, item level `task1_items.csv`
- Task 2, HelpSteer2 human reliability (leave-one-annotation-out; no annotator IDs in the release): `task2_helpsteer2_humans.json`, `task2_items.csv`, `task2_loao_rows.csv`
- Task 3, judge selection with question/prompt-level splits and the corrected category-reversal test: `task3_selection_rq2.json`, `task3_items.csv`, `task3_rq2_tests.csv` (every cluster-robust test with BH-adjusted p), `task3_selection_reps.csv` (every simulation draw)
- Supplementary appendix tables for manuscript v0.2 (Dec 1, 2026; re-formatting of the Task 1 and Task 2 JSON only, no new analysis), each as CSV + Markdown + LaTeX snippet in `appendix_tables/`:
  - `tableS1_mtbench_tie_groups.*`: human tie groups G1-G5 (1,132 / 296 / 51 / 214 / 121 items), per-judge explicit-tie and order-flip rates, tie-detection precision/recall against all 561 human ties and against the 347 voted ties
  - `tableS2_helpsteer2_loao.*`: held-out human annotation vs each judge, near vs far from the cutoff (agreement, balanced accuracy, false pass, false fail, judge-minus-human differences with CIs)
  - script: `scripts/revision/appendix_tables_v02.py` (run by `run_all.py`)
- `SHA256SUMS`: hashes of the nine result files plus the six appendix-table files
All intervals are 95% cluster bootstraps (10,000 resamples) over MT-Bench questions (80) or HelpSteer2 prompts (519) unless marked otherwise.

### Figure 1, v0.2 re-draw (Dec 1, 2026)
`scripts/revision/make_figure1_v02.py` re-draws Figure 1 from the same bins and values as the original
(`scripts/make_figures.py`, unchanged): one legend entry per judge, the MT-Bench zero-margin bin
relabelled "Tie or even split", bin sizes under each label, colour-blind-safe colours, vector PDF + 300 dpi PNG.
HelpSteer2 distance stays |released score - 2.5| (a disclosed deviation from the frozen plan's annotator-mean
definition). The script asserts every plotted value equals `paper/figures/figure_data.json`.
```
uv run python scripts/revision/make_figure1_v02.py
sha256sum paper/figures/fig1_agreement_vs_distance_v02.pdf paper/figures/fig1_agreement_vs_distance_v02.png paper/figures/fig1_v02_data.json
```
Expected with matplotlib 3.11.2, the version used here (other versions may differ byte-for-byte in the images but not in `fig1_v02_data.json`):
```
c5d38fa8e39c4dcb399f8611b413e62dc46a16945906c61d8898fffe58dabd93  paper/figures/fig1_agreement_vs_distance_v02.pdf
f7472c55d6b501791c6b0041d0c196820d19c36cd93a68cf85bc014ec98575bc  paper/figures/fig1_agreement_vs_distance_v02.png
366b37b93f268512b796e7a6323301791ccf507a51d01f64f358897af6d67eb5  paper/figures/fig1_v02_data.json
```
