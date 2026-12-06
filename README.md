# Marketing Campaign A/B Test Analysis

**Did the new ad actually drive more purchases, or was it just luck?**
A statistical analysis of a marketing A/B test comparing a new ad (test group) against a Public Service Announcement (control group).

## Business Problem
The marketing team ran two campaigns for one product. Raw conversion counts aren't enough: we need to show the difference is **statistically significant at the 95% confidence level** before recommending a rollout.

## Dataset
[Marketing A/B Testing, Kaggle (faviovaz)](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)

| Group | Users | Conversions | Conversion rate |
|---|---|---|---|
| Test (`ad`) | 564,577 | 14,423 | 2.55% |
| Control (`psa`) | 23,524 | 420 | 1.79% |

## Approach
1. Data inspection and conversion rate per group
2. **Two-proportion Z-test** (H0: p_ad = p_psa, H1: p_ad > p_psa), alpha = 0.05
3. **Chi-Square test** as a cross-check (Z² = χ² for a 2x2 table)
4. Absolute and relative **lift** with 95% confidence intervals (Wald, Newcombe, delta method)
5. Validity checks: expected counts, statistical power, randomisation sanity check
6. **Bonus:** projected extra customers from a 100% rollout + illustrative revenue

## Key Results
| Metric | Value |
|---|---|
| Absolute lift | +0.77 percentage points (95% CI ≈ 0.59 to 0.94) |
| Relative lift | ≈ +43% (95% CI ≈ 30% to 58%) |
| Z-statistic | ≈ 7.37 |
| p-value | ≈ 1.7e-13 (two-sided) |
| Extra customers at 100% rollout | ≈ 4,500 (95% CI ≈ 3,500 to 5,500) |

**Conclusion:** p ≪ 0.05, so we reject the null hypothesis. The uplift is real, not luck.

![Lift and significance](images/lift_and_significance_charts.png)
![Projected extra customers](images/projected_extra_customers.png)

## Limitations
- The control group is only ~4% of users, so the *size* of the lift is estimated less precisely than its significance.
- The control is a PSA, not a prior commercial ad. Beating a PSA doesn't prove ROI against ad spend.
- The revenue figure uses an assumed average order value ($50); replace it with real numbers.

## How to Run
```bash
git clone https://github.com/<your-username>/marketing-ab-test-analysis.git
cd marketing-ab-test-analysis
pip install -r requirements.txt
# Download marketing_AB.csv from Kaggle and place it in this folder
jupyter notebook marketing_ab_test_analysis.ipynb
```
> If `marketing_AB.csv` is missing, the notebook falls back to **simulated data that mirrors the published group totals** so it still runs. Use the real CSV for any actual reporting.

## Tech Stack
Python · Pandas · SciPy · Statsmodels · Matplotlib · Seaborn · Jupyter

## Topics
`ab-testing` `statistical-inference` `hypothesis-testing` `conversion-rate-optimization` `data-analysis`
