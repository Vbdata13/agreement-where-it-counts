# First results: gpt-6-luna full MT-Bench run (Phase 5, judge 5 of 7)

Run finished Nov 26 ~10:20 PT. 3,628 calls (1,814 items x 2 orders), 0 parse
failures, cost $0.86 total for Luna so far (MT-Bench share; forecast was $1.04
for both tasks). Verdicts combined across both orders per frozen.yaml (a flip
between orders counts as a tie).

Note: this run stalled twice on the same fault. The systemd queue died at
~09:13 PT when its session ended, and the 10:05 relaunch ran without the
egress proxy in its environment, so all live OpenAI calls failed at the TLS
step (SSL WRONG_VERSION_NUMBER) and the runner wrote 406 empty rows. Fix:
relaunch the queue with https_proxy/http_proxy set (no password needed for
the proxy CONNECT). The 406 failed rows then succeeded on retry; no spend
was lost and nothing was paid twice.

## MT-Bench (1,814 items, human majority label)
- Overall agreement with humans: 61.6% (kappa 0.415)
- Close calls (tie or humans split, n=682): 31.8% (kappa 0.093)
- Easy items (n=1,132): 79.6% (kappa 0.613)
- Boundary gap (easy minus close): 47.8 points
- Without ties: 83.8% (n=1,174)

## Position flips (reported, not headlined)
- Luna changed its verdict when the two answers were swapped on 8.4%
  of MT-Bench pairs (152 of 1,814). Those count as ties in the main
  numbers above, per frozen.yaml.

## What this means so far
Five judges done (gpt-oss-120b, claude-sonnet-5-5, gpt-6.2-sol,
claude-haiku-5-5, gpt-6-luna). The pattern holds across all five: the
MT-Bench gap runs 47-51 points and the HelpSteer2 gap 12-15 points.
Luna is the weakest so far on MT-Bench close calls (31.8%) but its gap
(47.8 pts) is in line with the others, so the gap is not driven by one
strong or weak judge. HelpSteer2 for Luna is running next in the queue,
then DeepSeek and Qwen.
