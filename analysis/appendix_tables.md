# Appendix tables (6 judges, run-1 data unless noted)

## D1. MT-Bench overall agreement by category

| Category | n | gpt-oss | Haiku | Sonnet | Sol | Luna | DeepSeek |
|---|---:|---:|---:|---:|---:|---:|---:|
| coding | 224 | 60.7% | 59.4% | 61.2% | 57.1% | 56.2% | 58.4% |
| extraction | 225 | 72.5% | 76.6% | 76.1% | 71.6% | 75.7% | 76.1% |
| humanities | 230 | 64.5% | 63.2% | 65.4% | 59.2% | 56.6% | 62.7% |
| math | 218 | 64.7% | 68.4% | 64.7% | 61.4% | 62.8% | 67.4% |
| reasoning | 224 | 59.8% | 65.9% | 68.2% | 61.7% | 60.7% | 65.0% |
| roleplay | 243 | 67.1% | 68.7% | 72.4% | 65.0% | 63.8% | 68.7% |
| stem | 235 | 70.6% | 69.7% | 69.7% | 63.2% | 64.1% | 70.6% |
| writing | 215 | 58.1% | 57.7% | 59.5% | 55.8% | 54.0% | 59.1% |

HelpSteer2 has no categories; the score-level split is below.

## D2. HelpSteer2 gate agreement by human helpfulness score

| Human score | n | gpt-oss | Haiku | Sonnet | Sol | Luna | DeepSeek |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | 78 | 92.3% | 98.7% | 98.7% | 98.7% | 98.7% | 97.4% |
| 1 | 93 | 84.9% | 96.8% | 98.9% | 94.6% | 94.6% | 95.7% |
| 2 | 123 | 59.3% | 78.9% | 89.4% | 74.8% | 82.1% | 76.2% |
| 3 | 312 | 58.7% | 34.3% | 21.5% | 38.8% | 32.4% | 42.7% |
| 4 | 432 | 67.6% | 45.1% | 35.2% | 51.5% | 46.3% | 52.6% |

Gate = pass at score >= 3. Scores 2-3 are the close calls.

## E. Position flips (MT-Bench, both orders)

| Judge | Items complete | Flips | Flip rate |
|---|---:|---:|---:|
| gpt-oss | 1814 | 190 | 10.5% |
| Haiku | 1814 | 165 | 9.1% |
| Sonnet | 1814 | 114 | 6.3% |
| Sol | 1814 | 118 | 6.5% |
| Luna | 1814 | 152 | 8.4% |
| DeepSeek | 1783 | 144 | 8.1% |

DeepSeek has 31 items with one order only (reasoning blowouts); flips are counted over the 1,783 complete items.

## F. Phase 5b test-retest (run 2, fixed subset)

MT-Bench subset: 300 items (150 close / 150 easy), both orders. HelpSteer2 subset: 200 items (100 / 100).

| Judge | MTB combined retest | MTB close / easy | MTB run-2 gap | HS2 gate retest | HS2 run-2 gap |
|---|---:|---:|---:|---:|---:|
| gpt-oss | 89.0% | 85.3% / 92.7% | 43.3 pts | 91.5% | 28.0 pts |
| Haiku | 88.7% | 85.3% / 92.0% | 38.0 pts | 94.5% | 26.0 pts |
| Sonnet | 93.3% | 93.3% / 93.3% | 48.0 pts | 97.0% | 21.7 pts |
| Sol | 93.3% | 91.3% / 95.3% | 40.0 pts | 94.5% | 23.0 pts |
| Luna | 86.7% | 85.3% / 88.0% | 40.7 pts | 92.5% | 27.0 pts |
| DeepSeek | 90.3% | 85.6% / 95.1% | 47.0 pts | 93.4% | 24.9 pts |
