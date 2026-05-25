# 💐 FOXGLOVE 🪻

**FO**rmative feedback from e**X**perts, with **G**oal-oriented, **L**ocalized annotati**O**ns and e**V**aluations of student **E**ssays.

FOXGLOVE is a parallel dataset of writing feedback on 12th-grade argumentative essays, written by trained human instructors and four frontier LLMs under a shared protocol. It is designed to support systematic comparison of human and LLM feedback along the dimensions writing research identifies as central to revision: **goal-orientation**, **anchoring to specific sentences**, and **prioritization**.

## Overview

- **69** 12th-grade argumentative essays sampled from PERSUADE 2.0
- **696** feedback comments from **14 trained writing instructors**
- **1,644** feedback comments from **4 LLMs**: GPT-5.2, Claude Sonnet 4.5, Llama 3.3 70B, and Qwen3-Next 80B
- **2,340** total feedback comments
- **1,430** expert quality ratings across 7 dimensions on 105 comments from 2 additional raters

Every feedback giver (human or LLM) produced feedback for each essay under the same schema:
1. **Sentence-level comments** anchored to one or more contiguous sentences and labeled with one of five argumentative goals (Position, Claim, Evidence, Counterclaim, Rebuttal).
2. **Urgency ranking** — the top three most important sentence-level comments per essay, ranked 1–3.
3. **Global comment** — a single free-text comment per essay synthesizing how the essay aligns with the stated argumentative goals.

## Files

| File | Description |
|---|---|
| `essay_goals.csv`  | The 12th-grade source essays with their full text and the three argumentative goals each feedback giver was asked to address. |
| `feedback.csv` | All feedback comments from humans and LLMs. One row per comment. |
| `ratings_global.csv` | Expert ratings of global comments across 6 quality dimensions. |
| `ratings_items.csv` | Expert ratings of sentence-level comments across 7 quality dimensions. |

### `essay_goals.csv`
- `essay_id` — anonymized essay identifier (links to PERSUADE 2.0)
- `Essay Contents` — full essay text
- `goal_1`, `goal_2`, `goal_3` — argumentative goals presented to the feedback giver

### `feedback.csv`
- `essay_id` — essay the comment applies to
- `model` — feedback source (`human` or model name)
- `reviewer_id` — anonymized reviewer identifier (e.g., `R1`, `R2`, …) or model name
- `goal_addressed` — one of `Position`, `Claim`, `Evidence`, `Counterclaim`, `Rebuttal`, or `Global` (for the global comment)
- `urgency_rank` — 1 (most urgent), 2, 3, or empty if not ranked
- `feedback_content` — the free-text feedback comment
- `sentences_or_sections` — the highlighted span of the essay the comment is anchored to (empty for global comments)

### `ratings_global.csv` and `ratings_items.csv`
Each row is one rater's evaluation of one feedback comment. Raters were blind to feedback source.
- `rater_id` — anonymized rater (`rater1`, `rater2`)
- `essay_id`, `real_model`, `reviewer_id` — identity of the feedback being rated
- `anonymous_label` — the blinded label shown to the rater (e.g., `Feedback Set C`)
- `feedback_id` (item-level only) — joins to a specific row in `feedback.csv`, the number represents the sequence in the `feedback.csv`
- Rating dimensions on a 1–5 Likert scale:
  - `accuracy_content`, `actionability`, `clarity`, `relevance`, `specificity`, `tone`
  - `accuracy_position` (item-level only) — positional accuracy of the anchored span (not rated for global comments)

## License

Source essays come from the [PERSUADE 2.0 corpus](https://github.com/scrosseye/persuade_corpus_2.0). All personally identifiable information was removed; instructors and raters are referred to only by anonymized identifiers. The annotation protocol was approved by the relevant Institutional Review Board.

The data is provided under a [CC BY-NC-SA 4.0 DEED Attribution-NonCommercial-ShareAlike 4.0 International license] (https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en)