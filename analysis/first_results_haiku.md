# First results: claude-haiku-5-5 full run (Phase 5, judge 4 of 7)

Run finished Nov 26 ~06:30 PT. 4,666 calls (3,628 MT-Bench + 1,038
HelpSteer2), 0 parse failures, cost $1.90 (forecast was $1.98). The
HelpSteer2 run died twice from background-process kills and was relaunched
from cache each time; no spend was lost. Verdicts combined across both
orders per frozen.yaml (a flip between orders counts as a tie).

## MT-Bench (1,814 items, human majority label)
- Overall agreement with humans: 65.8%
- Close calls (tie or humans split, n=682): 36.4%
- Easy items (n=1,132): 83.5%
- Boundary gap (easy minus close): 47.1 points

## HelpSteer2 (1,038 items, main gate: helpfulness >= 3)
- Gate agreement with humans: 54.5%
- Close calls (human score 2 or 3, n=435): 46.9%
- Easy items (n=603): 60.0%
- Boundary gap: 13.1 points
- Weighted kappa 0.329; Spearman 0.394 on the 0-4 scores

## Position flips (reported, not headlined)
- Haiku changed its verdict when the two answers were swapped on 9.1%
  of MT-Bench pairs (165 of 1,814). Those count as ties in the main
  numbers above, per frozen.yaml.

## What this means so far
Four judges done (gpt-oss-120b, claude-sonnet-5-5, gpt-6.2-sol,
claude-haiku-5-5). The pattern holds across all four: the MT-Bench gap
runs 47-51 points and the HelpSteer2 gap 12-15 points. Haiku is the
weakest so far on HelpSteer2 gate agreement (54.5% vs 67.3% for
gpt-oss-120b), but its close-call gap (13.1 pts) is in line with the
others. Remaining judges: Luna, DeepSeek, Qwen.
