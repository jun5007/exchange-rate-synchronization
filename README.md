**English** | [한국어](./README.ko.md)

# Forecasting Monthly Industry Returns with Exchange-Rate Sensitivity and Synchronization

[Portfolio / 포트폴리오](https://jun5007.github.io/ko/) · [GitHub profile](https://github.com/jun5007)

**Quick links / 빠른 탐색:** [Overview](#project-overview) · [My contributions](#my-contributions) · [Run](#run-the-public-r-script) · [Repository structure](#repository-structure)

[![R syntax check](https://github.com/jun5007/exchange-rate-synchronization/actions/workflows/ci.yml/badge.svg)](https://github.com/jun5007/exchange-rate-synchronization/actions/workflows/ci.yml)

> Spring 2025 · Four-person team project · Co-authored KSCI Summer Conference paper

## Project Overview

A financial-data research project exploring whether stock-level exchange-rate sensitivity and synchronization between industries could support next-month industry return forecasting.

The central idea connected **exchange-rate sensitivity analysis → stock clustering → cross-industry synchronization analysis → next-month return forecasting** into one research workflow.

## Project Information

| Item | Description |
|---|---|
| Project type | Four-person team project |
| Period | March–June 2025 |
| Area | Financial data analysis · Machine learning · Time-series validation |
| Methods | K-Means · Association analysis (Support/Confidence/Lift) · Random Forest · Walk-Forward Validation |
| Publication | Co-authored paper in KSCI Summer Conference 2025 proceedings |
| Manuscript and presentation | Minsung Lee |
| Original data | Not included in this public repository |

## Research Workflow

```mermaid
flowchart LR
    A["Stock · FX · Foreign ownership data"] --> B["Stock-level FX sensitivity"]
    B --> C["K-Means clustering"]
    A --> D["Monthly industry movements"]
    D --> E["Cross-industry association and synchronization"]
    C --> F["Industry-level predictors"]
    E --> F
    F --> G["Random Forest"]
    G --> H["Next-month industry returns"]
    H --> I["Walk-Forward Validation"]
```

This diagram summarizes the original team's research idea. It does not imply that the current public R script reproduces the complete workflow.

## My Contributions

Team outcomes and my own responsibilities are documented separately.

- Collected assigned stock-price data and preprocessed it in Excel.
- Consolidated stock data with Minju Choo and prepared the exchange-rate data collected by Chanki Hong for analysis.
- Implemented the initial Walk-Forward forecasting prototype while preserving temporal order.
- Co-implemented the final synchronization-aware prediction component with Minsung Lee.
- Wrote analysis visualizations and drafted/reviewed presentation sections on topic selection, motivation, differentiation, and future improvements.
- Minsung Lee wrote and presented the paper. My publication role is **co-author**.

## Methods

| Method | Role in the project |
|---|---|
| K-Means | Grouped stocks using exchange-rate-sensitivity characteristics |
| Association analysis | Explored monthly industry relationships with Support, Confidence, and Lift |
| Random Forest | Applied to next-month industry return forecasting |
| Walk-Forward Validation | Preserved temporal order when training on past data and evaluating the next period |

These were established analysis and machine-learning methods applied to a financial-data problem. The team does not claim to have developed a new algorithm.

## What This Public Repository Contains

This repository is not a public release of every original team artifact. It separates the original project from the current public implementation.

### 1. Original 2025 team project

- Team analysis and presentation/paper work centered on Python and Jupyter.
- Research flow connecting exchange-rate sensitivity, stock clustering, industry synchronization, and return forecasting.
- Team outcomes are shared; my individual contribution is limited to the tasks described above.

### 2. Current public R implementation

- `src/predict_monthly_returns.R` is a separate R implementation prepared for portfolio review.
- It uses a fixed `sector_map` and does not implement the original K-Means clustering stage.
- It does not reproduce the complete original research pipeline.
- The original input data are not included, so historical performance cannot be independently revalidated from this repository.
- Unverified historical improvement figures are not presented as current validated results.

## Data and Reproducibility

The public R script expects this local input file:

```text
data/merged_50stocks_fx_multi.csv
```

Required columns are `종목`, `일자`, `ret`, `fore_chg`, and `USD_ret`. No real data rows are included.

| Check | Current status |
|---|---|
| Data source and redistribution rights | Require confirmation from original team materials |
| Public input data | Not included |
| R code static review | Previously recorded |
| Full run with original input | Not verified |
| Independent revalidation of historical performance | Not verified |

See the [input data contract](data/README.md) and [reproducibility notes](docs/REPRODUCIBILITY.md) for variable definitions and execution conditions.

## Run the Public R Script

Install R and the required packages:

```bash
Rscript requirements.R
```

After confirming permission to reuse the original team data and verifying the variable definitions, place the local-only input file at `data/merged_50stocks_fx_multi.csv`.

```bash
Rscript src/predict_monthly_returns.R
```

The full analysis cannot run without the input data. The repository CI checks R syntax; it does not validate data-driven model performance or a full end-to-end run.

## Publication

Minsung Lee, Chanki Hong, Minju Choo, Seokjun Lee, and Jiyoung Woo, “Forecasting Monthly Industry Returns Using Exchange-Rate Sensitivity-Based Clustering and a Synchronization Index,” *Proceedings of the KSCI Summer Conference 2025*, Vol. 33, No. 2, pp. 959–961, July 2025.

- Role: **Co-author**
- Manuscript and presentation: Minsung Lee
- [Official DBpia record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

## Repository Structure

```text
exchange-rate-synchronization/
├── README.md
├── README.ko.md
├── CHANGELOG.md
├── CITATION.cff
├── requirements.R
├── src/
│   └── predict_monthly_returns.R
├── data/
│   ├── README.md
│   ├── README.ko.md
│   ├── schema.csv
│   └── column_description.md
└── docs/
    ├── PORTFOLIO_SUMMARY.md
    ├── CONTRIBUTIONS.md
    ├── RESEARCH_STORY.md
    └── REPRODUCIBILITY.md
```

## Publication and Licensing Policy

Original market data, internal team materials, the full paper PDF, and derived datasets without confirmed redistribution rights are excluded. No repository-level open-source license is assigned because permission to relicense the team's jointly authored work has not been confirmed. Check author/team permissions and each data provider's terms before reuse.

---

[GitHub Profile](https://github.com/jun5007) · [Portfolio](https://jun5007.github.io/)
