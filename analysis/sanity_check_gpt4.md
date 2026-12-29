# Phase 3 sanity check: GPT-4 (2023) vs human agreement on MT-Bench

- GPT-4 pairs matched to human units: 1814 (586 of 2400 GPT-4 pairs had no human votes and were excluded)

Vote level (the paper's exact method, Table 5):
- GPT-4 vs human, with ties: 66.2% (n=3355), published ~66.2% -> PASS
- GPT-4 vs human, without ties: 85.6% (n=2129), published ~85.6% -> PASS
- Human vs human, with ties: 65.5% whole file (n=2368 vote pairs); turn 1 64.1%, turn 2 67.0%, published turn 1 ~63% -> PASS
- Human vs human, without ties: 82.7% whole file (n=1550 vote pairs); turn 1 82.0%, turn 2 83.4%, published turn 1 ~81% -> PASS

Unit level (our paper's method: majority human label):
- GPT-4 vs human, with ties: 66.9% (n=1814)
- GPT-4 vs human, without ties: 88.5% (n=1070)
  (runs above the paper's vote-level numbers because a majority label is less noisy than a single vote; expected, not an error)
- Close calls: GPT-4 agrees 49.7% (n=682)
- Easy items: GPT-4 agrees 77.3% (n=1132)
- Boundary gap (easy minus close): 27.6%

Verdict: PASS - vote-level numbers reproduce the published Table 5 figures; the bands and tie handling are right and the harness can proceed to the pilot.
