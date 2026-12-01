# Prompt notes

The full report contains the prompt variants used in the study. The key scoring instruction for the stricter T=0.3 condition was designed around **checkability rather than presentation**.

## T=0.3 scoring logic

Models were instructed to score each dimension from 0 to 100, with 0 representing unverifiable evidence and 100 representing fully documented, independently checkable evidence.

For licence transparency, the prompt specifically distinguished between:

- a holder being named without a licence number;
- a holder, licence number and public register being available;
- the visual presence of a badge without independently checkable supporting evidence.

The requested output format was JSON with a one-line reason per dimension.

## T=0.8 variant

The body of the prompt remained the same, but the closing instruction allowed the model to use more judgement where the evidence pack was ambiguous and to note that ambiguity in its reason.

## Why this matters

The benchmark found materially higher within-model variation at T=0.8 than at T=0.3. For a ranking or scoring system, prompt and decoding conditions are therefore part of the methodology, not an implementation detail that can be ignored.

For the verbatim prompt wording, see Appendix A in `research/ai-model-casino-comparison.pdf`.
