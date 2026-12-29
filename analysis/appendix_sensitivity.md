# Appendix sensitivity checks (run-1 data, 6 judges)

Source: `scripts/appendix_sensitivity.py`, output
`analysis/appendix_sensitivity.json`. All three checks were listed in
`configs/frozen.yaml` under "robustness" before any judge ran. All gaps are
easy-minus-close agreement in percentage points, with cluster bootstrap 95%
CIs (same method as Phase 6). Main-analysis gaps for comparison are in
`analysis/phase6_run1.json`.

## 1. Second HelpSteer2 cutoff (>= 2)

Main gate is pass = helpfulness >= 3, close calls = human score 2 or 3.
Backup gate: pass = score >= 2, close calls = human score 1 or 2 (n = 216).

| Judge | Main gate (>= 3) gap | Backup gate (>= 2) gap | Backup close / easy |
|---|---|---|---|
| gpt-oss-120b | 14.6 [8.9, 20.4] | 13.3 [6.7, 19.7] | 71.3% / 84.5% |
| claude-haiku-5-5 | 13.1 [6.9, 19.3] | 18.0 [11.0, 24.9] | 65.7% / 83.7% |
| claude-sonnet-5-5 | 12.5 [6.1, 18.7] | 11.0 [3.9, 18.0] | 63.9% / 74.9% |
| gpt-6.2-sol | 15.3 [9.1, 21.5] | 10.6 [3.8, 17.8] | 69.9% / 80.5% |
| gpt-6-luna | 14.1 [7.8, 20.4] | 9.1 [2.4, 15.8] | 69.0% / 78.1% |
| deepseek-v4.1-flash | 12.9 [6.7, 19.1] | 10.9 [3.9, 17.9] | 64.7% / 75.6% |

Takeaway: the HelpSteer2 gap survives the backup cutoff for all six judges
(9-18 pts, every CI clear of zero). The gap is not an artifact of where the
line is drawn.

## 2. Parse failures counted wrong (instead of dropped)

Main analysis drops parse failures. Here they count as wrong: an MT-Bench
item counts wrong if either order failed to parse; a HelpSteer2 failed row
counts as a wrong gate call.

| Judge | MT-Bench gap, dropped | MT-Bench gap, counted wrong | Items affected |
|---|---|---|---|
| gpt-oss-120b | 48.5 | 48.5 | 0 |
| claude-haiku-5-5 | 47.1 | 47.1 | 0 |
| claude-sonnet-5-5 | 50.1 | 50.1 | 0 |
| gpt-6.2-sol | 50.8 | 50.8 | 0 |
| gpt-6-luna | 47.8 | 47.8 | 0 |
| deepseek-v4.1-flash | 49.3 | 48.8 | 31 (39 failed pairs over 31 items) |

| Judge | HS2 gap, dropped | HS2 gap, counted wrong | Rows affected |
|---|---|---|---|
| gpt-oss-120b | 14.6 | 14.6 | 0 |
| claude-haiku-5-5 | 13.1 | 13.1 | 0 |
| claude-sonnet-5-5 | 12.5 | 12.2 | 5 |
| gpt-6.2-sol | 15.3 | 15.2 | 1 |
| gpt-6-luna | 14.1 | 14.1 | 0 |
| deepseek-v4.1-flash | 12.9 | 12.5 | 13 |

Takeaway: parse failures barely move anything. Five judges had zero
MT-Bench parse failures; DeepSeek is the only judge with any (the reasoning
blowouts), and counting its 31 affected items wrong moves its MT-Bench gap by
0.5 pts and its HS2 gap by 0.4 pts.

## 3. First-order-only MT-Bench

Main analysis runs each pair in both orders and calls a flip a tie. Here each
order is used on its own, verdict as-is. Order 1 is the mirror check.

| Judge | Main (both orders) gap | Order 0 only gap | Order 1 only gap |
|---|---|---|---|
| gpt-oss-120b | 48.5 [42.9, 53.9] | 62.2 [57.3, 67.1] | 62.5 [57.5, 67.3] |
| claude-haiku-5-5 | 47.1 [41.2, 52.7] | 59.1 [54.5, 63.7] | 58.6 [53.6, 63.4] |
| claude-sonnet-5-5 | 50.1 [45.2, 55.0] | 57.9 [53.5, 62.4] | 58.6 [53.9, 63.4] |
| gpt-6.2-sol | 50.8 [45.9, 55.6] | 58.7 [54.2, 63.2] | 57.8 [53.1, 62.4] |
| gpt-6-luna | 47.8 [42.7, 52.8] | 59.5 [55.0, 63.9] | 59.0 [54.3, 63.7] |
| deepseek-v4.1-flash | 49.3 [44.3, 54.3] | 60.3 [55.8, 64.7] | 60.1 [55.0, 65.0] |

Takeaway: the gap gets BIGGER with one order (58-62 pts vs 47-51 pts), and
both orders agree with each other, so it is not an order artifact. Why
bigger: the both-orders rule turns a flip into a tie, and ties agree with
human ties fairly often, which lifts close-call agreement in the main number.
The main number is therefore the conservative one; a team that runs each
pair once, in one order, faces an even wider gap. This is the same point as
the "mostly a tie gap" nuance in Phase 6: without ties the MT-Bench gap is
5-9 pts, and the single-order check shows the flip-to-tie rule is doing real
work in the main number. HelpSteer2, which has no ties in the gate, stays the
cleaner check.

## Bottom line

All three checks leave the headline finding intact: the boundary gap is
47-51 pts on MT-Bench and 12-15 pts on HelpSteer2 in the main analysis, and
no reasonable change to the cutoff, the parse-failure rule, or the order
handling makes it go away. If anything, the single-order check says the
MT-Bench number understates the gap a one-shot team would see.
