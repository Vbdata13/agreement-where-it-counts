# Phase 6 analysis, run-1 data (6 finished judges; Qwen excluded)

Note: this is an early analysis note. The category-reversal claim below was
later withdrawn in the paper (0 of 120 with a cluster-aware test); see README.

Script: `scripts/phase6_analysis.py` (10,000 cluster bootstraps, 5,000
simulation reps, seed 7). Full numbers: `analysis/phase6_run1.json`.
Phase 5b test-retest: `analysis/phase5b_retest.json`.

## RQ1: the boundary gap is large and real
MT-Bench gap (easy minus close agreement, points, 95% CI from resampling
whole questions):

| judge | gap | 95% CI | close | easy |
|---|---|---|---|---|
| gpt-oss-120b | 48.5 | [42.9, 53.9] | 34.2% | 82.7% |
| claude-haiku-5-5 | 47.1 | [41.2, 52.7] | 36.4% | 83.5% |
| claude-sonnet-5-5 | 50.1 | [45.2, 55.0] | 35.6% | 85.7% |
| gpt-6.2-sol | 50.8 | [45.9, 55.6] | 29.9% | 80.7% |
| gpt-6-luna | 47.8 | [42.7, 52.8] | 31.8% | 79.6% |
| deepseek-v4.1-flash | 49.3 | [44.3, 54.3] | 35.2% | 84.5% |

HelpSteer2 gate gaps are smaller but every CI is clear of zero:
12.5 to 15.3 pts (CIs roughly [6, 22]).

Honest nuance: the MT-Bench gap is mostly a tie gap. Dropping all
human-tie items and judge-tie verdicts, the gap on the remaining
split-vote items is only 4.9 to 9.2 pts (close 76-85% vs easy 85-90%,
n=105-113 close items per judge). Judges rarely call a tie where
humans did (and humans called a tie on 561 of 1,814 items), so most of
the 47-51 pt headline gap is tie handling, not picking the wrong side.
The paper must say this plainly: the headline number counts ties, and
the non-tie gap is small. HelpSteer2 has no ties, so its 12.5-15.3 pt gap
(12-15 in the paper abstract) is the cleaner check, and it holds.

## RQ2: category reversals exist, no Simpson's paradox
- 120 McNemar tests (15 judge pairs x 8 MT-Bench categories); 7 stay
  significant after Benjamini-Hochberg at 5%: Sonnet beats Sol on
  roleplay and Luna on humanities and roleplay; Haiku beats Sol on math;
  gpt-oss beats Luna on humanities; DeepSeek beats Sol on stem and Luna
  on humanities. No pair flips in more than one direction.
- No Simpson case: the overall winner (Sonnet) also wins the most
  categories (5 of 8); the two last-place judges (Sol, Luna) win none.
- Rank stability: Kendall tau 0.733 between the overall ranking and the
  close-call ranking. Only the bottom two swap (Luna/Sol); the top four
  keep their order.

## RQ3: picking by the headline number is often the wrong pick
Validation set of 100 items, pick the judge with the best headline
agreement, score it on held-out close calls:
- MT-Bench: wrong pick 73% of the time (78% at n=200); costs about
  11 extra wrong calls per 1,000 gate decisions (median).
- HelpSteer2: wrong pick only 3.3% (n=100) / 0.3% (n=200), because
  gpt-oss is clearly best on the gate there (67.3% vs 48-60% for the rest).
  The wrong-pick problem bites when judges are bunched, which is the
  normal case on MT-Bench.

## Addition B1: stratified validation (oversample close calls)
Same label budget (100 or 200 items), half close calls, pick by the
close-call agreement measured on the validation set:
- MT-Bench: wrong pick 66% (n=100) / 64% (n=200) vs 74% / 77% random.
  A real improvement, but the pick is still usually wrong: the judges
  are that close together.
- HelpSteer2: stratified is WORSE for the pick (15% vs 3% at n=100),
  because picking by noisy close-call scores throws away the clear
  overall signal (gpt-oss dominates). Stratify when judges are bunched,
  not when one judge is clearly best.
- The reweighted overall number stays unbiased and precise (median
  absolute error 0.02-0.03), and the close-call accuracy estimate is
  only slightly more precise (median error 0.059 vs 0.060 at n=100):
  50 close items instead of ~38 is a small gain. The honest claim is
  "better pick when bunched", not "far more precise".

## Addition B2: triage rule (send flagged items to humans)
Signals the system sees at run time:
- MT-Bench: any judge flips on position order, or at least a third of
  the six judges disagree with the majority verdict. Flags 30.5% of
  items, catches 46% of true close calls, 57% precision.
- HelpSteer2: any judge scores 2 or 3 (next to the cutoff) flags 82%
  of items (too broad to be useful alone); gate disagreement (a third
  or more of judges on the other side) flags 19%, catches 22% of true
  close calls.
- Curve (best overall judge, Sonnet, MT-Bench): no triage, 328 wrong
  calls per 1,000. Send the 32% where judges disagree most to humans:
  168 wrong per 1,000 left. Send 21%: 224 left. Send 10%: 277 left.

## Phase 5b test-retest (run 2 vs run 1, same subset)
Subset: 300 MT-Bench items (150 close / 150 easy) + 200 HelpSteer2
(100 / 100), seed 11. All 6 judges done (DeepSeek + gpt-oss finished
Nov 26 ~17:10 PT; unit `phase5b-live` exited clean, "phase5b live done").

| judge | MTB per-order agree | MTB combined agree | MTB run-2 gap (run-1 subset gap) | HS2 gate agree | HS2 run-2 gap (run-1 subset gap) |
|---|---|---|---|---|---|
| Haiku | 91.5% | 88.7% | 38.0 (41.3) | 94.5% | 26.0 (25.0) |
| Sonnet | 94.7% | 93.3% | 48.0 (42.7) | 97.0% | 21.7 (23.7) |
| Sol | 94.3% | 93.3% | 40.0 (42.0) | 94.5% | 23.0 (26.0) |
| Luna | 90.7% | 86.7% | 40.7 (38.0) | 92.5% | 27.0 (30.0) |
| DeepSeek | 92.7% | 90.3% | 47.0 (46.0) | 93.4% | 24.9 (21.9) |
| gpt-oss | 92.8% | 89.0% | 43.3 (44.0) | 91.5% | 28.0 (25.0) |

DeepSeek combined n=290 (10 subset items lost to parse failures /
reasoning blowouts); gpt-oss n=300. Run-1 subset gaps for the two late
judges computed this run from run-1 rows on the same subset items
(DeepSeek MTB n=293, HS2 n=197).

The gap survives in run 2 for every judge on both tasks. Judges are
less consistent with themselves on close calls than on easy items
(Haiku 85.3% vs 92.0% combined; Sol 91.3% vs 95.3%; Luna 85.3% vs
88.0%; DeepSeek 85.6% vs 95.1%; gpt-oss 85.3% vs 92.7%; Sonnet is the
exception at 93.3% on both). Luna's exact HS2 scores move most between
runs (75.5% exact agreement vs 75.6-88% for the others), though its
gate verdicts are stable (92.5%). DeepSeek's exact HS2 scores are
similarly jumpy (75.6% exact, 93.4% gate).

## Caveats for the draft
- 6 judges only; Qwen is paused (see progress.md Blockers). The
  "7 judges" framing waits on Vignesh's call.
- DeepSeek MT-Bench has 39 unanswered pairs (1.1%, reasoning blowouts);
  RQ2/RQ3 use the 1,783 items complete for all six judges.
- Run-2 subset gaps are on 150 close / 100 close items, so they are
  noisier than the full-set gaps; the comparison that matters is
  run-1-subset vs run-2-subset, shown above.
