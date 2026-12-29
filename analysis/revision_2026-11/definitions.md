# Revision analyses: definitions (written BEFORE any revision result was computed)

Status: **POST HOC.** Everything in this folder was added on Nov 30, 2026, after an
independent methods review. It is not part of the frozen plan (`configs/frozen.yaml`,
freeze commit `71ac588`, 2026-11-26 01:23 PT). Frozen results, configs, the draft
and existing scripts are not touched. No API calls; only data already on disk
(`data/raw`, `data/processed`, judge verdicts via `src/paths.py`).

These definitions were committed before the revision scripts were run. They were
not changed afterwards to make any effect larger or smaller. Any change after
results were seen is logged at the bottom under "Changes after results" with the reason.

## Shared rules

- Judges: the 6 finished judges (gpt-oss-120b, claude-haiku-5-5, claude-sonnet-5-5,
  gpt-6.2-sol, gpt-6-luna, deepseek-v4.1-flash). Qwen excluded (dropped Nov 27).
- Judge outputs: run-1 files (`mtbench.jsonl`, `helpsteer2.jsonl`), deduplicated by
  (item, order), last row wins, parse failures dropped (same as the frozen analyzer).
  MT-Bench items need both orders. Sample sizes are reported per judge.
- Confidence intervals: cluster bootstrap. MT-Bench clusters = `question_id`
  (80 questions, both turns in the same cluster). HelpSteer2 clusters = `prompt_id`
  (519 prompts). 10,000 resamples, percentile 95% intervals, seed 20261130
  (one seeded generator per analysis block, so blocks are independent of run order).
- Multiple testing: Benjamini-Hochberg at FDR 0.05 within each family of tests named below.
- Ties in any argmax (picking a judge) are broken uniformly at random with the seeded generator.

## Task 1: MT-Bench ties

### Human groups (mutually exclusive, cover all 1,814 items)
Votes are pooled per item exactly as in the frozen data prep (A/B and B/A pooled
after sorting model names). Let n = votes, and counts of x, y, tie.

- **G1 unanimous decisive**: every vote names the same winner (all x or all y). (= frozen "easy")
- **G2 unanimous explicit tie**: every vote is "tie" (includes single-vote ties).
- **G3 majority explicit tie**: "tie" has a strict majority (> n/2) but not every vote is tie.
- **G4 no strict majority (induced tie)**: no option has > n/2 votes (e.g. x,y or x,tie). Frozen rule labels these "tie".
- **G5 conflicting, decisive majority**: x or y has a strict majority but not every vote agrees
  (minority voted the other model or tie). Frozen label = the majority winner.

Frozen human label: x / y in G1 and G5, tie in G2, G3, G4. Frozen close call = G2-G5. Easy = G1.
Each group is also split by n = 1, 2, >= 3 votes in a table (G3 and G4 need n >= 2; G5 needs n >= 2).

### Judge verdict categories (from the two orders)
- **consistent x / consistent y**: both orders pick the same model.
- **explicit tie**: both orders say tie.
- **inconsistent**: the two orders differ (includes one order tie and one decisive). The frozen rule maps this to tie.
- "Judge tie (frozen)" = explicit tie OR inconsistent. "Judge tie (explicit only)" = explicit tie.

### Outputs
- Per group x judge: n items, share of each verdict category, frozen agreement with the human label.
- Confusion matrix per group: rows = human frozen label (x / y / tie), columns = the 4 judge categories.
- Tie detection: human tie = frozen human label is tie (G2+G3+G4). Precision, recall, F1 of
  (a) judge tie (frozen) and (b) judge explicit tie only. Secondary human-tie definition fixed in
  advance: explicit-majority human tie only (G2+G3), with G4 excluded from that secondary analysis.
  Cluster CIs for precision, recall, F1.
- Boundary gap (easy agreement minus close-call agreement, frozen definitions) on all items,
  items with >= 2 votes, items with >= 3 votes. Both scoring modes: with ties (frozen main) and
  without ties (drop human-tie items and judge-tie verdicts, frozen S2 rule). n per cell, cluster CIs.

## Task 2: HelpSteer2 human reliability

### Data check
The disagreements file gives each item's individual helpfulness scores as a list. It has
**no annotator IDs**. We match it to the 1,038 validation items on exact (prompt, response)
text and report the match count, duplicate keys, and how often the released label equals the
rounded mean of the list (the released label uses the most-agreeing annotators, so it can differ).

Because there are no annotator IDs, we use **leave-one-annotation-out (LOAO)**, not
leave-one-annotator-out: each listed score is held out in turn. Limitation: the same person
cannot be tracked across items, so we cannot estimate per-annotator bias or ensure that the
"remaining" annotations come from different people than other items' annotations.

### LOAO reference (held-out score never used in its own reference or band)
For item i with scores a_1..a_k (k >= 2) and held-out a_h:
- rest = all other scores; ref_mean = mean(rest).
- ref_score = ref_mean rounded half up (2.5 -> 3). ref_pass = ref_mean >= 2.5 (same thing as ref_score >= 3).
- Reference band from the rest only: **near** = ref_score in {2, 3}; **far** = ref_score in {0, 1, 4}
  (mirrors the frozen close-call band 2-3 at cut 3).
- Reference split (needs >= 2 remaining scores, i.e. k >= 3): **split** = min(rest) < 3 <= max(rest).
- Human gate decision = a_h >= 3. Human correct = (a_h >= 3) == ref_pass.
- Judge evaluated against the *same* LOAO references: judge correct = (judge score >= 3) == ref_pass.
- Weighting: each item counts once. Per item we average over its k held-out rows, then average items.
  (So 5-annotator items do not get more weight.)

### Outputs
- Human LOAO and judge gate agreement, near vs far, gap, with prompt-cluster CIs. Also the judge-minus-human
  difference near and far, with CIs.
- Balanced accuracy (mean of true-pass rate and true-fail rate), false-pass rate
  (share of reference-fail cases the rater passes) and false-fail rate (share of reference-pass cases
  the rater fails), near and far, for humans and judges.
- Disagreement-based band: judge agreement with the **released** label split by whether the item's
  full annotator list crosses the line (frozen `split_main`: min < 3 <= max) vs all annotators on one
  side; and, LOAO version, using the rest-only split (k >= 3 items).
- AUC with prompt-cluster CIs (10,000 resamples):
  (a) judge score, released label, human 2 vs 3 (reproduces Section 4.1);
  (b) judge score, released label, human 0-1 vs 4; and the difference (b) - (a) with a CI;
  (c) LOAO version: judge score and held-out human score, separating ref_score 3 vs 2, and ref_score 4 vs 0-1;
      and human-minus-judge AUC differences with CIs. In (c), each (item, held-out) row has weight 1/k.

## Task 3: Judge selection (RQ3 rerun) and RQ2 correction

### Split design (cluster-level)
For each repetition: shuffle clusters (MT-Bench questions, HelpSteer2 prompts). Take clusters in
that order into an unlabeled **validation pool** until the pool holds >= 2n items; all other clusters
are the **test set**. n = 100 and n = 200 labels. 5,000 repetitions per dataset and n.
Items used = items every judge scored (intersection), as in the frozen RQ3.

### Target and regret
Target = gate agreement on the **test-set close calls** (frozen RQ3 target). Best judge = highest test close-call
agreement. Regret = best minus picked test close-call agreement, in percentage points.

### Selection rules (all spend the same n labels from the pool)
- **overall**: label a random n pool items; pick the highest overall agreement on them (frozen pick rule).
- **boundary**: the same random n items; pick the highest agreement on the close calls among them
  (if none, fall back to overall).
- **stratified**: label n items from the pool, half close calls and half easy (if the pool has too few
  close calls, take all of them and fill with easy); pick the highest close-call agreement among them.
  Note: this is oracle stratification, since knowing which items are close calls needs human labels.
- **random**: pick a judge uniformly at random (no labels).

### Outputs
Per dataset, n, rule: mean and median regret, 2.5-97.5 percentile range of regret across repetitions,
Monte Carlo standard error of the mean, probability regret <= 1 point, probability of picking the exact best.
Also paired differences in mean regret between rules with percentile intervals across repetitions.

### RQ2 correction
Old definition (frozen `scripts/phase6_analysis.py`): for each judge pair and category, an exact McNemar
test on items where one judge is right; BH across 120 tests; any significant test was reported as a
"category reversal". Problems: (1) a significant difference is not a reversal, because the pair can differ
in the same direction as overall; (2) McNemar treats items as independent, but items under the same
question are correlated (about 22 items per question, 10 questions per category).

New definition:
- d_overall(a, b) and d_c(a, b) = agreement difference (with-ties scoring), overall and in category c.
- Test: cluster-robust paired test by question. Per-item difference e_i = correct_a - correct_b;
  mean d = sum(e)/N; variance = G/(G-1) * sum_g (sum_{i in g}(e_i - d))^2 / N^2; t = d/se on G-1 df.
  Plus a question-cluster bootstrap 95% CI for d.
- **Sign reversal** (descriptive): sign(d_c) opposite to sign(d_overall), both nonzero.
- **Significant reversal**: overall difference significant (BH across the 15 pairs) AND category difference
  of opposite sign and significant (BH across the 120 pair x category tests).
- Also reported: count of significant category differences in the same direction as overall, and the old
  McNemar count for comparison.
- Kendall tau between overall and close-call rankings with a question-cluster bootstrap interval.

## Changes after results
All were code fixes or extra reporting. None changed a group, band, rule or target definition above.
1. Task 2: cast annotator scores to plain int before writing JSON (crash fix, no effect on numbers).
2. Task 1: confusion matrix was built from two pandas Series with mismatched indexes, so counts were
   misaligned. Fixed to use arrays, with an assert that each matrix sums to its group size. Agreement
   and tie numbers were computed from arrays and were not affected.
3. Task 3 (RQ2): the per-category bootstrap CI first used weights over all 80 questions, so some
   resamples drew no question from the category (empty, dropped). Fixed to resample each category's
   own 10 questions. Only the CIs in task3_rq2_tests.csv changed; the tests (cluster-robust t) did not.
4. Task 1: added agreement by vote count (1 / 2 / >=3) inside each group. The definitions above
   promised a per-group vote-count table; this adds agreement to that table. Added after seeing that
   the no-tie gap differs between all items and >=3-vote items, to show why. Labeled as such in SUMMARY.md.
