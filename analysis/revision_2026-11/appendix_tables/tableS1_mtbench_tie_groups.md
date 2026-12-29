# Table S1. MT-Bench human tie groups and how judges respond

| Human group | Items | Items by number of votes | Human label | gpt-oss-120b (explicit tie / order flip, %) | Haiku 5.5 (explicit tie / order flip, %) | Sonnet 5.5 (explicit tie / order flip, %) | gpt-6.2-sol (explicit tie / order flip, %) | gpt-6-luna (explicit tie / order flip, %) | DeepSeek v4.1-flash (explicit tie / order flip, %) |
|---|---|---|---|---|---|---|---|---|---|
| G1: Unanimous decisive (all voters pick the same answer) | 1132 | 1 vote: 647, 2 votes: 322, >=3 votes: 163 | decisive | 0.4 / 7.1 | 0.5 / 5.2 | 1.2 / 3.4 | 0.8 / 4.5 | 0.4 / 5.6 | 0.4 / 5.3 |
| G2: Unanimous explicit tie (all voters say tie) | 296 | 1 vote: 206, 2 votes: 66, >=3 votes: 24 | tie | 13.9 / 18.9 | 16.6 / 18.2 | 22.0 / 13.5 | 17.6 / 11.2 | 14.5 / 14.9 | 18.8 / 14.9 |
| G3: Majority explicit tie (most voters say tie) | 51 | >=3 votes: 51 | tie | 9.8 / 17.6 | 7.8 / 31.4 | 7.8 / 15.7 | 7.8 / 9.8 | 11.8 / 19.6 | 12.5 / 14.6 |
| G4: No strict majority (tie created by the frozen rule) | 214 | 2 votes: 173, >=3 votes: 41 | tie | 2.3 / 14.5 | 3.3 / 12.2 | 4.2 / 10.3 | 2.3 / 8.9 | 2.3 / 12.2 | 3.3 / 11.8 |
| G5: Decisive majority with dissent | 121 | >=3 votes: 121 | decisive | 1.7 / 11.6 | 0.8 / 8.3 | 1.7 / 5.0 | 1.7 / 8.3 | 1.7 / 7.4 | 0.0 / 8.3 |
| Tie detection, All human ties (G2+G3+G4, n=561); judge = explicit tie (precision / recall, %) |  |  |  | 89.5 / 9.1 | 89.5 / 10.7 | 83.0 / 13.9 | 84.7 / 10.9 | 88.5 / 9.6 | 93.1 / 12.2 |
| Tie detection, Voted ties only (G2+G3, n=347); judge = explicit tie (precision / recall, %) |  |  |  | 88.5 / 13.3 | 88.3 / 15.3 | 81.2 / 19.9 | 83.6 / 16.1 | 87.5 / 14.1 | 92.3 / 17.9 |
| Tie detection, All human ties (G2+G3+G4, n=561); judge = tie incl. order flips (precision / recall, %) |  |  |  | 59.5 / 26.2 | 67.2 / 27.8 | 71.2 / 26.4 | 62.1 / 21.0 | 62.9 / 23.9 | 65.7 / 26.0 |
| Tie detection, Voted ties only (G2+G3, n=347); judge = tie incl. order flips (precision / recall, %) |  |  |  | 52.6 / 32.0 | 61.8 / 35.4 | 66.1 / 33.7 | 56.6 / 27.1 | 56.6 / 29.7 | 59.8 / 32.7 |

- Each cell (groups): % of items in the group where the judge explicitly says tie in both orders / % where its two orders disagree (counted as a tie under the frozen rule). The two add up to the frozen judge tie rate.
- Tie detection rows: precision / recall of the judge's tie call against two human-tie reference sets. The 561 set includes the 214 ties created by the frozen no-majority rule.
- DeepSeek v4.1-flash is scored on 1,783 of 1,814 items (31 items lack both orders).
- POST HOC and exploratory (added Nov 30, 2026; formatted Dec 1, 2026); not part of the frozen plan (freeze commit 71ac588). 95% CIs are cluster bootstraps (10,000 resamples) by question (MT-Bench) or prompt (HelpSteer2).
