# Methodology

This document summarises the methodology used in the 2026 Casino Checker model-agreement benchmark. The full source report is available in `research/ai-model-casino-comparison.pdf`.

## 1. Research question

The project was designed to test whether different frontier AI models reach similar conclusions when they are given the same evidence about the same casinos.

The primary question was not “Which casino is best?” but: **How far apart do the models score the same brands, where does disagreement appear, and why?**

Secondary questions examined whether agreement improves with better evidence, whether model temperature changes the answer more than model choice, and which model most closely tracks the human tester.

## 2. Field protocol

Ten casinos accessible to Australian players were tested manually over three weeks.

Each casino followed the same core sequence:

1. Register an account with a documented email, without pre-verification.
2. Deposit A$100 using crypto or PayID, whichever the cashier supported first.
3. Complete 300 spins at A$0.20 on a Pragmatic Play or BGaming title, logging the balance every 50 spins.
4. Submit a withdrawal request capped at A$150 where the balance allowed it.
5. Record settlement time, payment method and any KYC step.
6. Verify session rounds after the test using the Pragmatic Verify Android app where applicable; the report states that all ten returned valid.
7. Contact support once with a withdrawal-related question and record the response timing.

The report also records a 300-spin Big Bass Bonanza session at A$0.20 with balance logging every 50 spins.

If the balance was exhausted before a withdrawal could be requested, payout performance was marked **not tested** rather than inferred.

## 3. Evidence packs

A 700–900 word evidence pack was assembled for each casino using:

- cashier information;
- general terms;
- licence-register information;
- field-test timings and observations.

Marketing pages and landing-page copy were excluded. Each pack was frozen before the AI scoring stage.

The purpose was to keep the evidence constant across models so that differences in scores reflected model interpretation rather than different source material.

## 4. Scoring dimensions

Each model scored six dimensions from 0 to 100:

### Licence transparency
Whether the licence holder, number, register and domain relationship could be traced and independently checked.

### Bonus term clarity
Whether wagering requirements, caps, expiry and related conditions were stated plainly.

### Payment friction
The number and clarity of payment steps, method coverage and withdrawal-side support.

### Catalogue depth
Provider and mechanic diversity rather than raw game count alone.

### Mobile usability
Cashier and game loading on a mid-range handset.

### Support response
Time to a substantive response to the test question.

Models returned scores with a one-line reason per dimension.

## 5. Models and conditions

The four primary models were:

- GPT-6 Astra
- Gemini 3.6 Flash
- Grok 4.7 xHigh
- Claude Opus 5.5

Claude Fable 5.1 was introduced as an Anthropic-family control. It was reported separately and excluded from the main four-model comparison so that one model family was not double-weighted.

Two model temperatures were tested:

- T=0.3
- T=0.8

Each condition used the same evidence pack. Three runs were completed for each condition and the median was used in the report.

## 6. Calibration

The initial scoring pass exposed two issues that led to prompt calibration before formal data collection.

First, Claude Opus refused to score one casino when the evidence pack did not contain enough licence detail. The pack was amended to include a register link and holder name.

Second, an Anjouan-licensed brand received an extremely low score because the prompt encouraged the model to treat a missing licence number as a proxy for legitimacy. The prompt was rewritten to score **checkability** — holder, domain, number and register — rather than simply the presence of a licence badge.

These changes were then applied consistently to all ten packs and both temperature conditions before the formal collection began.

## 7. Interpretation

The project treats model scores as indexes, not verdicts.

A model can inspect terms, licence records and other documents, but it does not experience the casino interface as a human player does. It cannot personally wait for a payment, feel friction in a cashier flow or experience a support interaction.

Likewise, the human field score is one tester’s judgement over a limited period. The benchmark therefore uses disagreement as information rather than trying to eliminate it.

## 8. Current repository data

This repository package includes:

- T=0.3 median summary scores from Appendix B in `data/scores.csv`;
- a four-model public index table in `data/public_indexes.csv`;
- 240 dimension-level T=0.3 model scores and reasons in `data/reasons.csv`;
- the full PDF report.

The PDF describes a larger replication package, including individual runs at both temperatures. Those raw run-level files are not present here unless separately supplied.
