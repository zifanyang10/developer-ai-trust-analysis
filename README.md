# AI Use and Trust: Does Developer Experience Make a Difference?

This project examines how developer experience is associated with trust in AI tools using the 2025 Stack Overflow Developer Survey.

## Research Goals

The project aims to replicate the AI trust model from D'Silva (2026) and explore whether the findings hold when using different model specifications, including the original five-level trust scale, broader developer groups, and additional control variables.

## Current Progress

- [x] Data exploration and variable selection
- [x] Data cleaning and quality checks
- [x] Missing data analysis
- [x] Replication of the original logistic regression model
- [x] Ordinal logistic regression
- [ ] Additional covariates and developer groups
- [ ] Nonlinear effects and interactions
- [ ] Multilevel modeling
- [ ] Model evaluation and sensitivity analysis

## Replication Results

The AI trust model reported in Table 4 of D'Silva (2026) was successfully replicated.

| Predictor | Published OR | Replicated OR |
|---|---:|---:|
| Professional status | 0.51 | 0.51 |
| AI use frequency | 2.05 | 2.05 |
| Years of coding | 0.95 | 0.95 |
| Work experience | 1.06 | 1.06 |

Sample size: 25,550

McFadden's pseudo-R²: 0.129

In-sample AUC: 0.736

One interesting finding is that coding experience and work experience show opposite associations with AI trust. The next stage of this project will explore these relationships further.

## Ordinal Regression and Robustness Checks

The ordinal logistic regression uses the same analytical sample (N = 25,550) and predictors as the binary replication model.

| Predictor | Binary OR | Ordinal OR |
|---|---:|---:|
| Professional status | 0.510 | 0.429 |
| AI use | 2.051 | 2.003 |
| Years of coding | 0.949 | 0.948 |
| Work experience | 1.055 | 1.058 |

All four predictors retained their original coefficient directions. Coding experience and work experience continued to show opposite associations with AI trust.

The mean absolute difference between the two models' in-sample predicted trust probabilities was approximately 0.5 percentage points.

Exploratory proportional odds diagnostics showed relatively stable experience coefficients across the four trust thresholds, while professional status exhibited greater variation.

## Data Source

2025 Stack Overflow Developer Survey

https://survey.stackoverflow.co/2025/

## Reference

D'Silva, N. (2026). Using AI, Doubting AI: Developer Mental Models and Trust in AI-Assisted Software Work. International Journal of Human–Computer Interaction.

https://doi.org/10.1080/10447318.2026.2743445

## Project Status

Work in progress. The original model replication and ordinal robustness analysis are complete. The next stage examines the contrasting associations of coding and work experience with AI trust, broader developer groups, and additional covariates.

## Analysis Notebook

[AI_Trust_Analysis.ipynb](AI_Trust_Analysis.ipynb)
