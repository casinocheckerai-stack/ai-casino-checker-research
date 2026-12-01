# Data dictionary

This directory contains the CSV files included in this repository package.

## `scores.csv`

Summary table derived from Appendix B of the report. Values are medians at **T=0.3**.

Columns:

- `casino` — casino brand name used in the report
- `temperature` — model temperature for the reported score
- `gpt_6_astra` — GPT-6 Astra overall index
- `gemini_3_6_flash` — Gemini 3.6 Flash overall index
- `grok_4_7_xhigh` — Grok 4.7 xHigh overall index
- `claude_opus_5_5` — Claude Opus 5.5 overall index
- `claude_fable_5_1` — Claude Fable 5.1 control score
- `human_score` — human tester score reported in Appendix B
- `primary_four_spread` — highest minus lowest score across GPT, Gemini, Grok and Opus

## `public_indexes.csv`

A simplified table containing the four primary public model indexes:

- `casino`
- `gpt_index`
- `gemini_index`
- `grok_index`
- `claude_index`

## `reasons.csv`

Dimension-level records for the four primary models at **T=0.3**.

Columns:

- `casino`
- `dimension`
- `model`
- `temp`
- `score`
- `reason`

The file contains **240 rows**: 10 casinos × 6 dimensions × 4 primary models.

The source upload contained trailing whitespace in the `reason` column header; this public copy normalises that header to `reason` and trims surrounding whitespace in reason text. Scores and row content are otherwise preserved.

## Scope warning

The full report states that the original research package included individual runs at T=0.3 and T=0.8. Those run-level files were not supplied for this repository build, so the CSVs here should not be described as the complete raw dataset for every run.
