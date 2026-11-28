# Analyzing Ad Spend, Channel Performance, and User Engagement in Digital Marketing Campaigns

INF-604 Data Analysis — Final Project

## Team Members & Contributions

| Member Name | Assigned Scope | Specific Contributions |
| :--- | :--- | :--- |
| **Chhay Chanboromey** | **Part A:** Data Understanding & Preprocessing<br>**Part C:** Regression Modeling | • Audited column types and data quality across 72,612 records, handled missing values and logical `clicks > impressions` anomalies, and engineered `log_clicks` and temporal features.<br>• Built leakage-free preprocessing pipelines with group-aware train/test splitting (`campaign_item_id`) and trained/tuned baseline and regression models. |
| **Tak Sreytim** | **Part B:** Exploratory Data Analysis<br>**Part C:** Evaluation & Error Analysis | • Conducted univariate and bivariate distributions, compared business KPIs across ad services, channels, and markets, and executed correlation and statistical hypothesis tests.<br>• Evaluated regression models on `log_clicks` using RMSE, conducted residual/error analysis, and interpreted feature importance. |
| **Joint Contribution** | **Project Setup & Part D:** Conclusions | • Formulated the five research questions, synthesized answers from the analysis and models, wrote business recommendations, limitations, and future work, and compiled the final report. |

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

## Key Highlights

* **Data Reliability:** The raw dataset contains structural missingness (100% empty reach columns), redundant currency fields, and rare logical anomalies (`clicks > impressions`), all resolved prior to analysis without data leakage.
* **Platform & Engagement Patterns:** Ad services and channels exhibit significant differences in click-through rate (CTR) and cost efficiency, while delivery volume (`impressions` and `media_cost_usd`) serves as the primary driver of click volume.
* **Predictive Modeling:** Modeling `log_clicks` with group-aware splitting (`campaign_item_id`) prevents campaign-level data leakage, with tree-based ensemble models outperforming linear and mean baselines on test RMSE.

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

[Marketing Campaign Dataset](https://www.kaggle.com/datasets/rahulchavan99/marketing-campaign-dataset) on Kaggle (`rahulchavan99/marketing-campaign-dataset`).