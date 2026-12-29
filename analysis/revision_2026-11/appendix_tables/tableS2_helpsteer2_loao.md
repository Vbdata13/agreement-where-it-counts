# Table S2. HelpSteer2: one held-out human annotation vs judges, near and far from the cutoff

| Rater | Near: agree % [CI] | Near: bal. acc. % | Near: false pass % | Near: false fail % | Far: agree % [CI] | Far: bal. acc. % | Far: false pass % | Far: false fail % | Far minus near (pts) [CI] | Near: bal. acc. vs human (pts) [CI] | Far: bal. acc. vs human (pts) [CI] |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Held-out human annotation | 63.9 [60.4, 67.4] | 61.8 | 44.4 | 31.9 | 89.2 [87.5, 90.8] | 89.4 | 10.3 | 10.9 | 25.3 [21.0, 29.6] | ref. | ref. |
| gpt-oss-120b | 61.0 [57.5, 64.4] | 63.6 | 28.6 | 44.2 | 75.7 [72.0, 79.1] | 81.1 | 9.1 | 28.7 | 14.6 [10.4, 18.8] | 1.8 [-2.9, 6.3] | -8.2 [-12.2, -4.5] |
| Haiku 5.5 | 51.2 [47.7, 54.8] | 60.3 | 12.1 | 67.3 | 58.4 [54.2, 62.6] | 72.4 | 2.5 | 52.7 | 7.2 [2.4, 11.8] | -1.5 [-5.8, 2.8] | -17.0 [-20.3, -13.7] |
| Sonnet 5.5 | 44.1 [40.8, 47.5] | 56.1 | 7.6 | 80.2 | 50.0 [45.7, 54.4] | 67.6 | 1.2 | 63.7 | 6.0 [1.0, 10.8] | -5.7 [-9.7, -1.9] | -21.9 [-25.0, -18.8] |
| gpt-6.2-sol | 52.0 [48.4, 55.6] | 60.2 | 15.2 | 64.5 | 64.1 [60.0, 68.2] | 75.7 | 3.5 | 45.0 | 12.1 [7.3, 16.7] | -1.6 [-6.0, 2.7] | -13.6 [-17.0, -10.2] |
| gpt-6-luna | 49.4 [46.0, 52.9] | 59.3 | 10.7 | 70.7 | 59.8 [55.6, 63.9] | 73.0 | 3.5 | 50.6 | 10.4 [5.5, 15.0] | -2.5 [-6.7, 1.7] | -16.4 [-19.8, -13.0] |
| DeepSeek v4.1-flash | 53.9 [50.4, 57.4] | 61.3 | 16.4 | 61.0 | 64.5 [60.4, 68.5] | 76.0 | 3.3 | 44.6 | 10.6 [5.8, 15.0] | -0.8 [-5.0, 3.4] | -13.5 [-16.8, -10.2] |

- Leave-one-annotation-out: each row is one human annotation held out; the reference is the mean of the remaining annotations of the same item, rounded half up (pass = 3+). The released data has no annotator IDs, so this is leave-one-annotation-out, not leave-one-annotator-out.
- Near = the rounded remaining-annotation reference score is 2 or 3 (the frozen close-call band); far = 0, 1 or 4. The held-out annotation is never used in its own reference or band. Judges are scored on the same held-out rows against the same reference. Definitions: analysis/revision_2026-11/definitions.md (Task 2).
- False pass = % of reference-fail rows the rater passes; false fail = % of reference-pass rows the rater fails. Bal. acc. vs human = judge minus held-out human on the same rows (for judges with a few unparsed items, the human comparison uses only the rows that judge scored; the human row shown uses all 1,038 items).
- A confidence interval that includes zero is not evidence that judges and humans are equal.
- All per-metric CIs are in the CSV.
- POST HOC and exploratory (added Nov 30, 2026; formatted Dec 1, 2026); not part of the frozen plan (freeze commit 71ac588). 95% CIs are cluster bootstraps (10,000 resamples) by question (MT-Bench) or prompt (HelpSteer2).
