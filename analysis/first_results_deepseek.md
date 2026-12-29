# First results: deepseek-v4.1-flash full MT-Bench run (Phase 5, judge 6 of 7)

Run finished Nov 26 ~14:07 PT. 3,628 calls (1,814 items x 2 orders), 39
pairs unanswered (see below), cost $2.66 total for DeepSeek so far (both
tasks share; MT-Bench forecast was $2.54 for both tasks combined, so this
judge is running about on forecast). Verdicts combined across both orders
per frozen.yaml (a flip between orders counts as a tie). HelpSteer2
finished ~14:13 PT: 1,038 calls, 13 parse failures.

## MT-Bench (1,814 items, human majority label)
- Overall agreement with humans: 66.1% (kappa 0.482)
- Close calls (tie or humans split, n=667): 35.2% (kappa 0.126)
- Easy items (n=1,116): 84.5% (kappa 0.705)
- Boundary gap (easy minus close): 49.3 points
- Without ties: 89.2% (n=1,162)

## HelpSteer2 (1,038 items, pass = helpfulness >= 3)
- Gate agreement: 59.7% (highest of the six judges so far; Sonnet 48.0%,
  Haiku 54.5%, Luna 54.6%)
- Close calls (human score 2 or 3, n=431): 52.2%
- Easy items (n=594): 65.2%
- Boundary gap (easy minus close): 12.9 points
- Weighted kappa 0.405, Spearman 0.427
- 13 parse failures (1.3%); 1,025 of 1,038 items scored.

## Unanswered pairs (39 of 3,628, 1.1%)
- 36 pairs hit a reasoning blowout: the model burns all 8,192 output
  tokens and returns no answer text (finish reason "length"). Spread
  over 29 items (mtb-107 worst, 6 pairs). These rows are cached as
  empty, so a plain retry at temperature 0 would likely repeat them.
- 2 pairs returned empty text for another reason, 1 pair parsed with
  text but no verdict.
- Effect: 23 of 1,814 items have only one order done and are left out
  of the main numbers; 15 of the 682 close-call items are incomplete.
  The gap (49.3 pts) is in line with the other five judges, so the hole
  does not change the headline. Handle in Phase 6 as "no answer" under
  the frozen robustness check (dropping parse failures vs counting them
  wrong).

## Position flips (reported, not headlined)
- DeepSeek changed its verdict when the two answers were swapped on
  8.1% of MT-Bench pairs (144 of 1,783 complete items). Those count as
  ties in the main numbers above, per frozen.yaml.

## What this means so far
Six judges done (gpt-oss-120b, claude-sonnet-5-5, gpt-6.2-sol,
claude-haiku-5-5, gpt-6-luna, deepseek-v4.1-flash). The pattern holds
across all six: the MT-Bench gap runs 47-51 points (DeepSeek 49.3) and
the HelpSteer2 gap 12-15 points. DeepSeek is the strongest so far on
MT-Bench overall (66.1%) and second-strongest on close calls (35.2%,
behind Haiku 36.4%), but its gap is still 49.3 points, so even the best
judge falls off a cliff on close calls. DeepSeek HelpSteer2 is done
(gate 59.7%, gap 12.9 pts, the best gate score of the six so far).
Qwen MT-Bench started in the queue at 14:13 PT, the last judge; Qwen
HelpSteer2 follows, then Phase 5 is done.
