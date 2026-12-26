# When Gerrymandering Backfires

**Mark Rappaport**  
Georgetown University | M.S. in Data Science & Analytics  
Introduction to Data Science | Fall 2026

## Project Overview

This project investigates the effects of partisan redistricting on congressional election outcomes, focusing on how electoral swings can weaken or reverse partisan advantages. Motivated by the results of the 2026 midterm elections, the analysis examines district competitiveness, electoral asymmetry, and the vulnerability of congressional maps under different electoral conditions.

The project integrates historical election results, demographic data, and congressional district boundaries to explore these relationships using statistical analysis, machine learning, and geospatial analysis in Python.

## Research Questions

- How do partisan advantages in congressional maps emerge, persist, and reverse?
- Why are certain congressional maps more vulnerable to electoral swings than others?
- What electoral, demographic, and geographic characteristics are associated with district competitiveness?
- At what levels of electoral swing do partisan advantages begin to break down?

## Project Website

[View the full analysis and findings](https://mrappaport03.github.io/gerrymandering_backfires/)

## Data Sources

- 2020 and 2024 presidential election results
- 2026 congressional election results
- U.S. Census Bureau demographic data
- Congressional district boundaries
- Natural Earth geographic datasets

Additional information on data sources, processed datasets, feature engineering, and data availability can be found in the [Data README](data/README.md).

## Analytical Methodology

- **Data Collection and Cleaning:** Collected, cleaned, and merged electoral, demographic, and geographic datasets.
- **Exploratory Data Analysis:** Examined distributions, relationships, electoral trends, and district characteristics.
- **Dimensionality Reduction:** Applied Principal Component Analysis (PCA) and t-SNE to explore patterns across congressional districts.
- **Unsupervised Learning:** Applied clustering techniques to identify groups of districts with similar characteristics.
- **Supervised Learning:** Developed regression and classification models to examine electoral margins and district competitiveness.
- **Partisan Analysis:** Evaluated representation gaps, efficiency gaps, mean–median differences, and electoral asymmetry.
- **Uniform Swing Analysis:** Modeled changes in congressional seat outcomes under different electoral scenarios.
- **Spatial Analysis and Visualization:** Created geographic and statistical visualizations of congressional district characteristics and election outcomes.

## Key Findings

- Partisan redistricting advantages can persist even in unfavorable electoral environments.
- More ambitious partisan maps may be particularly vulnerable to substantial electoral swings.
- The resilience of congressional maps varies considerably across states.
- Evaluating congressional maps across multiple electoral scenarios provides greater insight than examining a single election outcome.

## Repository Structure

| Directory or File | Description |
|---|---|
| `data/raw/` | Original source datasets |
| `data/processed/` | Cleaned, merged, and transformed datasets |
| `data/processed/feature/` | Feature-engineered datasets |
| `technical/` | Data collection, cleaning, and analytical notebooks |
| `images/` | Generated figures and visualizations |
| `report.qmd` | Research analysis and findings |
| `references.bib` | Research and data source citations |

## Reproducibility

The technical notebooks document the procedures used for data collection, cleaning, feature engineering, statistical analysis, and machine learning.

The individual notebooks are organized by analytical method for ease of navigation and may depend on variables created in earlier stages of the analytical workflow. The [comprehensive analysis notebook](technical/full-analysis.ipynb) consolidates these analytical procedures into a single notebook.

Data collection and preparation procedures are documented separately in the relevant technical notebooks.

Instructions for downloading excluded datasets and accessing compressed files are provided in the [Data README](data/README.md).

## Technologies

Python · pandas · NumPy · scikit-learn · GeoPandas · Matplotlib · Quarto · Git/GitHub

## AI Attribution

AI-assisted development and analysis are documented in the [LLM Usage Disclosure](technical/llm-usage.qmd).