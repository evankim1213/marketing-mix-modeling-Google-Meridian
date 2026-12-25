# Marketing Mix Modeling & Budget Optimization
### Bayesian Marketing Measurement with Google Meridian

## Executive Summary

Marketing Mix Modeling (MMM) helps organizations understand how marketing investments contribute to business performance and how future budgets can be allocated more effectively.

**Reliable measurement of media effectiveness builds confidence in marketing investment decisions and enables more effective budget optimization.**

This project develops an end-to-end Bayesian MMM using Google Meridian, integrating Bayesian estimation, model validation, ROI Prior Sensitivity Analysis, media effectiveness measurement, and budget optimization.

The analysis demonstrates how statistical evidence can be translated into practical investment insights while maintaining transparency around model assumptions and measurement uncertainty.

### Key Findings

| Business Question | Key Finding |
|---|---|
| How much revenue is attributable to marketing? | The selected model estimates **$435.38M in incremental media revenue**, representing 33.0% of total revenue. |
| How efficient is media investment? | Estimated overall media ROAS is **1.98x**, with meaningful differences across channels. |
| How reliable are attribution estimates? | Media contribution varies from 21.8% to 47.3% across ROI Prior scenarios despite relatively stable predictive accuracy. |
| Where can investment efficiency improve? | Budget reallocation identifies a modeled **$5.20M incremental revenue opportunity (+1.20%)** within the existing media budget. |

### Strategic Takeaway

**Robust marketing measurement connects predictive performance, credible media attribution, and actionable investment decisions.**

The project illustrates how Bayesian MMM can support more effective marketing investment decisions through statistical modeling, attribution sensitivity assessment, and marginal return optimization.

**Data Disclosure:** This portfolio uses Google's official simulated Meridian dataset. All financial results are illustrative model-based estimates, not actual advertiser performance or realized business outcomes.

---

## 1. Dataset & Modeling Framework

### Understanding the Measurement Challenge

Marketing performance is influenced by advertising activity, competitive conditions, consumer sentiment, and promotional events.

Separating incremental marketing effects from underlying demand is a central challenge in MMM.

This project addresses that challenge through Bayesian estimation, incorporating media activity, spending, and non-media control variables into a unified modeling framework.

### Data Source

The analysis uses `national_all_channels.csv`, an official simulated dataset distributed through Google's open-source Meridian framework.

**Official Sources:**

- [Google Meridian – Sample Dataset](https://github.com/google/meridian/blob/main/meridian/data/simulated_data/csv/national_all_channels.csv)
- [Google Meridian – National-Level Data Documentation](https://developers.google.com/meridian/docs/user-guide/load-national-data)
- [Google Meridian – Official Repository](https://github.com/google/meridian)

The dataset supports modeling demonstrations and experimentation rather than representing an actual advertiser's historical performance.

### Dataset Overview

| Component | Specification |
|---|---|
| Dataset | national_all_channels.csv |
| Data Type | Simulated / Synthetic |
| Observations | 156 weekly periods |
| Geographic Coverage | National |
| Media Channels | 5 anonymized paid channels |
| Target KPI | Conversions |
| Revenue Measurement | Revenue per Conversion |
| Control Variables | Competitor Sales, Consumer Sentiment, Promotion |
| Modeling Framework | Google Meridian 2.3.0 |
| Estimation Method | Markov Chain Monte Carlo (MCMC) |

### Bayesian Model Specification

The model incorporates:

- ROI-based media priors
- Log-normal media effects
- Adstock transformation with a maximum lag of 8 weeks
- Hill saturation response
- Baseline demand and control variables
- Bayesian posterior estimation

The initial model uses Meridian's default prior configuration.

Alternative ROI Prior assumptions are subsequently evaluated to understand their influence on media effectiveness estimates.

---

## 2. Analytical Workflow

### From Data Exploration to Investment Decisions

The project follows a structured analytical workflow:

**Data Exploration → Bayesian Estimation → Model Validation → Prior Sensitivity → Media Effectiveness → Budget Optimization**

Each stage builds on the previous analysis, connecting technical modeling with business decision-making.

### Stage 1 | Exploratory Data Analysis

**[01 | Exploratory Data Analysis](notebooks/01_MMM_Meridian_EDA.ipynb)**

The analysis begins by examining the dataset and understanding the relationships among revenue, media activity, and non-media factors.

Key activities include:

- Data quality and completeness validation
- Revenue trends and seasonality
- Media activity and spending patterns
- Control variable distributions
- Promotional activity and potential outliers

The objective is to establish a clear understanding of the available data before specifying the Bayesian model.

### Stage 2 | Bayesian MMM Development

**[02 | Bayesian MMM Development](notebooks/02_Baysian_MMM.ipynb)**

The second stage develops and evaluates the Bayesian MMM.

Key activities include:

- Model specification and prior selection
- MCMC posterior estimation
- Convergence and sampling diagnostics
- Prior versus posterior comparison
- Predictive performance evaluation
- Media contribution and ROAS analysis
- ROI Prior Sensitivity Analysis
- Final model selection

This stage establishes the statistical foundation for evaluating media effectiveness.

### Stage 3 | Final Model Readout

**[03 | Final Model Readout](notebooks/03_Model_Readout.ipynb)**

The final stage translates model outputs into actionable investment insights.

Key activities include:

- Restoring the selected model from saved posterior samples
- Revenue contribution decomposition
- Channel-level ROAS comparison
- Media Response Curve analysis
- Marginal ROAS evaluation
- Budget optimization
- Business implications and measurement limitations

---

## 3. Bayesian Model Validation

### Evaluating Model Reliability

Model validation is essential for establishing confidence in the statistical estimates used to evaluate marketing effectiveness.

The analysis evaluates model reliability across three dimensions.

### 3.1 MCMC Diagnostics

| Diagnostic | Purpose |
|---|---|
| R-hat | Evaluate convergence across MCMC chains |
| Bulk ESS | Assess effective sampling information in the central posterior |
| Tail ESS | Assess effective sampling information in posterior tails |
| Divergent Transitions | Identify potential sampling difficulties |
| Trace & Density Plots | Examine chain mixing and posterior distributions |

These diagnostics provide evidence about posterior sampling reliability and efficiency.

### 3.2 Predictive Performance

Predictive performance is evaluated using:

- R²
- Mean Absolute Percentage Error (MAPE)
- Weighted MAPE (wMAPE)
- Actual versus Predicted Revenue

The model captures overall revenue levels reasonably well, with greater variability in its ability to explain weekly revenue fluctuations.

![Actual vs. Predicted Revenue - Model Fit](outputs/model_fit.png)

### 3.3 Measurement Reliability

Beyond statistical convergence and predictive accuracy, the analysis evaluates:

- Prior versus posterior updating
- Attribution sensitivity to ROI Prior assumptions
- Channel-level media effectiveness
- Business plausibility
- Uncertainty in media effectiveness estimates

Together, these assessments provide a broader perspective on model reliability and the interpretation of estimated marketing returns.

---

## 4. Prior Sensitivity Analysis

### The Central Analytical Discovery

The initial model estimated media contribution at 21.8% of total revenue, with an overall ROAS of 1.31x.

To better understand the stability of these estimates, the analysis evaluated alternative ROI Prior assumptions while maintainingr convergence
2. Predictive accuracy
3. Estimated media contribution
4. Posterior ROAS
5. Model Health and attribution plausibility

### Key Results

| Metric | Observed Range |
|---|---|
| ROI Prior Mean | 1.83x–30x |
| Model R² | 0.3459–0.3595 |
| MAPE | Approximately 4.37% |
| Media Contribution | 21.8%–47.3% |
| Posterior ROAS | 1.31x–2.84x |

### Interpretation

**The analysis reveals an important distinction: predictive performance remained relatively stable across ROI Prior scenarios, while estimated media contribution and ROAS varied substantially.**

This demonstrates the value of Prior Sensitivity Analysis in assessing attribution reliability.

Models with similar predictive performance can imply materially different conclusions about marketing effectiveness.

### Measurement Implication

ROI Prior Calibration plays an important role in Bayesian MMM.

Credible external evidence, business knowledge, and explicit uncertainty assumptions can strengthen the interpretation of media effectiveness estimates.

In this project, Prior Sensitivity Analysis provides a structured assessment of attribution stability and highlights opportunities for additional calibration.

---

## 5. Final Model Selection

### Balancing Statistical Reliability and Business Plausibility

Following the sensitivity analysis, the Ultra Optimistic 8x specification was selected as the working model for the final readout.

The selection considered:

- MCMC convergence and sampling diagnostics
- Meridian Model Health
- Predictive stability
- Sensitivity of attribution estimates
- Business plausibility

### Selected Model Performance

| Metric | Result |
|---|---|
| Selected Model | Ultra Optimistic 8x |
| ROI Prior Mean | 8.0x |
| Model Health | PASS (91.0) |
| Maximum R-hat | 1.0020 |
| Divergent Transitions | 2 |
| R² | 0.3559 |
| MAPE | 4.37% |
| wMAPE | 4.30% |
| Media Contribution | 33.0% |
| Overall Media ROAS | 1.98x |

### Model Selection Rationale

The Ultra 8x model was selected as the working specification based on strong convergence diagnostics, predictive stability, Model Health, and business plausibility.

The selected model provides a consistent analytical foundation for evaluating media effectiveness and budget optimization.

Independent incrementality validation remains an opportunity for future calibration.

---

## 6. Media Effectiveness

### Understanding Revenue Contribution

The selected model estimates that paid media accounts for approximately one-third of total revenue.

| Revenue Component | Estimated Contribution |
|---|---|
| Baseline Revenue | $883M (67.0%) |
| Incremental Paid Media Revenue | $435M (33.0%) |
| Overall Media ROAS | 1.98x |

![Revenue Contribution by Baseline and Media](outputs/Contribution_by_baseline_media.png)

### Channel-Level Effectiveness

Media contribution and ROAS provide complementary perspectives on marketing performance.

Channel3 generates the largest estimated incremental revenue contribution, while Channel2 delivers the highest historical ROAS.

| Channel | Estimated Incremental Revenue | ROAS |
|---|---:|---:|
| Channel3 | $137M | 1.6x |
| Channel0 | $95M | 2.3x |
| Channel4 | $88M | 1.8x |
| Channel1 | $73M | 2.3x |
| Channel2 | $43M | 3.6x |

### Business Interpretation

Media contribution and ROAS provide different but complementary insights.

- **Media Contribution** identifies which channels generate the largest estimated incremental revenue.
- **ROAS** evaluates estimated returns relative to media investment.
- **Marginal ROAS** helps assess the efficiency of additional spending.

Combining these measures supports more informed marketing investment decisions.

---

## 7. Media Response & Marginal ROAS

### Moving from Historical Performance to Marginal Efficiency

Media Response Curves estimate how incremental revenue changes as advertising investment increases.

The selected model indicates diminishing marginal returns across all five channels.

![Media Response Curves](outputs/media_response_curve.png)

### Marginal ROAS Analysis

Marginal ROAS measures the estimated incremental revenue generated by an additional unit of media spending.

Unlike historical ROAS, mROAS provides a forward-looking measure of marginal investment efficiency under the model's assumptions.

At current spending levels:

| Channel | Estimated mROAS |
|---|---:|
| Channel2 | 1.54x |
| Channel0 | 0.95x |
| Channel1 | 0.94x |
| Channel4 | 0.70x |
| Channel3 | 0.67x |

![Marginal ROAS Curves](outputs/marginal_response_cruves.png)

### Business Implications

Channel2 exhibits the highest estimated marginal efficiency, suggesting potential for additional investment.

Channel3 and Channel4 demonstrate lower marginal returns at current spending levels.

The 1.0x mROAS threshold provides a revenue-based reference for evaluating marginal investment efficiency.

Profit margins, customer lifetime value, acquisition strategy, and long-term brand effects may justify different investment thresholds.

These findings provide insights to guide budget allocation decisions, subject to model uncertainty and operational feasibility.

---

## 8. Budget Optimization

### From Measurement to Budget Optimization

The final analysis evaluates whether the existing media budget could generate greater incremental revenue through reallocation.

The optimization uses channel-specific spending boundaries informed by modeled relationships between media spending and incremental revenue.

### Optimization Framework

**Objective:** Maximize modeled incremental revenue within the existing total media budget.

**Approach:**

- Maintain a fixed total media budget.
- Apply channel-specific spending constraints.
- Evaluate modeled marginal returns.
- Compare current and optimized allocation.
- Quantify potential incremental revenue improvement.

### Optimization Results

| Metric | Result |
|---|---:|
| Total Media Budget | $219.5M |
| Current Incremental Revenue | $435.38M |
| Optimized Incremental Revenue | $440.58M |
| Estimated Revenue Lift | +$5.20M |
| Relative Improvement | +1.20% |

![Budget Optimization Before and After](outputs/budget_optimization_before_after.png)

### Allocation Insights

The optimization identifies Channel2 as the primary recipient of additional investment.

- **Channel2:** +82.64% budget increase
- **Channel3:** -17.63% budget reduction
- **Channel4:** -12.37% budget reduction

The resulting allocation increases estimated incremental revenue without increasing total media spending.

### Strategic Implication

**The analysis demonstrates how Bayesian MMM can translate media effectiveness insights into actionable budget optimization opportunities, identifying a modeled $5.20M incremental revenue lift within the existing budget.**

The optimization illustrates how marginal efficiency analysis can support more effective marketing investment decisions.

The estimated revenue lift represents a modeled scenario rather than a realized financial outcome.

---

## 9. Model Reliability & Limitations

### What the Analysis Demonstrates

The project demonstrates:

- Bayesian MMM implementation using Google Meridian
- Posterior estimation and convergence evaluation
- Predictive performance assessment
- ROI Prior Sensitivity Analysis
- Media contribution and efficiency estimation
- Budget optimization

### Measurement Limitations

The following considerations apply to the interpretation of results:

1. **Prior Calibration:** Media attribution estimates varied across ROI Prior scenarios.

2. **Causal Incrementality:** Independent channel-level lift evidence was not available.

3. **Dataset Context:** The dataset contains simulated observations and anonymized media channels.

4. **Predictive Performance:** The selected model achieved an R² of 0.3559 and MAPE of 4.37%.

5. **Response Uncertainty:** Media Response Curves exhibit wide credible intervals.

6. **Optimization Validation:** Budget optimization results are model-based estimates and have not been operationally validated.

### Measurement Principle

Statistical convergence, predictive accuracy, business plausibility, and causal validity represent distinct dimensions of model reliability.

Evaluating these dimensions separately provides a more comprehensive foundation for marketing investment decisions.

---

## 10. Repository Structure

```text
marketing-mix-modeling-Google-Meridian/
├── artifacts/
│   ├── meridian_ultra_8x_config.json
│   └── meridian_ultra_8x_posterior.nc
├── data/
│   └── raw/
│       └── national_all_channels.csv
├── notebooks/
│   ├── 01_MMM_Meridian_EDA.ipynb
│   ├── 02_Baysian_MMM.ipynb
│   └── 03_Model_Readout.ipynb
├── outputs/
│   ├── Contribution_by_baseline_media.png
│   ├── budget_optimization_before_after.png
│   ├── marginal_response_cruves.png
│   ├── media_response_curve.png
│   └── model_fit.png
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 11. Reproducibility

The repository preserves the primary assets required to inspect and reproduce the selected model readout.

### Included Assets

- Official Google Meridian simulated dataset
- Bayesian model specification and configuration
- Modeling and validation notebooks
- Saved Ultra 8x posterior samples
- Final analytical visualizations
- Python dependency requirements

### Environment Setup

Install the project dependencies:

```bash
pip install -r requirements.txt
```

### Recommended Review Sequence

[01 | Exploratory Data Analysis](notebooks/01_MMM_Meridian_EDA.ipynb)

[02 | Bayesian MMM](notebooks/02_Baysian_MMM.ipynb)

[03 | Final Model Readout](notebooks/03_Model_Readout.ipynb)

The final readout restores the selected model using saved posterior samples, avoiding the need to repeat computationally intensive MCMC sampling.

The repository preserves the final selected posterior rather than posterior samples for every sensitivity scenario.

---

## Conclusion

This project demonstrates how Bayesian MMM integrates media measurement, Prior Sensitivity Analysis, and Budget Optimization to support more effective marketing investment decisions.

Three findings stand out:

1. **Prior Sensitivity Strengthens Measurement Confidence.** Evaluating alternative ROI Prior assumptions reveals how attribution estimates respond to model assumptions.

2. **Marginal Efficiency Informs Future Investment.** Media Response Curves and mROAS provide insights beyond historical ROAS to guide budget allocation.

3. **Measurement Connects to Business Decisions.** The selected model identifies a potential $5.20M incremental revenue opportunity within the existing media budget.

Ultimately, effective marketing measurement is not just about quantifying contribution. It is about generating reliable insights that support better investment decisions.

---

*This project is an independent educational and analytical portfolio developed using Google's publicly available simulated Meridian dataset. All financial outcomes are illustrative model estimates.*