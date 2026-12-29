# Phase 4 pilot: real cost forecast

Pilot: 25 MT-Bench units x 2 orders + 25 HelpSteer2 items = 75 calls per judge, 525 total. Stratified: 12 close + 13 easy per task (seed 7).

| judge | task | calls | parse fails | mean in tok | mean out tok | mean $/call | pilot $ | full-run forecast $ |
|---|---|---|---|---|---|---|---|
| claude-haiku-5-5 | mtbench | 50 | 0 | 1306 | 666 | $0.0005 | $0.02 | $1.68 |
| claude-haiku-5-5 | helpsteer2 | 25 | 0 | 822 | 405 | $0.0003 | $0.01 | $0.30 |
| claude-sonnet-5-5 | mtbench | 50 | 0 | 1306 | 428 | $0.0069 | $0.34 | $25.02 |
| claude-sonnet-5-5 | helpsteer2 | 25 | 0 | 822 | 322 | $0.0049 | $0.12 | $5.05 |
| gpt-6.2-sol | mtbench | 50 | 0 | 833 | 103 | $0.0027 | $0.13 | $9.78 |
| gpt-6.2-sol | helpsteer2 | 25 | 0 | 544 | 56 | $0.0016 | $0.04 | $1.71 |
| gpt-6-luna | mtbench | 50 | 0 | 833 | 327 | $0.0002 | $0.01 | $0.89 |
| gpt-6-luna | helpsteer2 | 25 | 0 | 544 | 172 | $0.0001 | $0.00 | $0.15 |
| deepseek-v4.1-flash | mtbench | 50 | 0 | 863 | 1157 | $0.0006 | $0.03 | $2.20 |
| deepseek-v4.1-flash | helpsteer2 | 25 | 0 | 576 | 578 | $0.0003 | $0.01 | $0.34 |
| qwen4-max | mtbench | 50 | 0 | 886 | 678 | $0.0037 | $0.11 | $13.51 |
| qwen4-max | helpsteer2 | 25 | 0 | 584 | 352 | $0.0023 | $0.06 | $2.42 |
| gpt-oss-120b | mtbench | 50 | 0 | 897 | 357 | $0.0001 | $0.01 | $0.49 |
| gpt-oss-120b | helpsteer2 | 25 | 0 | 609 | 199 | $0.0001 | $0.00 | $0.08 |

## Full-run forecast (4,666 calls per judge)
- OpenAI + Anthropic group: $44.57 of the $50 cap (stop line $45)
- OpenRouter group: $19.04 of the $25 cap (stop line $22)
- Total forecast: $63.61 of $75

## Spend so far (ledger, all runs)
- OpenAI + Anthropic: $0.7842
- OpenRouter: $0.4925
- Paid calls: 653, cache hits: 22

## Problems seen in the pilot
- None.

## Go / no-go for Phase 5 (full run)
GO - the forecast fits inside both stop lines, so the full run can start without waiting.

## Forecast uncertainty (added after the pilot, Nov 26 ~02:20 PT)

Standard-error of the mean cost/call, scaled to the full run (95% range):
- OpenAI + Anthropic: $44.57 +/- $2.83, upper bound $47.40
- OpenRouter: $19.04 +/- $1.41, upper bound $20.46

The OpenAI+Anthropic upper bound sits ABOVE the $45 stop line, so a
standard-rate full run has a real chance (roughly 1 in 3) of hitting the
stop line partway through. The driver is Claude Sonnet 5.5 ($30.07 of the
$44.57) plus gpt-6.2-sol ($11.49).

## Revised go / no-go for Phase 5

CONDITIONAL GO. Do not run Sonnet 5.5 or gpt-6.2-sol at standard rates.
Phase 5 runs them through the batch APIs (Anthropic Message Batches and
OpenAI Batch, both 50% off), which the execution plan already calls for:
batch forecast for the group is about $22, comfortably inside the stop
line. The cheap judges (Haiku, Luna, DeepSeek, gpt-oss) and Qwen4-Max
can run at standard rates; their group forecasts fit with margin.
First full-run job: gpt-oss-120b (cheapest, $0.57 forecast), launched
Nov 26 ~02:25 PT in the background to shake out the long-run path.
