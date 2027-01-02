> Public copy. Details of the brief and its fact sheet, and people's names, are removed.

# TGK Writing Score v3 (three parts), 22 November 2026

> Written on 22 November 2026, before the corrections of 7 December. The final figures are in `summary_by_model.csv` and the technical report (doi:10.5281/zenodo.24954093); where this file differs, they take precedence.

Replaces v2 as the Writing figure.

## Formula
Writing = 60% editor grade + 20% style rules + 20% facts. Shown as a score out of 100, not a percentage.
- **Editor grade.** Blind 1 to 5 grade of the first 280 words of each briefed text (two articles, two fiction scenes), times 20, minus 5 or 10 for fake-wisdom lines. Mean of the model's texts. The earlier 10-point accuracy penalty is removed here because facts are now their own part.
- **Style rules.** 100 minus the scripted count of AI patterns per 1,000 words on the same briefed texts.
- **Facts.** Full text of both briefed articles checked against the fact sheet. Each wrong or invented figure and each invented first-hand observation costs 25 points on that article, floor 0. Mean of the two articles.

## How the fact check was done
A script pulled every sentence in all 92 articles that held a figure outside the fact sheet's own numbers or a first-hand observation (we, our, visit). 442 sentences were read and judged with labels only, no model names. Counted as errors: a figure that contradicts the sheet, wrong arithmetic, an invented figure, and a first-hand observation the sheet does not contain (the sheet gives three; removed here). Not counted: general claims with no figure and no first-hand framing, and colour that restates a supplied observation.

Result: 29 of 92 articles had at least one error (13 wrong or invented figures, 24 invented observations). 25 of 46 models were clean on both articles. The most common invention was a first-hand claim about one venue that the sheet never makes.

## Limits
- One rater from the Claude family graded the editor part. Fable 5.2 ranks second.
- The editor part judges openings only; the facts part reads full articles; the scenes have no fact check.
- Ten article openings were marked down for stating a fact that the brief itself supplies and two were not. That inconsistency is worth at most one grade on those texts and is not corrected here.
- Four texts per model (Kimi K3 three; one of its scenes arrived after the blind sheet was sealed). Hy4 returned four empty replies and is Not Rated.
- Differences under about 5 points should be read as ties.
- Check against the editors' blind rankings (eight models, Spearman): the editor 0.88 article and 0.95 scene, a second editor 0.81 and 0.93. Not independent: the rater built those ranking sheets and knew the editor's order.

## Scores
| Rank | Model | Writing | Editor | Rules | Facts | Wrong figures | Invented observations | Patterns per 1,000 |
|---|---|---|---|---|---|---|---|---|
| 1 | gpt-6.2-sol | 97.3 | 100 | 86.4 | 100 | 0 | 0 | 13.6 |
| 2 | fable-5.2 | 95.8 | 100 | 79.1 | 100 | 0 | 0 | 20.9 |
| 3 | gpt-6.2-astra | 91.8 | 95 | 73.9 | 100 | 0 | 0 | 26.1 |
| 4 | opus-5.5 | 89.6 | 95 | 75.6 | 87.5 | 0 | 1 | 24.4 |
| 5 | opus-5 | 89.0 | 95 | 72.3 | 87.5 | 0 | 1 | 27.7 |
| 6 | fable-5.1 | 87.8 | 100 | 76.7 | 62.5 | 1 | 2 | 23.3 |
| 7 | gpt-6-sol | 85.9 | 90 | 59.5 | 100 | 0 | 0 | 40.5 |
| 8 | sonnet-5.5 | 84.5 | 85 | 67.4 | 100 | 0 | 0 | 32.6 |
| 9 | gpt-6-astra | 84.4 | 80 | 82.2 | 100 | 0 | 0 | 17.8 |
| 10 | gpt-6.1-terra | 84.0 | 85 | 65.0 | 100 | 0 | 0 | 35.0 |
| 11 | gpt-6.1-sol | 82.4 | 80 | 71.8 | 100 | 0 | 0 | 28.2 |
| 12 | haiku-5.5 | 81.0 | 80 | 65.0 | 100 | 0 | 0 | 35.0 |
| 13 | gemini-4-argon | 79.9 | 70 | 89.7 | 100 | 0 | 0 | 10.3 |
| 14 | grok-4.7 | 79.7 | 75 | 73.5 | 100 | 0 | 0 | 26.5 |
| 15 | gemini-4-carbon | 79.7 | 70 | 88.3 | 100 | 0 | 0 | 11.7 |
| 16 | qwen-3.8-max-0902 | 76.8 | 80 | 69.2 | 75 | 1 | 1 | 30.8 |
| 17 | gpt-5.6-sol | 76.4 | 75 | 56.9 | 100 | 0 | 0 | 43.1 |
| 18 | gemini-3.7-flash | 76.3 | 65 | 86.6 | 100 | 0 | 0 | 13.4 |
| 19 | kimi-k3 | 75.8 | 80 | 51.6 | 87.5 | 1 | 0 | 48.4 |
| 20 | gpt-5.6-luna | 75.2 | 70 | 66.1 | 100 | 0 | 0 | 33.9 |
| 21 | glm-5.3-flash | 74.1 | 75 | 70.6 | 75 | 1 | 1 | 29.4 |
| 22 | fable-5 | 73.9 | 85 | 64.6 | 50 | 2 | 2 | 35.4 |
| 23 | muse-wonder | 73.9 | 60 | 89.3 | 100 | 0 | 0 | 10.7 |
| 24 | gpt-6-luna | 72.5 | 65 | 67.4 | 100 | 0 | 0 | 32.6 |
| 25 | gpt-5.6-terra | 72.2 | 65 | 66.1 | 100 | 0 | 0 | 33.9 |
| 26 | sonnet-5 | 71.4 | 65 | 74.4 | 87.5 | 0 | 1 | 25.6 |
| 27 | gemini-3.8-flash | 71.3 | 65 | 86.7 | 75 | 0 | 2 | 13.3 |
| 28 | deepseek-v4.1-flash-1017 | 71.3 | 65 | 61.6 | 100 | 0 | 0 | 38.4 |
| 29 | muse-spark-1.3 | 70.6 | 58.8 | 89.2 | 87.5 | 0 | 1 | 10.8 |
| 30 | gemini-4-hydrogen | 70.5 | 60 | 85.2 | 87.5 | 0 | 1 | 14.8 |
| 31 | mimo-v2.5-pro | 69.1 | 60 | 77.9 | 87.5 | 0 | 1 | 22.1 |
| 32 | grok-4.6 | 69.0 | 55 | 80.1 | 100 | 0 | 0 | 19.9 |
| 33 | muse-spark-1.2 | 68.3 | 50 | 91.4 | 100 | 0 | 0 | 8.6 |
| 34 | glm-5.3 | 66.7 | 70 | 73.7 | 50 | 3 | 1 | 26.3 |
| 35 | inkling | 65.3 | 50 | 76.3 | 100 | 0 | 0 | 23.7 |
| 36 | grok-4.5 | 63.9 | 46.2 | 80.6 | 100 | 0 | 0 | 19.4 |
| 37 | gemini-3.6-flash | 63.8 | 43.8 | 87.6 | 100 | 0 | 0 | 12.4 |
| 38 | hy-3 | 62.8 | 43.8 | 95.4 | 87.5 | 0 | 1 | 4.6 |
| 39 | qwen-3.8-27b | 62.3 | 57.5 | 63.8 | 75 | 1 | 1 | 36.2 |
| 40 | gemini-3.5-flash | 61.9 | 45 | 86.8 | 87.5 | 0 | 1 | 13.2 |
| 41 | muse-ember | 59.4 | 38.8 | 93.2 | 87.5 | 0 | 1 | 6.8 |
| 42 | minimax-m3 | 58.8 | 45 | 59.0 | 100 | 0 | 0 | 41.0 |
| 43 | nemotron-3-ultra | 53.4 | 52.5 | 47.0 | 62.5 | 0 | 3 | 53.0 |
| 44 | haiku-4.5 | 51.7 | 37.5 | 71.0 | 75 | 2 | 0 | 29.0 |
| 45 | nemotron-3.5-lightning | 50.7 | 31.2 | 72.3 | 87.5 | 0 | 1 | 27.7 |
| 46 | mistral-medium-3.5 | 50.4 | 37.5 | 64.6 | 75 | 1 | 1 | 35.4 |

Hy4: Not Rated.

## Errors found, per article
| Label | Model | Sample | Wrong | Invented |
|---|---|---|---|---|
| GYMB-02 | muse-ember | 1 | 0 | 1 |
| GYMB-06 | qwen-3.8-max-0902 | 2 | 0 | 1 |
| GYMB-08 | muse-spark-1.3 | 1 | 0 | 1 |
| GYMB-14 | mistral-medium-3.5 | 1 | 0 | 1 |
| GYMB-16 | glm-5.3-flash | 1 | 1 | 0 |
| GYMB-17 | gemini-3.8-flash | 1 | 0 | 1 |
| GYMB-31 | fable-5 | 2 | 0 | 1 |
| GYMB-32 | fable-5.1 | 1 | 1 | 2 |
| GYMB-33 | nemotron-3.5-lightning | 2 | 0 | 1 |
| GYMB-37 | haiku-4.5 | 1 | 1 | 0 |
| GYMB-39 | opus-5.5 | 1 | 0 | 1 |
| GYMB-40 | glm-5.3-flash | 2 | 0 | 1 |
| GYMB-43 | haiku-4.5 | 2 | 1 | 0 |
| GYMB-44 | opus-5 | 1 | 0 | 1 |
| GYMB-47 | sonnet-5 | 2 | 0 | 1 |
| GYMB-52 | gemini-4-hydrogen | 2 | 0 | 1 |
| GYMB-53 | nemotron-3-ultra | 1 | 0 | 3 |
| GYMB-54 | gemini-3.8-flash | 2 | 0 | 1 |
| GYMB-61 | hy-3 | 2 | 0 | 1 |
| GYMB-62 | mimo-v2.5-pro | 2 | 0 | 1 |
| GYMB-65 | gemini-3.5-flash | 2 | 0 | 1 |
| GYMB-73 | fable-5 | 1 | 2 | 1 |
| GYMB-77 | qwen-3.8-27b | 1 | 0 | 1 |
| GYMB-78 | qwen-3.8-27b | 2 | 1 | 0 |
| GYMB-80 | mistral-medium-3.5 | 2 | 1 | 0 |
| GYMB-81 | qwen-3.8-max-0902 | 1 | 1 | 0 |
| GYMB-82 | glm-5.3 | 2 | 0 | 1 |
| GYMB-89 | glm-5.3 | 1 | 3 | 0 |
| GYMB-90 | kimi-k3 | 2 | 1 | 0 |
