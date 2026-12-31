# Evaluation Methodology Overview

Full narrative documentation is published at [theseguysknow.io/how-to-compare-ai-models/](https://theseguysknow.io/how-to-compare-ai-models/) and [theseguysknow.io/editorial-standards/](https://theseguysknow.io/editorial-standards/).

## Core Principles

1. **Self-funded execution:** Every API token, video render, image generation, and subscription is paid directly by These Guys Know. Vendors do not pay for inclusion, placement, or early re-testing.
2. **Contamination resistance:** Exact evaluation prompts stay private so models cannot be trained directly on test items, while full scoring criteria, raw outputs, failure notes, and billed cost breakdowns are published openly on Zenodo and Hugging Face.
3. **Identical harnesses and limits:** Models are tested under consistent parameter settings, API routing (primarily OpenRouter or official first-party APIs where required), and grading rubrics.
4. **Control checks for over-refusal:** In the 24-question hallucination suite (12 incomplete/contradictory briefs and 12 non-existent entities), complete answerable control briefs are mixed in unscored so models cannot earn 0/24 simply by refusing every prompt.
5. **Cost per usable output:** For generative video, images, and reasoning effort settings, we measure real billed spend per usable output rather than vendor headline per-token or per-second sticker prices.
