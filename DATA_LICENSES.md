# Data sources, licenses and what this repo redistributes

This repo does **not** redistribute the raw datasets. `scripts/download_data.py` downloads them from
their original hosts and checks each file against `data/raw/SHA256SUMS`.

| Source | Used for | License (as stated by the source) |
|---|---|---|
| `lmsys/mt_bench_human_judgments` (Hugging Face) | MT-Bench human pairwise votes (`human` split) | CC BY 4.0 (dataset card `license: cc-by-4.0`) |
| MT-Bench questions, `fastchat/llm_judge/data/mt_bench/question.jsonl` in `lm-sys/FastChat` (GitHub) | question text and categories | Apache-2.0 (FastChat repository license) |
| `nvidia/HelpSteer2` (Hugging Face), `validation.jsonl.gz` and `disagreements/disagreements.jsonl.gz` | helpfulness scores and individual annotations | CC BY 4.0 (dataset card `license: cc-by-4.0`) |

## What is redistributed here, and why that is allowed
- `results/judge_verdicts/`: our judges' verdicts and scores, keyed by item ID. No prompt or
  response text.
- `analysis/` and `analysis/revision_2026-11/*.csv`: derived statistics and per-item tables (IDs,
  categories, human vote counts and labels, individual HelpSteer2 annotation scores, judge
  verdicts). These are adaptations of CC BY 4.0 data. CC BY 4.0 allows sharing and adapting,
  including commercially, with attribution and an indication of changes; this file and the
  citations below are that attribution. Changes: items were aggregated per question/turn
  (MT-Bench) or per response (HelpSteer2) as described in `configs/frozen.yaml` and
  `analysis/revision_2026-11/definitions.md`.
- Judge outputs come from commercial model APIs (Anthropic, OpenAI, OpenRouter-hosted models).
  We publish only short verdicts/scores for research; the judges' full written reasoning is not
  included.

## Citations
MT-Bench / human judgments:

> Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin,
> Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica. 2023.
> Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. NeurIPS 2023 Datasets and Benchmarks
> Track. arXiv:2306.05685.

HelpSteer2:

> Zhilin Wang, Yi Dong, Olivier Delalleau, Jiaqi Zeng, Gerald Shen, Daniel Egert, Jimmy J. Zhang,
> Makesh Narsimhan Sreedhar, Oleksii Kuchaiev. 2024. HelpSteer2: Open-source dataset for training
> top-performing reward models. NeurIPS 2024 Datasets and Benchmarks Track. arXiv:2406.08673.

BibTeX for both is in `CITATION.cff` (`references`).

*Not legal advice. Licenses were read from the sources' own dataset cards and repositories on
Nov 30 - Dec 1, 2026; check them again before release.*
