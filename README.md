# A/B Test Analysis

This project analyzes an A/B test comparing a control advertising campaign to a test variant.

The objective was to determine whether the test campaign improved conversion performance without materially increasing cost.

---

## Objective

Evaluate the impact of the test campaign on purchases and conversion efficiency.

---

## Data

- Control group: 29 observations  
- Test group: 30 observations  

An aligned dataset was also analyzed to control for date effects.

Key metrics:
- Purchases
- Cost per acquisition
- Purchases per reach
- Purchases per impression
- Spend

---

## Methods

- Welch two sample t tests for mean differences
- Mann Whitney U tests as a robustness check
- False discovery rate correction for multiple comparisons
- Confidence intervals for estimated effects

---

## Results

- Conversion efficiency improved in the test group
- Purchases per reach and purchases per impression increased
- Total purchases were not statistically different
- Cost per acquisition results were inconclusive
- Spend increased slightly but remained controlled

---

## Conclusion

The test campaign improved conversion efficiency without clear evidence of higher total purchases or degraded cost performance.

Findings were consistent across both the full and aligned datasets.
