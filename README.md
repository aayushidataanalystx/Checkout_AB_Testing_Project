
# Checkout A/B Testing

## Project Overview
An A/B Testing project to evaluate whether a redesigned checkout page improves user conversion rate and revenue compared to the existing checkout page.

## Business Problem
The business wants to improve its checkout experience and increase the number of users completing purchases.

However, it is unclear whether the redesigned checkout page performs better than the existing version.

## Business Objective
- Compare Control (existing checkout) vs Treatment (redesigned checkout).
- Measure conversion rate, Average Order Value (AOV), and revenue.
- Identify performance differences across devices and visitor types.
- Use statistical testing to support business decisions.

## Dataset
Two datasets were used:

- **assignments.csv:** User ID, experiment group, assignment date, device, and visitor type.
- **orders.csv:** Order ID, user ID, order date, and order value.

## Tools & Technologies
- Python
- Pandas
- SciPy
- Statsmodels
- Jupyter Notebook

## Analysis Performed
- Data cleaning and preparation
- Experiment assignment quality checks
- Data merging using `user_id`
- Conversion rate and revenue analysis
- Average Order Value (AOV) calculation
- Device-wise and visitor-type analysis
- Hypothesis testing and Holm correction

## Key Results

| Metric | Control | Treatment |
|---|---:|---:|
| Conversion Rate | 7.07% | 7.37% |
| Average Order Value | $62.29 | $63.15 |
| Revenue | $48,835.14 | $50,081.88 |

- Conversion rate increased by approximately 4.24% relative lift.
- Revenue increased by approximately 2.55%.
- Overall conversion improvement was not statistically significant (p-value: 0.414).

## Business Solution & Final Decision

**Recommendation: Change & Retest**

- **Desktop:** Consider a controlled rollout of the redesigned checkout.
- **Mobile:** Keep the existing checkout and investigate the conversion decline.
- **Tablet:** Continue testing before making changes.
- **Overall:** Do not roll out the redesigned checkout to all users yet because the overall improvement is not statistically significant.

Run another experiment after addressing device-specific issues and validate the results before a full launch.

## Conclusion
The redesigned checkout showed a positive overall trend in conversion rate and revenue, but there is not enough statistical evidence to confirm an overall improvement.

This analysis helps the business make data-driven decisions instead of relying on assumptions.
