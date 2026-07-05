# AI Tool Evaluation Dashboard

Comparing Claude, ChatGPT, Gemini, and Perplexity across common real-world tasks — scored on a defined rubric, analyzed with Pandas, visualized with Matplotlib.

## Why this project

Most "AI tool comparisons" are just anecdotes. This project treats it as a small data problem: define tasks, run them consistently across tools, score outputs against explicit criteria, and let the data show which tool actually wins where — rather than relying on general reputation or marketing claims.

## Tasks evaluated

- Summarizing a long article
- Drafting a professional email
- Writing a SQL query for a defined problem
- Answering a factual question requiring up-to-date info
- Analyzing a small CSV dataset and describing trends
- Writing a short piece of Python code
- Explaining a technical concept in plain language
- Rewriting a paragraph for a different tone/audience

## Scoring rubric

Each output is scored 1–5 on:

| Criterion | What it measures |
|---|---|
| Accuracy | Is the output factually/technically correct? |
| Clarity | Is it well-organized and easy to follow? |
| Hallucination | Did it state anything false with confidence? (Y/N) |
| Usefulness as-is | Could this be used with zero edits? |
| Speed to useful answer | How much follow-up/prompting was needed? |

## Method

1. Ran each task once per tool, using the same prompt wording each time
2. Logged raw outputs and scores in `data/task_scores.csv`
3. Analyzed results in `notebooks/analysis.ipynb` using Pandas
4. Visualized average scores per tool and per task category with Matplotlib

## Findings (fill in after running your evaluation)

- Best tool overall for [X]:
- Best tool for factual/sourced answers:
- Best tool for code generation:
- Where all tools struggled:
- Where hallucination was most common:

## Limitations

- Small sample size (one run per task, not statistically rigorous)
- Scoring is subjective, done by a single evaluator
- Free-tier tool versions may differ from paid-tier capability

## Stack

Python, Pandas, Matplotlib, Jupyter Notebook

## Related work

This project builds on a tool-evaluation exercise I did for a pre-interview assessment, applying the same evaluation instinct with a structured rubric and real logged data.
