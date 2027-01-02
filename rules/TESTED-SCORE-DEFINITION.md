# TGK Tested Score, margins and speed, 22 November 2026

> Written on 22 November 2026, before the corrections of 7 December. The final figures are in `summary_by_model.csv` and the technical report (doi:10.5281/zenodo.24954093); where this file differs, they take precedence.

Decided by the editor on 22 November: Text Models is ordered by test results.

## Definitions
- **Tested Score** = the plain average of four test scores: Reasoning %, 100 minus Hallucinations %, Coding score, Writing Realism score. Equal weights, as Artificial Analysis and LiveBench do with their categories. Hy4 has no writing score and is averaged over three.
- **Margin** = an approximate 95% margin on the Tested Score, from the size of each test: 16 puzzles and 24 questions (binomial error), ten bug tasks (resampled 1,500 times), and the spread across four texts and two fact-checked articles. Shown as a whole number after the score, for example 91 ±6.
- **Rank** follows the whole-number Tested Score; equal scores share a rank. Seven models are within the margin of the first.
- **Speed** = median output tokens per second across the model's eight writing runs of round 3 (reasoning tokens included), through the pinned provider of 19 to 20 November. Speed and Cost sit beside the Tested Score and are not part of it.

## Known limits (for the Methodology page)
- Reasoning counts puzzles solved within 8,000 tokens, so it mixes reasoning with token economy. Next edition runs every model at 32,000 as well.
- Coding is the weakest of the four tests: most models fixed all ten bugs, so the score mainly reflects how small and cheap the fix was. A harder test replaces it next edition.
- Writing Realism has one rater for the editor grade.
- All models ran at medium effort.

## Table
Superseded. The table that stood here used the ranks of 22 November and a cost column the report does not use. The final ranks, scores, margins, speed and cost per correct answer for each model are in `summary_by_model.csv`.
