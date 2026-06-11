# Public Health Statistics Workflow
*A reproducible public-health analytics portfolio project*

This project demonstrates a reproducible workflow for descriptive public-health statistics, crude group comparisons, age-adjusted regression, forest plot visualization, exploratory interaction analysis, and Quarto-based reporting. It is built to show how spreadsheet-style public-health data can be turned into a transparent, versioned analysis with cautious interpretation and clear visual presentation.

## Quick Links

- [Live Quarto Report](https://makotoy56.github.io/public-health-statistics-workflow/)
- [Main Analysis Notebook](notebooks/generate_public_health_summary_table.ipynb)
- [Quarto Report Source](reports/public_health_summary_report.qmd)
- [Helper Modules](src/)

## What This Demonstrates

- reproducible descriptive epidemiology workflow
- public-health threshold analysis
- crude and age-adjusted comparisons
- age-adjusted linear and logistic regression
- forest plot visualization
- exploratory sex-by-age interaction analysis
- Quarto reporting and GitHub Pages deployment
- Git and GitHub reproducibility practices

## Dataset Snapshot

- 845 participants total
- 437 Male and 408 Female participants
- four broad age groups
- continuous cardiometabolic, dietary, and urinary sodium measures
- binary public-health cutoff indicators
- local workbook excluded from Git

## Methods At A Glance

| Analysis | Purpose |
| --- | --- |
| Descriptive Statistics | Summarize participant characteristics and public-health measures |
| Age Adjustment | Account for broad age-group differences in sex-associated comparisons |
| Linear Regression | Evaluate continuous outcomes after categorical age-group adjustment |
| Logistic Regression | Evaluate binary public-health cutoff indicators after categorical age-group adjustment |
| Forest Plots | Visualize adjusted effect estimates and uncertainty across outcomes |

## Executive Summary

- The analytic sample included 845 participants, with 437 Male and 408 Female participants.
- Age-group composition is shown by sex to provide context for later age-adjusted analyses.
- Crude comparisons showed sex-associated differences across selected cardiometabolic, dietary, and urinary sodium indicators.
- Age-adjusted models provided a sensitivity analysis by accounting for categorical age group.
- Standardized forest plots make continuous outcomes comparable across different measurement scales.
- Exploratory sex-by-age interaction analysis was used as a subgroup-pattern check, not as confirmatory evidence.
- The analysis combines crude comparisons, age-adjusted regression, and exploratory interaction checks within a reproducible public-health workflow.
- Findings are descriptive and should not be interpreted causally.

## Skills Demonstrated

- Python
- Pandas
- Statistical analysis
- Linear regression
- Logistic regression
- Epidemiology
- Biostatistics
- Data visualization
- Jupyter Notebook
- Quarto
- GitHub Actions
- GitHub Pages
- Reproducible research

## Workflow Overview

This project follows a spreadsheet-to-reproducible-report workflow:

1. Load a local educational public-health workbook.
2. Prepare analysis variables and public-health cutoff indicators.
3. Summarize participant characteristics and crude group comparisons.
4. Run age-adjusted linear and logistic regression models.
5. Visualize adjusted estimates with forest plots.
6. Render the Quarto report and publish it through GitHub Pages.

<img src="docs/figures/workflow_diagram.svg" alt="Workflow overview" width="900">

## Why This Project Matters

Public-health analyses are often first explored in spreadsheets, but the workflow becomes more defensible when the data preparation, statistical testing, modeling, and reporting are all reproducible. This project shows that transition in a compact form: the notebook documents the analytical steps, the Quarto report packages the results for presentation, and Git keeps the code and report source under version control.

The focus is interpretability rather than prediction. The comparisons are framed as descriptive observations and sensitivity analyses, with uncertainty shown explicitly through confidence intervals and forest plots.

## Representative Results

These curated previews are intentionally tracked in `docs/figures/` for the README. The full-resolution analysis figures remain under ignored output paths and are documented in the notebook and Quarto report.

### Figure 4. Prevalence Above Cutoff Values by Sex

<img src="docs/figures/fig4_preview.png" alt="Cutoff prevalence by sex preview" width="900">

This crude figure compares public-health cutoff prevalence between Male and Female participants on a common percentage scale. It is visually intuitive because it shows threshold-based differences directly, without age adjustment, so it should be read as an unadjusted summary.

### Figure 7. Exploratory Sex-by-Age Interaction

<img src="docs/figures/fig7_preview.png" alt="Sex-by-age interaction preview" width="900">

This exploratory figure checks whether sex-associated patterns vary across age groups. It is a secondary subgroup-heterogeneity view, not a primary inferential result, and it should be interpreted cautiously alongside the forest plots.

## Technical Snapshot

| Area | Summary |
| --- | --- |
| Data | Local workbook, excluded from Git |
| Design | Descriptive public-health statistics workflow |
| Primary comparisons | Male vs Female |
| Adjustment | Categorical age group |
| Models | Linear regression and logistic regression |
| Reporting | Jupyter notebook and Quarto HTML report |
| Tools | Python, pandas, scipy, statsmodels, matplotlib, openpyxl, Quarto |

## Statistical Methods

- Descriptive statistics: means, standard deviations, medians, interquartile ranges, and percentages
- Mann-Whitney U tests for crude continuous comparisons
- Chi-square tests for crude categorical and binary comparisons
- Age-adjusted linear regression for continuous outcomes
- Age-adjusted logistic regression for binary cutoff outcomes
- Exploratory sex-by-age interaction models to assess possible subgroup heterogeneity

The Quarto report includes the age-adjusted forest plots for the continuous and binary outcomes. See the report source for the full presentation of those model-based figures.

## Data Provenance And Governance

This project uses a local educational public-health statistics workbook supplied outside the repository.

The workbook contains anonymized participant-level variables used for methods demonstration, including sex, age group, cardiometabolic measures, dietary indicators, urinary sodium measures, and derived public-health cutoff indicators.

The raw workbook is not redistributed in this repository because redistribution rights and original source terms are not documented here.

No PHI, clinical source records, credentials, or restricted datasets are included.

The repository provides the analysis code, report source, curated portfolio figures, and reproducibility documentation needed to review the workflow.

## Reproducibility

- Raw data are excluded from Git.
- Generated outputs are ignored.
- Curated README preview figures are intentionally tracked under `docs/figures/`.
- The Quarto report is deployed with GitHub Actions to GitHub Pages.
- The notebook remains the main analysis workspace, while the Quarto report is the presentation layer.
- Python dependencies are managed with `uv` using `pyproject.toml`, `uv.lock`, and Python 3.12.

For complete environment and reproducibility details, see [REPRODUCIBILITY.md](REPRODUCIBILITY.md).

## Local Setup With uv

Install [uv](https://docs.astral.sh/uv/) if it is not already available, then create or sync the project environment from the lockfile:

```bash
uv sync
```

The repository includes `.python-version` with Python 3.12. The local `.venv/` directory is ignored by Git and can be reused by uv.

To run the main notebook:

```bash
uv run jupyter notebook notebooks/generate_public_health_summary_table.ipynb
```

To execute the notebook non-interactively without changing tracked outputs:

```bash
uv run jupyter nbconvert --to notebook --execute notebooks/generate_public_health_summary_table.ipynb --output /tmp/public_health_summary_validation.ipynb
```

To render the Quarto report locally:

```bash
mkdir -p _site
quarto render reports/public_health_summary_report.qmd --output-dir ../_site
```

The Quarto report currently has code execution disabled and reuses generated figures and tables from the notebook workflow.

## Explore The Project

- [Main notebook](notebooks/generate_public_health_summary_table.ipynb)
- [Quarto report source](reports/public_health_summary_report.qmd)
- [Live report](https://makotoy56.github.io/public-health-statistics-workflow/)
- [Helper modules](src/)

GitHub Pages must be enabled from repository Settings > Pages > Build and deployment > GitHub Actions.

## Project Structure

The repository is organized so reviewers can quickly separate the portfolio summary, analysis workspace, report source, and deployed presentation.

- `README.md` summarizes the project, skills, analytic takeaways, and curated visual previews.
- `notebooks/` contains the main reproducible analysis notebook.
- `reports/` contains the Quarto report source used for the full HTML presentation.
- `docs/` stores tracked portfolio assets, including README preview figures.
- GitHub Pages deployment publishes the rendered Quarto report through the GitHub Actions workflow.

```text
.
├── .github/
│   └── workflows/
│       └── publish-quarto.yml
├── data/                     # local workbook, ignored
├── docs/
│   └── figures/
├── notebooks/
│   └── generate_public_health_summary_table.ipynb
├── outputs/                  # generated files, ignored
├── reports/
│   └── public_health_summary_report.qmd
├── src/
├── pyproject.toml
├── uv.lock
├── README.md
└── requirements.txt
```

## Notes on Data

Keep the local workbook under `data/` and out of Git. The repository is structured so the analysis can be rerun locally without tracking the underlying raw data or generated outputs.
