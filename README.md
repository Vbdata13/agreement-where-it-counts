# Agreement Where It Counts: LLM Judge Validity at the Decision Boundary

Authors: Vignesh Balaji and Melvin Smith Sam Bruce (equal contribution), Independent Researchers.

Paper: https://arxiv.org/abs/2612.43286 (arXiv:2612.43286, cs.CL primary; cs.AI and cs.CY cross-listed; 11 pages, 1 figure; paper license CC BY 4.0)
Companion paper (Peer Check): https://arxiv.org/abs/2612.35918

## Abstract

LLM judges are often validated using aggregate agreement with human ratings and then used to make preference or pass/fail decisions. We ask whether aggregate agreement characterizes performance near the decision boundary. Across six judges and two public datasets, MT-Bench and HelpSteer2, agreement is consistently lower on close calls defined before judge execution: by 47-51 percentage points on MT-Bench and 12-15 points on HelpSteer2. Much of the MT-Bench gap reflects tie handling. Explicit judge ties have 83-93% precision but only 9-14% recall against aggregated human tie labels. Among items with at least three human votes, the agreement gap remains 12-18 points when both human and judge ties are excluded. On HelpSteer2, judges assign lower scores than humans, yet a gap of 11-17 points remains after held-out threshold calibration. AUC is 0.58-0.62 for adjacent human scores 2 versus 3, compared with 0.83-0.87 for clear cases. These findings show that aggregate agreement should be accompanied by boundary-specific diagnostics and error analysis when validating LLM judges for preference or pass/fail decisions.

An observation paper. We measure how well six LLM judges agree with humans, and we look closely at the
**close calls**: the items near a pass/fail line, where a judge's verdict actually decides something.
We do not propose a new method.

Data: MT-Bench human judgments (pairwise, 1,814 items) and HelpSteer2 (0-4 helpfulness scores,
1,038 items, pass = score 3+). Judges: gpt-oss-120b, Claude Haiku 5.5, Claude Sonnet 5.5,
gpt-6.2-sol, gpt-6-luna, DeepSeek v4.1-flash. Every number below can be recomputed for $0 from
this repo (see `REPRODUCE.md`).

## Research questions and main findings

**RQ1. Do judges hold up on close calls?** No. A judge's overall agreement with humans mostly
reflects the easy items.
- MT-Bench: judges agree with humans on 29.9-36.4% of close calls vs 79.6-85.7% of easy items,
  a gap of 47.1-50.8 points (all six 95% CIs clear of zero). Most of this gap is about ties (RQ2).
- MT-Bench with ties removed: the gap is 4.9-9.2 points on all items (CIs for only 2 of 6 judges
  clear zero), 10.7-15.5 points on items with 2+ human votes, and 12.3-18.1 points on items with
  3+ votes (all six CIs clear zero). The close items are the same ~105-113 items in each cut; the
  gap grows because the easy side gets more reliable with more votes. The 3+ vote cut rests on
  70-72 questions.
- HelpSteer2 (no ties): the gap is 12.5-15.3 points.

**RQ2. Do judges avoid ties?** Yes. Humans call a tie on 30.9% of MT-Bench items (561 of 1,814);
judges say "tie" outright on only 4.3-6.8% of calls.
- Human ties are of two kinds: ties humans voted for (296 unanimous + 51 majority = 347) and ties
  created by the scoring rule when votes split evenly (214).
- Judge "ties" are of two kinds too: an explicit tie verdict, or an answer that flips when the two
  responses swap places (order inconsistency). Most judge ties are the second kind.
- When a judge explicitly says tie it is usually right, but it misses most human ties: precision
  83.0-93.1%, recall 9.1-13.9% against all 561 human ties (81.2-92.3% and 13.3-19.9% against the
  347 voted ties).
- This is observed behavior. That it comes from how models are trained is a guess we do not test.

**RQ3. Are judges stricter graders, and does fixing the pass line help?** Judges are stricter, but
moving the line does not close the gap.
- On HelpSteer2 every judge scores below humans on average (shift -0.43 to -1.12 points).
- The errors go one way: far from the line, judges pass only 1-9% of clearly bad answers but fail
  29-64% of clearly good ones.
- Setting each judge's pass line on held-out data raises chance-corrected agreement, but the
  close-call gap stays 11.2-17.3 points.
- Telling a 2 from a 3 is hard: AUC 0.579-0.618 (0.5 is a coin flip) vs 0.832-0.867 for telling
  clearly bad (0-1) from clearly good (4).

**In the appendix only:**
- *Human reliability on HelpSteer2* (leave-one-annotation-out; the release has no annotator IDs):
  one held-out human also agrees less near the line (63.9%) than far from it (89.2%). Near the line,
  judges' balanced accuracy is within -5.7 to +1.8 points of the held-out human (CIs include zero
  for 5 of 6 judges; not proof the two are the same). Far from the line, judges are 8.2-21.9 points
  worse, with all CIs below zero.
- *Category reversals*: with a test that accounts for items sharing a question, 0 of 120 judge-pair
  category differences are significant, so we make no reversal claim. (An earlier version reported
  7 of 120 using a test that treated items as independent; that claim is withdrawn.)
- *Judge selection*: choosing a judge by overall agreement was not worse than choosing by
  close-call agreement, stratified, or random selection in our simulations (mean regret 1.45 vs
  1.92 / 1.85 / 2.80 points on MT-Bench at 100 labels).
- Repeat-run stability, sensitivity checks, per-category tables, cost.

## Pre-registered vs post hoc
- The close-call rules were frozen in `configs/frozen.yaml` before any judge run.
  Logged deviation: temperature 0 cannot be set on current Anthropic/OpenAI models, so those judges
  ran at vendor-default sampling.
- Section 4.1 strictness/AUC analyses and everything under `analysis/revision_2026-11/` were added
  later and are **post hoc and exploratory**. Their definitions were written down before their
  results were computed (`analysis/revision_2026-11/definitions.md`).

## Layout
- `configs/`        frozen close-call rules, judges, prompts, prices
- `src/agreement_where_it_counts/` Inspect tasks; `src/`, `scripts/` data prep, judge client, analysis
- `scripts/revision/` post hoc revision analyses, v0.2 Figure 1 and appendix tables S1/S2
- `results/judge_verdicts/` every judge verdict (per item and answer order; reasoning text left out)
- `analysis/`       main results (`phase6_run1.json`, `appendix_*.json`, `strictness.json`)
- `analysis/revision_2026-11/` post hoc results; start with `SUMMARY.md`; tables in `appendix_tables/`
- `paper/figures/`  figure data (JSON/CSV; images are in the paper)
- `data/raw/`       not committed; `scripts/download_data.py` fetches the public data and checks hashes

## Data and license
Raw datasets are not redistributed; see `DATA_LICENSES.md`. Code license: see `LICENSE`.
How to cite: `CITATION.cff`.

## Inspect eval

Run any model as the judge with Inspect:

```
uv sync
uv run inspect eval src/agreement_where_it_counts/task.py@agreement_mtbench --model openai/gpt-4o-mini --limit 20
uv run inspect eval src/agreement_where_it_counts/task.py@agreement_helpsteer2 --model openai/gpt-4o-mini --limit 20
```

Every sample is tagged `close_call` / `band` (close vs easy) in its metadata, so agreement can be reported separately for close calls and easy items. Data files are fetched at pinned revisions and hash-checked; raw datasets are not redistributed (see `DATA_LICENSES.md`).

## Analysis index
- Main (frozen-plan) results: `analysis/phase6_run1.json`, `analysis/appendix_*.json`, `analysis/strictness.json` (Section 4.1, exploratory). How to rerun: `REPRODUCE.md`.
- **Revision analyses, Nov 30, 2026 (POST HOC, exploratory):** `analysis/revision_2026-11/`; start with `SUMMARY.md` and `definitions.md`. Code: `scripts/revision/` (entry point `run_all.py`). See the "Revision analyses" section of `REPRODUCE.md`.
- **Manuscript v0.2 supplements (Dec 1, 2026, POST HOC):** appendix tables S1 (MT-Bench tie groups) and S2 (HelpSteer2 human vs judge, leave-one-annotation-out) in `analysis/revision_2026-11/appendix_tables/`; Figure 1 v0.2 re-draw `paper/figures/fig1_agreement_vs_distance_v02.{pdf,png}` (script `scripts/revision/make_figure1_v02.py`).

## Rules
- Public data and public models only.
- No API keys in this repo, ever.
- Band definitions are frozen (and committed) before the first judge run.
