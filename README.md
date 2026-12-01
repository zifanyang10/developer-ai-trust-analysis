# AI Use and Trust: Does Developer Experience Make a Difference?

This project looks at how developer experience relates to trust in AI tools using the 2025 Stack Overflow Developer Survey.

## Research Goals

I started this project by replicating the AI trust model from D'Silva (2026). I then wanted to see whether the results would change if I kept the original five levels of trust, included other types of developers, and added more control variables.

I am particularly interested in how coding experience and professional work experience relate to AI trust and why these two measures of experience show different patterns.

## Current Progress

- [x] Data exploration and variable selection
- [x] Data cleaning and quality checks
- [x] Missing data analysis
- [x] Replication of the original logistic regression model
- [x] Ordinal logistic regression
- [x] Experience correlation and multicollinearity diagnostics
- [x] Separate and joint experience models
- [x] Experience gap analysis
- [x] Sensitivity to data cleaning
- [ ] Additional covariates and developer groups
- [ ] Nonlinear effects and interactions
- [ ] Multilevel modeling
- [ ] Out-of-sample model evaluation

## Replication Results

I was able to replicate the AI trust model reported in Table 4 of D'Silva (2026).

| Predictor | Published OR | Replicated OR |
|---|---:|---:|
| Professional status | 0.51 | 0.51 |
| AI use frequency | 2.05 | 2.05 |
| Years of coding | 0.95 | 0.95 |
| Work experience | 1.06 | 1.06 |

- Sample size: 25,550
- McFadden's pseudo-R²: 0.129
- In-sample AUC: 0.736

What stood out to me was that coding experience and work experience had opposite associations with AI trust. I wanted to look more closely at this result.

## Ordinal Regression and Robustness Checks

Instead of grouping the five trust levels into two categories, I fitted an ordinal logistic regression using the same sample and predictors.

| Predictor | Binary OR | Ordinal OR |
|---|---:|---:|
| Professional status | 0.510 | 0.429 |
| AI use | 2.051 | 2.003 |
| Years of coding | 0.949 | 0.948 |
| Work experience | 1.055 | 1.058 |

The direction of each coefficient stayed the same. Coding experience was still negatively associated with AI trust, while work experience was positively associated with it.

I also compared the predicted probabilities of trust from the two models. On average, they differed by about 0.5 percentage points on the same sample.

To check the proportional odds assumption, I fitted four separate binary logistic regression models using different trust thresholds. The experience coefficients were fairly consistent across the four models, but the coefficient for professional status varied more.

## Developer Experience Analysis

Coding experience and work experience were strongly correlated (r = 0.881). I wanted to see what would happen if I included them separately rather than together.

| Predictor | Coding only | Work only | Both |
|---|---:|---:|---:|
| Years of coding | -0.0068 | — | -0.0531 |
| Work experience | — | 0.0053 | 0.0561 |

All three models controlled for professional status and AI use and used the same sample.

Both experience coefficients were relatively small when the variables were included separately. However, their magnitudes increased considerably when both variables were included in the same model.

The model with both experience variables also had the lowest AIC and BIC. Their VIF values were 4.804 and 4.632, respectively, so multicollinearity is still something to keep in mind.

### Experience Gap

This made me wonder whether the difference between coding experience and work experience might be more informative than either measure alone.

I created a variable called `ExperienceGap`:

`ExperienceGap = YearsCode - WorkExp`

I then replaced coding experience with this new variable while keeping work experience in the model. This is another way of expressing the original model rather than adding new information.

A larger experience gap was associated with lower AI trust when work experience, professional status, and AI use were held constant. When coding and work experience increased together, the association was much smaller.

### Sensitivity to Data Cleaning

I repeated the experience gap analysis using the data cleaning rules established earlier in the notebook.

| | Original | Cleaned |
|---|---:|---:|
| Sample size | 25,550 | 25,529 |
| ExperienceGap coefficient | -0.0531 | -0.0553 |
| WorkExp coefficient | 0.0030 | 0.0030 |

The cleaning process removed 21 respondents with potentially invalid experience values. The main results changed very little.

I will use the cleaned dataset for the remaining analyses.

## Data Source

2025 Stack Overflow Developer Survey

https://survey.stackoverflow.co/2025/

## Reference

D'Silva, N. (2026). Using AI, Doubting AI: Developer Mental Models and Trust in AI-Assisted Software Work. *International Journal of Human–Computer Interaction*.

https://doi.org/10.1080/10447318.2026.2743445

## Project Status

Work in progress. The replication, ordinal regression, and initial experience analysis are complete.

Next, I plan to include other developer groups and examine whether the results change after adding more control variables. I will also explore interactions, nonlinear relationships, and differences across countries.

## Analysis Notebook

[AI_Trust_Analysis.ipynb](AI_Trust_Analysis.ipynb)