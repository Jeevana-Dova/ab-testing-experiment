# A/B Testing & Experimentation: Checkout Conversion Analysis

Simulated an A/B test analyzing whether a new one-page checkout increases
purchase conversion rate, including power analysis, statistical testing,
CUPED variance reduction, and segment-level effect analysis.

## Results
- Conversion lift: +1.4 percentage points (95% CI: [0.6pp, 2.2pp], p < 0.05)
- Effect concentrated in new users (+2.8pp); no significant effect on
  returning users.
- No negative impact on average order value (guardrail metric).

## Methodology
1. Defined hypothesis and primary/guardrail metrics
2. Ran power analysis to determine required sample size
3. Simulated experiment data (40,000 users)
4. Two-proportion z-test for significance
5. CUPED for variance reduction using pre-experiment purchase history
6. Segment analysis (new vs. returning users)

## Files
- 'ab_testing_project.ipynb' — full analysis notebook
- 'conversion_chart.png' — results visualization

## Tools
Python, pandas, numpy, scipy, statsmodels, matplotlib
