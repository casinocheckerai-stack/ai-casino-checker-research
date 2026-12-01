# Validation notes

This repository was assembled from the supplied PDF report and `reasons.csv`.

## Data checks performed

- `reasons.csv`: 240 rows confirmed.
- Models present: GPT-6 Astra, Gemini 3.6 Flash, Grok 4.7 xHigh, Opus 5.5.
- Temperature present in `reasons.csv`: T=0.3 only.
- `scores.csv`: 10 casino rows transcribed from Appendix B of the PDF.

## Report discrepancy worth preserving

Appendix B reports Stay as GPT 72 / Gemini 85 / Grok 92 / Opus 67. The arithmetic spread across those four values is **25 points**.

The narrative spread table earlier in the PDF lists Stay as **20**.

This repository does not silently reconcile that inconsistency. `scores.csv` keeps the Appendix B scores and calculates `primary_four_spread` arithmetically as 25. The PDF remains the source record for the published narrative value.
