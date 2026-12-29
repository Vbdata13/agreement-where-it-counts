# Revision analyses (Nov 30, 2026): summary

**These are all POST HOC.** They were added after an independent methods review and are not
part of the frozen plan (`configs/frozen.yaml`, freeze commit `71ac588`). The definitions were
written and committed first (`definitions.md`, commit `27a1f82`), before any of these results were run.
Fixes made after seeing results are listed at the bottom of that file. None of them changed a definition.
No API calls were made and nothing was spent. The frozen results, the configs and the manuscript are unchanged.

Rerun everything: `.venv/bin/python scripts/revision/run_all.py` (deterministic seeds; output hashes in `SHA256SUMS`).
Intervals are 95% cluster-bootstrap intervals (10,000 resamples) that resample whole MT-Bench questions
(80) or whole HelpSteer2 prompts (519), unless marked otherwise.

---

## Task 1: MT-Bench ties, taken apart

### Who the "close calls" really are (1,814 items)
| Human group | Items | What it is |
|---|---:|---|
| G1 unanimous winner | 1,132 | everyone picked the same model (the frozen "easy" items) |
| G2 unanimous tie | 296 | everyone said tie. **206 of these are a single vote** |
| G3 majority tie | 51 | most said tie, some picked a model |
| G4 no majority | 214 | votes split (e.g. one x, one y). The frozen rule *calls* these ties. 173 have only 2 votes |
| G5 split, but a clear winner | 121 | most picked one model, a minority disagreed |

So 561 "human ties" = 296 + 51 + 214. Only 347 (G2+G3) are ties that people actually voted for.
The other 214 are ties we created by rule when people disagreed. And 206 of the "explicit" ties
rest on one person's single vote.

### How often judges call a tie, by group
Judges call a tie (both orders say tie, or their two orders disagree) 4.6-7.4% of the time on G1,
29-35% on G2, 18-39% on G3, 11-17% on G4 and 7-13% on G5. Most of those judge "ties" are really
**inconsistent verdicts**: the answer flips when the order is swapped. *Explicit* judge ties
(both orders say tie) are rare: 14-22% of G2 items, 2-4% of G4 items, under 1.3% of G1.

### Tie detection (judge tie vs human tie, frozen definitions)
| Judge | Precision | Recall | F1 (95% CI) | F1, explicit judge ties only |
|---|---:|---:|---|---:|
| gpt-oss-120b | 0.60 | 0.26 | 0.36 (0.30-0.43) | 0.17 |
| claude-haiku-5-5 | 0.67 | 0.28 | 0.39 (0.32-0.46) | 0.19 |
| claude-sonnet-5-5 | 0.71 | 0.26 | 0.38 (0.31-0.46) | 0.24 |
| gpt-6.2-sol | 0.62 | 0.21 | 0.31 (0.25-0.38) | 0.19 |
| gpt-6-luna | 0.63 | 0.24 | 0.35 (0.28-0.41) | 0.17 |
| deepseek-v4.1-flash | 0.66 | 0.26 | 0.37 (0.30-0.44) | 0.22 |

When a judge says tie it is usually right (explicit ties: 83-93% precision), but it catches only a
quarter of human ties (explicit ties alone: 9-14%). Using only the ties people voted for (G2+G3,
dropping G4) moves F1 up a little, to 0.37-0.45.

### The close-call gap on items with more human votes
| Subset | Close / easy items | Gap with ties (pts) | Gap without ties (pts) |
|---|---|---|---|
| All items | 682 / 1,132 | 47-51 | **4.9-9.2** (CIs for 4 of 6 judges include zero) |
| >= 2 votes | 476 / 485 | 50-55 | **10.7-15.5** (all CIs clear of zero) |
| >= 3 votes | 237 / 163 (76 questions) | 39-46 | **12.3-18.1** (all CIs clear of zero) |

Without ties, the close items (about 105-113 per judge) are the same G5 items in every row.
What changes is the easy side. One-vote "easy" items are noisy: judges agree with them only
74-81% of the time, against 90-96% for easy items with 3 or more votes. (This per-vote-count
breakdown was added after seeing the table; see `definitions.md`, change 4.)

**What this means.** The frozen story ("the 47-51 point gap is mostly ties; without ties it is only
5-9 points") holds for the headline number, but the 5-9 points is too low. It is dragged down by
single-vote easy items that are themselves unreliable. When the human answer is more trustworthy
(3+ votes), judges still do about 12-18 points worse on the real split decisions. That gap is real,
but it rests on only about 110 close items and 76 questions.

---

## Task 2: HelpSteer2, how good are humans near the line?

### Data check
- All 1,038 validation items match the disagreements file on exact prompt+response text: 1,038
  matched, 0 duplicates, 0 conflicts. Scores per item: 2 (50 items), 3 (692), 4 (46), 5 (250).
- **There are no annotator IDs.** So this is *leave-one-annotation-out*: each score is held out in
  turn and compared with the mean of the rest. We cannot track a person across items.
- The released label equals the rounded annotator mean on only 82.4% of items (it uses the
  "most-agreeing" annotators). Pass/fail at 3 agrees with "mean >= 2.5" on 95.4% of items.

### Humans vs judges against the same held-out reference (gate at 3)
"Near" = the other annotators' rounded mean is 2 or 3 (1,797 rows, 617 items). "Far" = 0, 1 or 4 (1,813 rows).

| Rater | Near: agreement | Near: balanced acc. | Far: agreement | Far: balanced acc. | Far minus near gap (pts) |
|---|---:|---:|---:|---:|---|
| **One human vs the others** | **63.9%** | 61.8% | **89.2%** | 89.4% | **25.3 (21.0-29.6)** |
| gpt-oss-120b | 61.0% | 63.6% | 75.7% | 81.1% | 14.6 (10.4-18.8) |
| deepseek-v4.1-flash | 53.9% | 61.3% | 64.5% | 76.0% | 10.6 (5.8-15.0) |
| gpt-6.2-sol | 52.0% | 60.2% | 64.2% | 75.7% | 12.1 (7.3-16.7) |
| claude-haiku-5-5 | 51.2% | 60.3% | 58.4% | 72.4% | 7.2 (2.4-11.8) |
| gpt-6-luna | 49.4% | 59.3% | 59.8% | 73.0% | 10.4 (5.5-15.0) |
| claude-sonnet-5-5 | 44.1% | 56.1% | 50.1% | 67.6% | 6.0 (1.0-10.8) |

Judge minus human, near the line: raw agreement -2.9 to -19.8 points, but **balanced accuracy
-5.7 to +1.8 points, and the CI includes zero for 5 of 6 judges** (Sonnet is the exception: -5.7, CI
-9.7 to -1.9). Far from the line: -8.2 to -21.9 points of balanced accuracy, every CI clear of zero.
For every judge, the judge's near/far gap is *smaller* than the human gap (judge-gap minus human-gap
CIs all below zero).

Error types near the line. Humans: false pass 44%, false fail 32%. Judges: false pass 8-29%,
false fail 44-80% (Sonnet 80%). Far from the line, judges almost never pass bad answers (1-9%)
but fail 29-64% of good ones. Humans fail about 11% of good ones.

### Using annotator disagreement instead of the released score
- Released label, items whose annotators cross the line (450) vs all on one side (588): judges are
  10.5-21.6 points worse on the split items (all CIs clear of zero).
- Leave-one-out version (items with 3+ scores): humans drop 23.8 points (19.2-28.6) on split items.
  Judges drop 11.7-15.7 points.

### AUC with CIs (does the score rank better answers higher?)
- Released labels: telling a 2 from a 3 gives AUC 0.579-0.618 (CIs about 0.52-0.67). Telling 0-1
  from 4 gives 0.832-0.868. The difference is 0.24-0.28, all CIs clear of zero. (Same numbers as Section 4.1, now with CIs.)
- Leave-one-out: one held-out human separates "rest says 3" from "rest says 2" with AUC **0.660**.
  Judges score **0.653-0.671**. Human minus judge is -0.01 to +0.01, and every CI includes zero.
  On the clear cases (4 vs 0-1), humans 0.937 vs judges 0.872-0.906. Humans are better for 5 of 6 judges.

**What this means.** The close calls are hard for people too. One annotator agrees with the
others only about 64% of the time near the line, against 89% far from it. That human drop (25 points)
is *bigger* than any judge's drop (6-15 points). Once strictness is set aside (balanced accuracy, AUC),
judges are about as good as a single human near the line. Where they fall behind is the clear cases,
mainly by failing good answers. "Telling a 2 from a 3 is near a coin flip" is true for judges, and nearly
as true for humans (AUC 0.66 vs 0.66 leave-one-out).

---

## Task 3: Picking a judge, and the RQ2 fix

### Judge selection with question-level (MT-Bench) / prompt-level (HelpSteer2) splits
5,000 repetitions. Target = agreement on test-set close calls. Regret = points lost versus the best judge on that test split.

| Dataset, labels | Rule | Mean regret | Median | 2.5-97.5% range | P(within 1 pt of best) |
|---|---|---:|---:|---|---:|
| MT-Bench, 100 | overall | **1.45** | 1.21 | 0-6.2 | **0.40** |
| | boundary | 1.92 | 1.53 | 0-7.1 | 0.36 |
| | stratified | 1.85 | 1.53 | 0-6.7 | 0.36 |
| | random | 2.80 | 1.88 | 0-7.6 | 0.30 |
| MT-Bench, 200 | overall | **1.38** | 1.22 | 0-4.2 | **0.43** |
| | boundary | 1.85 | 1.55 | 0-6.8 | 0.40 |
| | stratified | 1.79 | 1.53 | 0-6.7 | 0.40 |
| | random | 2.92 | 2.11 | 0-7.9 | 0.31 |
| HelpSteer2, 100 | overall | **0.49** | 0 | 0-8.7 | **0.95** |
| | boundary | 2.36 | 0 | 0-13.6 | 0.76 |
| | stratified | 1.93 | 0 | 0-12.9 | 0.80 |
| | random | 9.86 | 10.7 | 0-19.5 | 0.17 |
| HelpSteer2, 200 | overall | **0.03** | 0 | 0-0 | **1.00** |
| | boundary | 1.00 | 0 | 0-11.4 | 0.90 |
| | stratified | 0.72 | 0 | 0-10.6 | 0.93 |
| | random | 9.80 | 10.4 | 0-20.5 | 0.16 |

Monte Carlo standard errors of the means are at most 0.08 points. On MT-Bench, the overall rule picks the
exact best close-call judge only 18-22% of the time, so the frozen high wrong-pick rate (73%) holds up (78-82% here).
But the judges are bunched together: the best close-call judge (Haiku, 36.6%) and the overall
winner (Sonnet, 35.7%) differ by about 1 point. So a "wrong" pick costs about 1.4 points.
On HelpSteer2, one judge (gpt-oss-120b) is best in nearly every split, and the overall rule finds it.

**Negative finding.** Picking by overall agreement with humans does **not** do worse than picking
by close-call agreement or by a close-call-heavy sample. It does slightly *better* on mean regret in all
four settings. Every paired difference's range across repetitions includes zero. Close-call-based
picking is noisier: the boundary rule sees only about 37-75 close items (MT-Bench) or 42-84 (HelpSteer2), and the stratified rule 50-100, while the overall rule uses all n labels, and overall and close-call agreement are strongly linked.

### RQ2 category "reversals", corrected
- **Old definition** (frozen `scripts/phase6_analysis.py`): an exact McNemar test per judge pair and category,
  with BH across 120 tests. Any significant test was called a "category reversal". It found 7 significant tests.
- **What was wrong:** (1) a significant difference is not a reversal, because it can point the same way as the
  overall result; (2) McNemar treats items as independent, but about 22 items share each question, and each category has only 10 questions.
- **New definition:** a cluster-robust paired test by question (9 df within a category), BH-corrected.
  A significant reversal = the overall difference is significant AND the category difference points the other way and is significant.
- **Result:** 19 of 120 pair-category cells point the opposite way to overall (descriptive only).
  **0 are significant reversals.** **0 of 120** category differences are significant at all once questions are
  treated as clusters (the old method found 7). Overall, 9 of 15 judge pairs differ significantly.
  Kendall tau between the overall and close-call rankings is 0.73, with a CI of 0.28 to 1.0.

---

## Negative findings, stated plainly
1. The MT-Bench "non-tie gap is only 5-9 points" understates the gap. With 3+ votes it is 12-18 points.
   But the tie decomposition also shows that 214 of the 561 "ties" were created by our rule and 206 rest on one vote.
2. On HelpSteer2, humans drop *more* near the line than judges do. The judges' close-call gap is not
   evidence that judges uniquely break down at the boundary. Close calls are hard for everyone.
3. Near the line, judges' balanced accuracy is statistically indistinguishable from a single human's for 5 of 6 judges.
4. Picking a judge by overall agreement does not underperform close-call-based or stratified picking.
   The regret from "wrong" picks is about 1.4 points (MT-Bench) and near zero (HelpSteer2).
5. With question-level dependence handled, there are no significant category reversals and no
   significant category differences at all. The 7 "reversals" in the frozen analysis should not be reported as reversals.

## Limitations
- All of this is post hoc and exploratory. The definitions were fixed before running, but they were chosen knowing the frozen results.
- HelpSteer2 has no annotator IDs, so this is leave-one-*annotation*-out. The reference for 2-annotator items is a single score.
  The leave-one-out reference (mean of the rest) differs from the released label on 17.6% of items.
- The MT-Bench >= 3-vote analysis rests on about 110 non-tie close items, 163 easy items and 76 questions.
- Category tests have only 10 questions per category, so they have little power. "No significant reversal" is not proof of none.
- Selection "stratified" is oracle stratification: knowing which items are close needs human labels first.
- Regret is measured against the best judge on the same test split, which is itself estimated from about 260-590 close items.
- One run per judge (run 1). Anthropic and OpenAI judges ran at default sampling (frozen v2 deviation).

## What this changes for the paper (no edits made yet)
- **MT-Bench:** keep saying the 47-51 point headline is mostly ties, but replace "only 5-9 points without ties" with
  the vote-count picture: 5-9 on all items, 11-16 with 2+ votes, 12-18 with 3+ votes. Say that 214 "ties" are rule-made splits and 206 are single votes.
- **HelpSteer2:** add the human ceiling. A single human agrees with the others only 64% near the line (89% far).
  Reframe the gap as "close calls are hard for people too; judges' extra problem is strictness, which is worst on clear good answers."
- **Section 4.1 AUC:** add CIs, and add that a held-out human scores about the same (0.66) on the 2-vs-3 task.
- **RQ3 (wrong pick):** the 73% wrong-pick rate stands, but it should be reported with regret (about 1.4 points). Drop any
  suggestion that overall-based selection is costly or that close-call-based selection does better.
- **RQ2:** remove the "7 of 120 significant category reversals" line, or restate it as "no significant reversals once questions are clustered."

## Files
- Definitions (pre-registered): `definitions.md`
- Scripts: `scripts/revision/` (`run_all.py` is the entry point; `common.py`, `task1_mtbench_ties.py`, `task2_helpsteer2_humans.py`, `task3_selection_rq2.py`)
- Item-level: `task1_items.csv`, `task2_items.csv`, `task2_loao_rows.csv`, `task3_items.csv`, `task3_rq2_tests.csv`, `task3_selection_reps.csv`
- Aggregates: `task1_mtbench_ties.json`, `task2_helpsteer2_humans.json`, `task3_selection_rq2.json`
- Hashes: `SHA256SUMS` (identical across two clean-shell reruns)
