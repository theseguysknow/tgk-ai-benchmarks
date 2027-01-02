# These Guys Know: Independent AI Benchmarks

Public summary index, scoring methodology, Zenodo DOIs, Hugging Face datasets, and [Kaggle datasets](https://www.kaggle.com/mikehazard) for [These Guys Know](https://theseguysknow.io/) independent AI evaluations.

Every model run, image generation, video clip, and coding harness test is self-funded by These Guys Know. We pay for every API call and subscription ourselves, run identical blind prompts across models, and archive raw transcripts and receipts openly while keeping the exact evaluation prompts private to prevent training contamination.

## Live Rankings & Studies

| Study | Scope | Live Page | Open Archive |
|---|---|---|---|
| **AI Model Benchmark (Edition 1)** | 53 frontier & open-weight LLMs (reasoning, coding bug fixes, writing, hallucination, speed, cost per correct answer) | [theseguysknow.io/ai-model-benchmark/](https://theseguysknow.io/ai-model-benchmark/) | [Hugging Face](https://huggingface.co/datasets/These-Guys-Know/tgk-four-test-results) / [Zenodo v1.1](https://zenodo.org/records/25122655) / [Kaggle Rankings](https://www.kaggle.com/datasets/mikehazard/tgk-ai-model-rankings) / [Kaggle Text](https://www.kaggle.com/datasets/mikehazard/tgk-text-benchmark) |
| **AI Hallucination Test** | 47 LLMs tested across 24 incomplete briefs and non-existent entity traps | [theseguysknow.io/ai-hallucination-test/](https://theseguysknow.io/ai-hallucination-test/) | [Zenodo Report](https://zenodo.org/records/24954093) |
| **AI Coding Harnesses** | Top 10 hands-on ranking and tier list across identical engineering tasks | [theseguysknow.io/best-ai-coding-harnesses/](https://theseguysknow.io/best-ai-coding-harnesses/) | [Hugging Face](https://huggingface.co/datasets/These-Guys-Know/tgk-ai-coding-harnesses) / [Kaggle](https://www.kaggle.com/datasets/mikehazard/tgk-ai-coding-harnesses) |
| **AI Effort Settings** | Low vs Medium vs High vs Max reasoning effort cost-per-solve test | [theseguysknow.io/ai-effort-settings-explained/](https://theseguysknow.io/ai-effort-settings-explained/) | [Datasets Hub](https://theseguysknow.io/datasets/) |
| **AI Video Generators & Costs** | 10-model paid clip evaluation and Seedance 2.5 API spread | [theseguysknow.io/best-ai-video-generators/](https://theseguysknow.io/best-ai-video-generators/) / [Video Costs](https://theseguysknow.io/how-much-does-ai-video-cost/) | [Hugging Face](https://huggingface.co/datasets/These-Guys-Know/tgk-ai-video-generators) / [Zenodo v2](https://zenodo.org/records/23637815) / [Kaggle Video](https://www.kaggle.com/datasets/mikehazard/ai-video-tests-first-results-and-action-retest) / [Kaggle I2V](https://www.kaggle.com/datasets/mikehazard/tgk-ai-image-to-video-generators) |
| **AI Image Generators & Editors** | Multi-prompt generation suite and 18-editor identical-edit comparison | [theseguysknow.io/best-ai-image-generators/](https://theseguysknow.io/best-ai-image-generators/) / [Image Editors](https://theseguysknow.io/best-ai-image-generator-editor-test/) | [Hugging Face](https://huggingface.co/datasets/These-Guys-Know/tgk-ai-image-generators) / [Kaggle Generators](https://www.kaggle.com/datasets/mikehazard/tgk-ai-image-generators) / [Kaggle Editors](https://www.kaggle.com/datasets/mikehazard/tgk-ai-image-editors) |

Interactive multi-category standings live at [theseguysknow.io/ai/rankings/](https://theseguysknow.io/ai/rankings/).

## Edition 1 Headline Findings

- **Hallucination restraint separates from general capability:** Across 24 trap questions (12 incomplete/contradictory work briefs and 12 non-existent entities), only three of 47 models recorded 0/24 fabrications (`GPT-6.2 Astra`, `Claude Opus 5`, and `Gemini 4 Hydrogen`, with `Gemini 4 Hydrogen` fastest at 197 tokens/sec). The third-ranked model overall (`GPT-6.2 Sol`) still fabricated answers on 4 of 24 traps.
- **Reasoning effort cost cliffs:** On our 15-puzzle hard set, `Claude Opus 5.5` on Max solved one more puzzle than on Low while costing 12 times as much per solve.
- **Real video generation costs versus sticker price:** Single 10-second 720p clips ran $1 to $3.60 raw, while usable clips landed between $3 and $13 once retries were counted. Across APIs selling the exact same `Seedance 2.5` model, a 58-second film cost roughly $161 on BytePlus, $246 on WaveSpeed, and $331 on fal.ai.

## Auditable Data & Scoring Rubrics in This Repo

- [`data/summary_by_model.csv`](data/summary_by_model.csv) and [`data/hallucinations.csv`](data/hallucinations.csv): Edition 1 per-model summary scores and 24-trap hallucination records mirrored verbatim from Hugging Face.
- [`rules/TESTED-SCORE-DEFINITION.md`](rules/TESTED-SCORE-DEFINITION.md), [`rules/CODING-SCORE-DEFINITION.md`](rules/CODING-SCORE-DEFINITION.md), [`rules/WRITING-SCORE-DEFINITION.md`](rules/WRITING-SCORE-DEFINITION.md), and [`rules/RULES-ROUND-3.md`](rules/RULES-ROUND-3.md): exact grading definitions and scoring formulas.

## Edition 2 Status

Edition 2 testing is currently in progress. Raw outputs, updated per-model scorecards, and Zenodo DOIs will be added to this repository upon publication.

## Citation

If you cite these benchmarks or datasets in articles, newsletters, or papers, use the GitHub **Cite this repository** button (backed by `CITATION.cff`) or reference the Zenodo DOIs:

- Report & methodology: `10.5281/zenodo.24954093`
- Raw four-test outputs v1.1: `10.5281/zenodo.25122655`
- AI video test archive v2: `10.5281/zenodo.23637815`

Contact: `info@theseguysknow.io` | [Editorial Standards](https://theseguysknow.io/editorial-standards/) | [Kaggle](https://www.kaggle.com/mikehazard)
