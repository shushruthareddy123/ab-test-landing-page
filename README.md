# Should we launch the new landing page? An A/B test analysis

An e-commerce company tested a new landing page against its current one on about **290,000 users** over 23 days.
This project decides, with statistics, whether the new page should go live.

**Recommendation: keep the old page.** The new page converted at **11.88%** against **12.04%** for the old one.
The difference (−0.16 percentage points) is not statistically significant (p = 0.19), and the 95% confidence interval
(−0.39 to +0.08 points) rules out any meaningful gain. The test was large enough to detect a lift of 0.35 points,
so this is a real "no", not a lack of data.

![Conversion by page](docs/images/conversion_by_page.png)

## What the analysis covers

| Step | Why it matters |
|---|---|
| **Data quality checks** | Removed 3,893 rows (1.3%) where users saw the wrong page for their group, plus 1 duplicate user |
| **Sample ratio mismatch test** | Confirms the 50/50 split worked (p = 0.95), so the groups are comparable |
| **Power / minimum detectable effect** | Shows the test could detect a +0.35 point lift 80% of the time, so a null result is meaningful |
| **Two-proportion z-test + confidence interval** | The main result, reported as a range of plausible effects, not just a p-value |
| **Bootstrap** | Confirms the interval without relying on the normal approximation |
| **Effect over time** | The interval includes zero on all 23 days: no novelty effect, no late win |
| **Segment analysis** | Logistic regression with a page × country interaction: no country responds differently |
| **Recommendation and limitations** | A clear business decision, the next step, and what the data cannot answer |

![Cumulative difference over time](docs/images/cumulative_difference.png)

## Run it

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/ab_test_analysis.ipynb
```

## Project structure

```
├── data/
│   ├── ab_data.csv          one row per user visit: group, page shown, converted (0/1)
│   └── countries.csv        user country (US, UK, CA)
├── docs/images/             charts used in this README
└── notebooks/
    └── ab_test_analysis.ipynb
```

## Tools

Python · pandas · SciPy · statsmodels (z-test, power analysis, logistic regression) · matplotlib

## Data

The dataset was provided by Udacity for the "Analyze A/B Test Results" project of its Data Analyst Nanodegree, and is widely shared for practice. It is included here so the analysis can be reproduced.

## How this project was built

I built this project with help from Claude, an AI assistant, which wrote the first version of the code. I reviewed every step, ran the notebook, and checked the results and the reasoning.
