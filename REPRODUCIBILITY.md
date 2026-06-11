# Reproducibility and Analytical Environment

## Project Purpose

This project is a reproducible public-health statistics workflow that describes sex-associated differences in cardiometabolic, dietary, and urinary sodium measures, then evaluates whether selected contrasts persist after categorical age-group adjustment.

The analytical purpose is to demonstrate spreadsheet-to-reproducible-analysis translation, descriptive epidemiology, crude group comparisons, age-adjusted linear and logistic regression, forest plot visualization, exploratory sex-by-age interaction checks, and Quarto-based reporting. The findings are descriptive and should not be interpreted causally.

## Data Source

This project uses a local educational public-health statistics workbook supplied outside the repository.

The workbook contains anonymized participant-level variables used for methods demonstration, including sex, age group, cardiometabolic measures, dietary indicators, urinary sodium measures, and derived public-health cutoff indicators.

The raw workbook is excluded from Git. Generated outputs under `outputs/` are also excluded from Git. Curated preview figures under `docs/figures/` are tracked for the README and Quarto report.

## Analytical Workflow

The workflow is organized as a compact descriptive epidemiology pipeline:

1. **Data loading and preparation**: the local workbook is read and analysis variables are prepared in the notebook.
   - `notebooks/generate_public_health_summary_table.ipynb`
2. **Descriptive summary**: continuous variables are summarized with means, standard deviations, medians, and interquartile ranges; categorical and binary variables are summarized with percentages.
   - `src/summary_stats.py`
3. **Crude group comparisons**: Male vs Female comparisons use Mann-Whitney U tests for continuous outcomes and chi-square tests for categorical or binary outcomes.
   - `notebooks/generate_public_health_summary_table.ipynb`
4. **Age-adjusted sensitivity analysis**: continuous outcomes are modeled with age-adjusted linear regression and binary cutoff outcomes are modeled with age-adjusted logistic regression.
   - `notebooks/generate_public_health_summary_table.ipynb`
5. **Exploratory interaction checks**: sex-by-age interaction patterns are visualized as subgroup-pattern checks.
   - `notebooks/generate_public_health_summary_table.ipynb`
6. **Excel and figure outputs**: summary tables and figures are generated locally under ignored output paths, while curated report previews are tracked under `docs/figures/`.
   - `src/excel_export.py`
   - `src/plotting.py`
7. **Reporting**: the stakeholder-facing report is authored in Quarto.
   - `reports/public_health_summary_report.qmd`
   - `.github/workflows/publish-quarto.yml`

## Environment Summary

- **Python environment**: Analyses are managed with `uv` using `pyproject.toml`, `uv.lock`, and Python 3.12. Project dependencies were converted from `requirements.txt` and include pandas, NumPy, SciPy, statsmodels, matplotlib, openpyxl, Jupyter, ipykernel, and nbconvert.
- **SAS version**: not applicable; this project does not include a SAS workflow.
- **Quarto version**: 1.9.38 detected locally with `quarto --version`. The GitHub Actions workflow installs Quarto using `quarto-dev/quarto-actions/setup@v2`.
- **Version control**: Git/GitHub are used for code, documentation, notebook source, report source, curated figures, and GitHub Pages deployment configuration.

## Major Analytical Libraries

The project dependency file and helper modules indicate use of:

- pandas
- NumPy
- SciPy
- matplotlib
- statsmodels
- openpyxl
- Jupyter
- ipykernel
- nbconvert

## AI-Assisted Development

This project was developed using an AI-assisted workflow that included ChatGPT and Codex. These tools were used for implementation support, debugging assistance, code review, documentation refinement, and workflow iteration. Final workflow design, analytical decisions, statistical interpretation, quality control, and reporting remained under investigator review.

## Complete Dependency Specification

The project includes `pyproject.toml` and `uv.lock` for uv-based dependency management. The original dependency list was converted from `requirements.txt`.

```text
pandas
numpy
scipy
matplotlib
openpyxl
jupyter
ipykernel
nbconvert
statsmodels
```

## Reproduction Steps

1. Place the project workbook in the expected local `data/` location. The raw workbook is not tracked in Git.
2. Install uv if needed, then sync the project environment:

   ```bash
   uv sync
   ```

3. Run the analysis notebook:

   ```bash
   uv run jupyter notebook notebooks/generate_public_health_summary_table.ipynb
   ```

   To execute the notebook non-interactively without changing tracked outputs:

   ```bash
   uv run jupyter nbconvert --to notebook --execute notebooks/generate_public_health_summary_table.ipynb --output /tmp/public_health_summary_validation.ipynb
   ```

4. Confirm that local generated tables and figures are written under ignored output paths such as `outputs/`, and that curated preview figures for the README/report are available under `docs/figures/`.
5. Render the Quarto report:

   ```bash
   mkdir -p _site
   quarto render reports/public_health_summary_report.qmd --output-dir ../_site
   ```

6. Review the rendered report at `_site/public_health_summary_report.html`, or use the GitHub Actions workflow in `.github/workflows/publish-quarto.yml` for GitHub Pages deployment.
