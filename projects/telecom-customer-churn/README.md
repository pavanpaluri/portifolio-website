# Telecom Customer Churn Analysis

A guided data analytics capstone completed as part of DeepLearning.AI's Data Analytics coursework. This case study summarizes my spreadsheet analysis of telecom customer cancellations and identifies segments worth investigating for retention.

## Business question

Which customer segments show higher cancellation risk, and where could a telecom provider prioritize retention efforts?

## Tools and methods

- Google Sheets: spreadsheet formulas, conditional counts, pivot tables and charts
- Exploratory analysis of customer status, contract type, promotional offers, online security and reported churn reasons
- Segment comparisons using counts and percentages

## Key metrics

| Metric | Result |
| --- | ---: |
| Customers analyzed | 7,043 |
| Churned | 1,869 |
| Stayed | 4,720 |
| Joined | 454 |
| Overall churn rate | 26.54% |

Churn rate is calculated as churned customers divided by all customer records. Joined customers are included in that denominator.

## Findings

### Promotional offers

| Offer | Customers | Churned | Churn rate |
| --- | ---: | ---: | ---: |
| None | 3,877 | 1,051 | 27.11% |
| Offer A | 520 | 35 | 6.73% |
| Offer B | 824 | 101 | 12.26% |
| Offer C | 415 | 95 | 22.89% |
| Offer D | 602 | 161 | 26.74% |
| Offer E | 805 | 426 | 52.92% |
| **Total** | **7,043** | **1,869** | **26.54%** |

![Churn rate by offer, including the overall 26.54% benchmark](offer_churn_chart.svg)

Offer E had the highest observed churn rate (52.92%). Offer A had the lowest (6.73%). These are descriptive comparisons, not evidence that the promotional offers caused churn.

### Contract type

| Contract | Churned customers | Share of all churned customers |
| --- | ---: | ---: |
| Month-to-month | 1,655 | 88.55% |
| One year | 166 | 8.88% |
| Two years | 48 | 2.57% |

![Share of churned customers by contract type](contract_churn_chart.svg)

Month-to-month customers accounted for the largest share of churned customers. These values are churn counts and shares of churned records; they are not contract-specific churn rates.

### Online security and reported reasons

- Among churned customers, 1,461 had no online security and 295 had online security. These counts do not cover every churned record, so the remaining statuses should be checked before drawing conclusions.
- Competitor devices, competitor offers and support staff attitude were prominent reported churn reasons.

## Recommendations

1. Investigate Offer E retention and whether the offer is concentrated among already high-risk customers.
2. Test targeted retention incentives for month-to-month customers.
3. Review support quality and competitor-related cancellation feedback.
4. Compare segment-level churn rates and control for relevant factors before making causal claims.

## Supporting summary tables

- [Churn by offer (CSV)](offer_churn_summary.csv)
- [Churn by contract (CSV)](contract_churn_summary.csv)

These files contain only aggregate results transcribed from the recorded analysis. The charts above were prepared from those aggregate tables for the portfolio; they are not screenshots from the original course workbook.

## Scope and reproducibility

This is a guided spreadsheet course project, not a deployed predictive model or an independent industry engagement. The figures above summarize recorded aggregate analysis results. The original workbook and customer-level course dataset are not included in this case study; no customer identifiers or course materials are redistributed.

## Author

Pavankalyan Paluri | M.Tech Computer Science and Technology | Entry-level data analytics

[LinkedIn](https://www.linkedin.com/in/pavankalyan-paluri/) · [GitHub](https://github.com/pavanpaluri)
