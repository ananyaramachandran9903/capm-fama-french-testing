# Testing CAPM and the Fama-French Three-Factor Model

## Project Overview

The Capital Asset Pricing Model says one thing should explain differences in stock returns: exposure to the market. The Fama-French three-factor model adds two more, company size and value.

Do either of them actually hold up?

Our team tested both models on 25 portfolios sorted by company size and book-to-market ratio, using 30 years of monthly data. We built the tests in Excel first, then built a Python tool that can rerun every test on any time period and with different factors.

---

## Business Objective

Evaluate how well CAPM and the Fama-French three-factor model explain stock returns, and whether the answer depends on the time period.

### Key Business Questions

1. Does CAPM hold up over the last 30 years?
2. Is market risk actually rewarded?
3. Does the three-factor model improve on CAPM?
4. Which factor premiums are statistically significant?
5. How do the results change over different time periods?

---

## Dataset

Source: Kenneth R. French Data Library

* 25 value-weighted portfolios sorted by size and book-to-market
* Market (RMRF), size (SMB), value (HML), and momentum (MOM) factors
* One-month risk-free rate
* Main sample: the most recent 360 months, October 1996 to September 2026

The data and the Excel version of the analysis are in `excel/FIN394-HW2.xlsx`.

---

## Tools Used

* Python
* Excel
* Pandas
* NumPy
* SciPy

---

## Methodology

### 1. Time-Series Regressions

Ran a regression for each of the 25 portfolios under both models to estimate alpha, betas, standard errors, t-statistics, and R-squared.

### 2. GRS Test

Tested whether all 25 alphas are jointly equal to zero. If they are not, the model is leaving some returns unexplained.

### 3. Cross-Sectional and Fama-MacBeth Regressions

Estimated how much each factor is rewarded, and compared two ways of calculating standard errors.

### 4. Python Tool

Built a program that asks the user for the time period, frequency, and factors, checks the inputs, and reruns every test. We replaced a fixed 360-month requirement with a minimum-sample check so any valid period can be tested.

### 5. Robustness Checks

Compared the first and second 15 years, a 5-year sample, and the original 1963 to 1993 results.

---

## Key Findings

### Finding 1: The Three-Factor Model Explains More, but Still Fails

* Average R-squared: 69% for CAPM and 90% for the three-factor model
* Average absolute alpha: 0.146% per month for CAPM and 0.119% for the three-factor model
* Both models failed the GRS test (F = 3.22, p < 0.001)

### Finding 2: Market Risk Was Not Rewarded

The estimated market premium was negative (-0.39% per month) and not statistically significant, while the market actually returned 0.74% per month over the same period. None of the three-factor premiums were significant either.

### Finding 3: The Method Changes the Answer

The value factor's t-statistic was 2.53 with one method and 0.91 with Fama-MacBeth, which changes whether it looks significant.

### Finding 4: Results Depend on the Time Period

The three-factor model was rejected in 1996 to 2011 but not in 2011 to 2026. Over just the last five years, neither model was rejected, even though their pricing errors were larger.

---

## Business Implications

1. Neither model fully explains returns for these portfolios, so cost-of-equity estimates should be treated as approximate.
2. The three-factor model is the more detailed choice for a mid-sized value company, but estimates should use forward-looking inputs, not just historical averages.
3. Conclusions should always be checked across more than one time period.

---

## Project Structure

```text
capm-fama-french-testing/
│
├── README.md
│
├── excel/
│   └── FIN394-HW2.xlsx
│
├── notebooks/
│   └── capm_fama_french_testing.ipynb
│
└── report/
    └── capm_fama_french_report.pdf
```

---

## Running the Project

Install `pandas`, `numpy`, and `scipy`, and place `FIN394-HW2.xlsx` in the same folder as the notebook. The notebook asks for the return frequency, start and end period, and portfolio set, then runs every test.

---

## Future Improvements

* Add robust standard errors
* Test on portfolios sorted on other characteristics
* Add rolling-window and out-of-sample tests

---

## Authors

Group project completed for **FIN 394 Elements of Quantitative Finance**, MS Business Analytics & AI, McCombs School of Business.

* Ananya Ramachandran
* Lucia Vargas
* Jennifer Xu
