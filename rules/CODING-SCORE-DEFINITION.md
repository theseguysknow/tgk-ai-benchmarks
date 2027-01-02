# TGK Coding Score v2 (three parts), 22 November 2026

> Written on 22 November 2026, before the corrections of 7 December. The final figures are in `summary_by_model.csv` and the technical report (doi:10.5281/zenodo.24954093); where this file differs, they take precedence.

The editor chose this score for the Coding column on 22 November.

## Formula
Coding = 60% bugs fixed + 20% size of change + 20% tokens. Shown as a score out of 100, whole number, no % sign.
- **Bugs fixed.** Fixed out of ten, times ten.
- **Size of change.** 100 minus 3 points for every line changed beyond the reference fix, summed over the ten tasks, floor 0.
- **Tokens.** Median completion tokens per fixed task, reasoning included. 100 at 100 tokens or fewer, 0 at 1,600 or more, on a log scale between.

## What it does and does not show
40 of 47 models fixed all ten bugs, so for them the order comes entirely from how small the change was and how few tokens it took. The score measures clean, economical bug fixing on small tasks. It does not show which model handles a large codebase better; Fable advised against using it as an ability ranking and the editor decided to use it with a plain info mark. A harder test is planned for the next edition.

Note: on day 2 of round 3 the size of change was set to 'reported, not judged' because a longer fix can be valid. This score judges it again, at 20% weight.

## Scores
| Rank | Model | Coding | Fixed | Extra lines | Tokens per fix |
|---|---|---|---|---|---|
| 1 | gpt-6-astra | 95.6 | 10/10 | 7 | 102 |
| 2 | gemini-4-argon | 95.6 | 10/10 | 6 | 112 |
| 3 | glm-5.3 | 93.7 | 10/10 | 6 | 145 |
| 4 | opus-5 | 93.1 | 10/10 | 4 | 187 |
| 5 | gpt-6.2-astra | 92.2 | 10/10 | 13 | 99 |
| 6 | gpt-6.1-sol | 91.8 | 10/10 | 13 | 105 |
| 7 | gemini-4-carbon | 91.3 | 10/10 | 0 | 332 |
| 8 | gpt-6-sol | 90.4 | 10/10 | 13 | 128 |
| 9 | gpt-6.2-sol | 89.9 | 10/10 | 15 | 117 |
| 10 | sonnet-5 | 89.2 | 10/10 | 13 | 151 |
| 11 | sonnet-5.5 | 88.3 | 10/10 | 10 | 221 |
| 12 | grok-4.5 | 88.2 | 10/10 | 6 | 312 |
| 13 | fable-5.1 | 88.2 | 10/10 | 12 | 190 |
| 14 | fable-5.2 | 88.1 | 10/10 | 7 | 290 |
| 15 | fable-5 | 87.4 | 10/10 | 11 | 230 |
| 16 | opus-5.5 | 86.8 | 10/10 | 8 | 318 |
| 17 | qwen-3.8-27b | 86.7 | 10/10 | 4 | 456 |
| 18 | qwen-3.8-max-0902 | 86.6 | 10/10 | 4 | 460 |
| 19 | gpt-5.6-sol | 86.6 | 10/10 | 20 | 122 |
| 20 | gpt-6.1-terra | 86.3 | 10/10 | 17 | 164 |
| 21 | gpt-6-luna | 85.7 | 10/10 | 17 | 176 |
| 22 | deepseek-v4.1-flash-1017 | 85.6 | 10/10 | 12 | 270 |
| 23 | haiku-5.5 | 85.1 | 10/10 | 10 | 344 |
| 24 | glm-5.3-flash | 84.8 | 9/10 | 13 | 121 |
| 25 | nemotron-3-ultra | 84.6 | 10/10 | 4 | 604 |
| 26 | gemini-4-hydrogen | 82.2 | 10/10 | 10 | 513 |
| 27 | muse-wonder | 81.7 | 10/10 | 10 | 548 |
| 28 | grok-4.6 | 81.5 | 10/10 | 10 | 568 |
| 29 | grok-4.7 | 81.0 | 10/10 | 14 | 435 |
| 30 | gemini-3.7-flash | 81.0 | 10/10 | 9 | 662 |
| 31 | muse-spark-1.3 | 79.1 | 10/10 | 10 | 784 |
| 32 | haiku-4.5 | 77.7 | 10/10 | 12 | 816 |
| 33 | muse-ember | 77.5 | 10/10 | 18 | 506 |
| 34 | gemini-3.6-flash | 77.0 | 10/10 | 14 | 756 |
| 35 | minimax-m3 | 76.5 | 10/10 | 27 | 274 |
| 36 | gpt-5.6-luna | 76.5 | 8/10 | 16 | 130 |
| 37 | gemini-3.5-flash | 75.9 | 10/10 | 13 | 958 |
| 38 | kimi-k3 | 75.4 | 8/10 | 16 | 152 |
| 39 | gemini-3.8-flash | 75.3 | 10/10 | 17 | 751 |
| 40 | muse-spark-1.2 | 74.6 | 10/10 | 13 | 1141 |
| 41 | gpt-5.6-terra | 73.7 | 9/10 | 34 | 104 |
| 42 | mistral-medium-3.5 | 72.8 | 10/10 | 12 | 3700 |
| 43 | inkling | 72.6 | 9/10 | 27 | 207 |
| 44 | hy-3 | 71.4 | 10/10 | 16 | 1384 |
| 45 | nemotron-3.5-lightning | 71.0 | 10/10 | 15 | 1699 |
| 46 | hy4 | 63.2 | 9/10 | 29 | 641 |
| 47 | mimo-v2.5-pro | 59.2 | 7/10 | 22 | 380 |
