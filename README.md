# Marketing Campaign & Customer Analytics

[Русская версия](./README_RU.md)

## Project Overview

An educational marketing analytics project exploring advertising engagement, conversion behavior, customer segmentation and personalized ad recommendations.

## Executive Summary

The original analysis identifies a drop-off between engagement and purchase in the studied interaction path. The project explores potential differences in customer behavior across Facebook and Instagram. The current funnel and segmentation outputs require recalculation after methodological corrections; the data alone does not establish why customers do not purchase.

## Tech Stack & Skills

- **SQL (MS SQL Server):** joins, CTEs, window functions, conditional aggregation.
- **Python:** pandas, NumPy, scikit-learn, SQLAlchemy.
- **Power BI:** campaign metrics, conversion funnels and customer segmentation.

## Dataset

The project uses advertising campaign data from Kaggle, with users, ads, campaigns and events. The repository includes supporting CSV tables, but the original event dataset (`ad_events.csv`) is not included in usable form. Reproduction requires the original Kaggle event data.

[Data folder](./Data)

## Project Workflow

### 1. Campaign Performance

Calculate click-through rate (CTR), user conversion rate (CVR) and engagement rate (ER). Compare advertising performance across platforms.

### 2. Funnel & Customer Segmentation

Explore the Impression → Click → Like → Purchase interaction sequence and segment users by recency, interaction frequency and weighted engagement. The engagement score replaces the monetary component of traditional RFM. A like is not a necessary step in every purchase journey.

[SQL scripts](./SQL)

### 3. Personalization

Explore content-based recommendations using TF-IDF and cosine similarity between user interests and ad targeting categories, with historical conversion and behavioral scores. The current implementation is an experimental ranking model, not an evaluated production recommender.

[Personalization notebook](./Python/personalization.ipynb)

### 4. Marketing Attribution

Explore last-touch, linear, time-decay, position-based and Markov-chain attribution using reconstructed conversion paths and Monte Carlo simulation. The models are exploratory; chronological ordering and removal effects require validation before interpreting channel contributions.

[Attribution notebook](./Python/atribution.ipynb)

## Power BI Dashboard

![Marketing analytics dashboard](./BI/dashboard_screen.png)

[Download Power BI report](./BI/dashboard.pbix)

## Business Recommendations

- Investigate conversion barriers through landing-page and checkout analysis.
- Test targeted offers using customer segments and interest-based recommendations.
- Validate attribution estimates and incremental conversion impact before reallocating marketing budgets.

[Original analytical report](./AD-Campaigns-Analysis-Report.docx)

## Limitations

The original event dataset is missing from this repository. Historical dashboard outputs have not been recalculated after identified scoring and funnel issues. User engagement and conversion associations do not demonstrate causal advertising effects. Recommendation and attribution methods require further validation.
