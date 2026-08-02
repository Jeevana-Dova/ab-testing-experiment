# A/B Testing & Experimentation: Checkout Conversion Analysis

Simulated and analyzed an A/B test measuring whether a new one-page checkout
increases purchase conversion rate, including power analysis, hypothesis
testing, CUPED variance reduction, and segment-level effect analysis.

## Results
(conversion_chart.png)
- **Conversion lift: +1.70 percentage points** (Control: 13.53% → Treatment: 15.23%)
- **95% Confidence Interval:** [1.01pp, 2.39pp] — statistically significant (p < 0.0001)
- **Effect is segment-dependent:** new users saw a +3.18pp lift vs. +1.25pp for returning users
- **No negative impact on guardrail metric:** average order value difference was not statistically significant (p = 0.127)
- **Sample size:** 40,000 users (20,000/group), well above the 7,755/group required by power analysis

**Recommendation:** Ship the new checkout. The lift is statistically significant, well-powered, and doesn't come at the cost of order value. Suggest a follow-up experiment focused on the returning-user experience, where the effect was smaller.

## Methodology

1. **Defined hypothesis and metrics** — primary metric (conversion rate), guardrail metric (order value), and unit of randomization (user ID) before touching any data
2. **Power analysis** — calculated minimum required sample size to detect a 1.5pp minimum detectable effect at 80% power, alpha = 0.05
3. **Simulated experiment data** — 40,000 users with a known "true" treatment effect, so the analysis could be validated against ground truth
4. **Two-proportion z-test** — tested statistical significance of the conversion rate difference
5. **Confidence interval** — quantified the plausible range of the true effect size, not just significance
6. **CUPED variance reduction** — used pre-experiment purchase history to reduce metric variance
7. **Segment analysis** — checked for heterogeneous treatment effects across new vs. returning users
8. **Guardrail check** — confirmed the primary metric win didn't come at the expense of order value

## How to Run

**Option A: Google Colab (no installation needed):**
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File -> Upload notebook**, and select `ab_testing_project.ipynb`
3. Click **Runtime -> Run all**

**Option B: Locally:**
\`\`\`bash
git clone https://github.com/YOUR-USERNAME/ab-testing-experiment.git
cd ab-testing-experiment
pip install -r requirements.txt
jupyter notebook ab_testing_project.ipynb
\`\`\`
Then run all cells (Kernel → Restart & Run All).

No external dataset download is required — the notebook generates its own simulated dataset (Cell 3), so it runs end-to-end with no setup beyond installing dependencies.

## Files

- `ab_testing_project.ipynb` — full analysis notebook
- `conversion_chart.png` — results visualization
- `requirements.txt` — Python dependencies

## Tools

Python, pandas, numpy, scipy, statsmodels, matplotlib, seaborn
