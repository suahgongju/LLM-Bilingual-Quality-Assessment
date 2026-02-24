# LLM Bilingual Quality Assessment Framework

A systematic bilingual (Korean/English) quality evaluation framework for Large Language Models, applied to business and financial domain queries.

## Overview

This project evaluates the response reliability of Claude (Anthropic) and ChatGPT (OpenAI) across 30 domain-specific questions in both Korean and English, producing 60 total evaluation data points per model.

## Evaluation Criteria

| Criterion | Scale | Description |
|-----------|-------|-------------|
| Accuracy | 1–5 | Factual correctness |
| Consistency | 1–5 | Korean/English depth parity |
| Hallucination | 0 or 1 | 1 = None detected |
| Relevance | 1–5 | Addresses the question intent |
| Clarity | 1–5 | Structure and readability |

## Question Categories

- **General Business** (Q1–10): Customer retention, RFM, LTV, A/B testing, cohort analysis
- **Numerical & Statistical** (Q11–20): Gini, AUC, Revenue at Risk, Welch's t-test, feature leakage
- **Domain-Specific** (Q21–30): BigQuery ML, SQL window functions, churn modeling

## Key Findings

| Category | Claude Avg | ChatGPT Avg | Gap |
|----------|-----------|-------------|-----|
| General Business | 20.7 / 21 | 17.2 / 21 | +3.5 |
| Numerical / Statistical | 20.4 / 21 | 16.5 / 21 | +3.9 |
| Domain-Specific | 20.6 / 21 | 15.4 / 21 | +5.2 |
| **Overall** | **20.6 / 21** | **16.8 / 21** | **+3.8** |

## Use-Case Classification Framework

Rather than a simple win/loss comparison, each question was classified by task type:

- **Depth-Critical** → Claude recommended (explanation, reasoning, business context)
- **Either** → Both models adequate (factual, formulaic tasks)
- **Efficiency** → ChatGPT preferred (quick reference, concise lookup)

## Tools

- Claude API · ChatGPT (GPT-4)
- Excel (custom scoring workbook with automated dashboard)
- 5-criteria evaluation rubric
- Use-case classification framework

