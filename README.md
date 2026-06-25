# 🎨 Website Design A/B Testing

A data-driven framework for testing website design variations and measuring their impact on user behavior, engagement, and conversion rates.



## 📋 Overview

This repository contains the experiment design, data collection scripts, and statistical analysis used to compare two (or more) versions of a website's design — for example, a landing page hero section to determine which version performs better against a defined success metric.

**Example use case:** Testing whether a redesigned "Sign Up" button (Variant B) drives a statistically significant lift in click-through rate compared to the current design (Variant A — control).

## ✨ Features

- 🔀 **Traffic splitting** — randomized, even (or weighted) assignment of visitors to design variants
- 📊 **Statistical analysis** — significance testing (two-proportion z-test, t-test) and confidence intervals
- 🧮 **Sample size calculator** — determine the minimum sample size needed before launching a test
- 📝 **Experiment logging** — structured tracking of test hypotheses, variants, dates, and outcomes
- 🔄 **Reproducible pipeline** — from raw event data to final report

## 🗂️ Project Structure

```
ab-testing-website-design/
├── data/
│   ├── raw/                 # Raw event/session data
│   └── processed/           # Cleaned data ready for analysis
├── designs/
│   ├── variant_a/           # Control design 
│   └── variant_b/           # Treatment design 
├── notebooks/
│   └── analysis.ipynb       # Exploratory analysis & visualizations
├── requirements.txt
└── README.md
```

## 🧪 Experiment Design

| Field | Description |
|---|---|
| **Hypothesis** | e.g., "A larger, contrasting CTA button will increase click-through rate by at least 5%." |
| **Metric (Primary)** | Click-through rate / conversion rate |
| **Metric (Secondary)** | Bounce rate, time on page, scroll depth |
| **Variants** | Variant A (control), Variant B (treatment) |
| **Traffic Split** | 50/50 (configurable) |
| **Significance Level (α)** | 0.05 |
| **Minimum Detectable Effect** | 5% relative lift |
| **Duration** | Until minimum sample size is reached (see `sample_size.py`) |

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- pip




```

> ✅ Result: Variant B shows a statistically significant improvement (p < 0.05) and is recommended for rollout.

## 🧠 Methodology Notes

- Visitors are randomly bucketed using a hashed user/session ID to ensure consistent assignment across visits.
- Results are only considered conclusive once the pre-calculated sample size is reached — avoid "peeking" and stopping early, which inflates false-positive rates.
- Both statistical significance **and** practical significance (business impact) are considered before recommending a design change.

## 🛠️ Tech Stack

- **Python** (pandas, scipy, statsmodels) — data processing & statistical testing

- **Jupyter** — exploratory analysis


## 📬 Contact

Questions or suggestions? Open an issue or reach out at your-email@example.com.
