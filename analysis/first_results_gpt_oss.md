# First results: gpt-oss-120b full run (Phase 5, judge 1 of 7)

Run finished Nov 26 ~04:00 PT. 4,666 calls, 0 parse failures, cost $0.59
(forecast was $0.57). Verdicts combined across both orders per frozen.yaml
(a flip between orders counts as a tie).

## MT-Bench (1,814 items, human majority label)
- Overall agreement with humans: 64.4%
- Close calls (tie or humans split, n=682): 34.2%
- Easy items (n=1,132): 82.7%
- Boundary gap (easy minus close): 48.5 points

Note: close calls include 561 items where the human label itself is a tie,
so the judge must say "tie" to match; that drags the close-call number down
by design. The same effect showed in the Phase 3 GPT-4 check (49.7% close
vs 77.3% easy). The gap, not the absolute close-call level, is the finding.

## HelpSteer2 (1,038 items, main gate: helpfulness >= 3)
- Gate agreement with humans: 67.3%
- Close calls (human score 2 or 3, n=435): 58.9%
- Easy items (n=603): 73.5%
- Boundary gap: 14.6 points

## Position flips (reported, not headlined)
- gpt-oss-120b changed its verdict when the two answers were swapped on
  10.5% of MT-Bench pairs (190 of 1,814). Those count as ties in the main
  numbers above, per frozen.yaml.

## What this means so far
One judge is not a paper, but the shape matches the paper's bet: agreement
falls hard on the close calls where a pass/fail gate actually decides, on
both datasets. The MT-Bench gap (48.5 pts) is far bigger than the HelpSteer2
gap (14.6 pts), which is worth a line in the draft once the other judges land.
