# Analyzing Ad Spend, Channel Performance, and User Engagement in Digital Marketing Campaigns

INF-604 Data Analysis — Final Project

Team members: Tak Sreytim, Chhay Chanboromey

## Overview

An end-to-end analysis of the paid advertising of an online jewelry retailer: 72,612 daily
delivery records (impressions, clicks, media cost) across three ad services, five channels
and several markets, from May to December 2022.

The project answers five questions:

1. Is the campaign data reliable enough to be analyzed?
2. Do ad services and channels differ in clicks, click-through rate or cost?
3. Does the weekend change engagement?
4. Which factors are most strongly related to the number of clicks?
5. How accurately can clicks be predicted, and what drives the prediction?

## Repository structure

```
data/
  Marketing campaign dataset.csv    raw data (never modified)
notebooks/
  analysis.ipynb                    the full analysis, with all outputs saved
requirements.txt                    Python packages
```

## The notebook

| Part | Content |
|---|---|
| A. Data understanding and preprocessing | Column types, data quality audit, missing values, cleaning, outliers, feature engineering |
| B. Exploratory data analysis | Univariate and bivariate analysis, business KPIs, correlation, hypothesis tests |
| C. Modeling | Regression of clicks: baselines, tuned models, evaluation, error analysis, feature importance |
| D. Conclusions | Answers to the questions, business recommendations, limitations, future work |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

Run all cells from top to bottom. The notebook reads the raw CSV with a relative path, so it
must be opened from the `notebooks/` folder. A full run takes about three minutes; random
seeds are fixed, so the results are reproducible.

## Dataset

Marketing Campaign Dataset, Kaggle (`rahulchavan99/marketing-campaign-dataset`).
