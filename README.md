# AI Use and Trust: Does Developer Experience Make a Difference?

CSS 211 Final Project | UC San Diego | Fall 2026

## Overview

This project examines how developer experience relates to trust in AI tools using the 2025 Stack Overflow Developer Survey.

I replicate the AI trust model from D'Silva (2026) and extend the analysis to explore why coding experience and professional work experience show different associations with AI trust.

## Research Questions

- Can the original AI trust model be reproduced?
- How do coding experience and work experience relate to AI trust when examined separately and together?
- Do these findings change across developer groups and after adding demographic variables?
- Does work experience moderate the association between AI use and trust?

## Key Findings

- Successfully replicated the original logistic regression model using 25,550 respondents.
- Coding experience and professional work experience showed opposite associations with AI trust when included together.
- When both experience measures increased together, the estimated association with trust was small.
- The negative association between coding experience and trust remained after accounting for developer status, age, education, and AI use.
- The interaction analysis provided some evidence of moderation by work experience, although the improvement in model fit was limited.
- The original coefficient directions remained consistent after including random intercepts for country and job role.

## Methods

- Binary logistic regression
- Ordinal logistic regression
- Multicollinearity and proportional odds diagnostics
- Experience variable reparameterization
- Data cleaning sensitivity analysis
- Interaction analysis
- Bayesian mixed-effects logistic regression

## Dataset

2025 Stack Overflow Developer Survey

The original response file contains 49,191 observations and 172 variables.

Source: https://survey.stackoverflow.co/2025/

The raw data are not included in this repository. See [data/README.md](data/README.md) for download instructions.

## Analysis Notebook

[AI_Trust_Analysis.ipynb](AI_Trust_Analysis.ipynb)

The notebook contains the complete analysis, code, results, figures, discussion, and limitations.

## Reproducing the Analysis

1. Clone this repository.
2. Download the survey data and follow the instructions in `data/README.md`.
3. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `AI_Trust_Analysis.ipynb` in VS Code or a Jupyter environment.
5. Run all cells from top to bottom.

The analysis was conducted using Python 3.12.16.

## Reference

D'Silva, N. (2026). Using AI, doubting AI: Developer mental models and trust in AI-assisted software work. *International Journal of Human–Computer Interaction*.

https://doi.org/10.1080/10447318.2026.2743445

Additional references are provided in the notebook.