## Contents
- [Autocorrelation](#autocorrelation)
  - [Prerequisites](#prerequisites)
    - [Covariance](#covariance)
    - [Correlation](#correlation)
    - [Linear Regression](#linear-regression)
  - [Autocorrelation](#autocorrelation-1)
  - [Two Key Concepts](#two-key-concepts)
    - [Lag](#lag)
    - [Direct vs. Indirect Effects](#direct-vs-indirect-effects)
  - [Autocorrelation Function (ACF)](#autocorrelation-function-acf)
    - [Worked example (lag 1)](#worked-example-lag-1)
    - [Confidence interval](#confidence-interval)
  - [Partial Autocorrelation Function (PACF)](#partial-autocorrelation-function-pacf)
    - [Example (clam prices, lag 3)](#example-clam-prices-lag-3)
  - [ACF vs PACF — Summary](#acf-vs-pacf--summary)
  - [Interpreting the Correlogram](#interpreting-the-correlogram)

# Autocorrelation

**Autocorrelation** answers the question: *is there useful information in past values of this series?*

It measures how much a value at time *t* depends on its own previous values.

---

## Prerequisites

### Covariance
Covariance indicates whether two variables tend to move together (positive) or in opposite directions (negative).

Cov(x, y) = (1/n) Σ<sup>n</sup><sub>i=1</sub> (x<sub>i</sub> − x̄)(y<sub>i</sub> − ȳ)

However, covariance is sensitive to the scale of the variables, which makes it hard to compare across different datasets.

### Correlation
Correlation standardises covariance to a value between −1 and +1, making it easier to interpret the **strength** and **direction** of a linear relationship.

r = Σ(x<sub>i</sub> − x̄)(y<sub>i</sub> − ȳ) / (sd<sub>x</sub> · sd<sub>y</sub>)

- r = +1 → perfect positive linear relationship
- r = 0 → no linear relationship
- r = −1 → perfect negative linear relationship

### Linear Regression
Linear regression models the relationship between two variables by fitting a straight line to the data. It quantifies how closely the data points cluster around that line.

---

## Autocorrelation

Autocorrelation is the correlation of a variable at time *t* with its own past values at times *t−1*, *t−2*, ..., *t−k*.

| Day (t) | Temperature |
|---------|-------------|
| 1 | 30 |
| 2 | 32 |
| 3 | 31 |
| 4 | 32.5 |
| ... | ... |

For example, today's temperature is likely correlated with yesterday's, and somewhat correlated with the day before that — but less so the further back you go.

---

## Two Key Concepts

### Lag
A **lag** is the time gap between two observations being compared.

- **Lag 1** → correlation between y<sub>t</sub> and y<sub>t−1</sub> (consecutive observations)
- **Lag 2** → correlation between y<sub>t</sub> and y<sub>t−2</sub>
- **Lag k** → correlation between y<sub>t</sub> and y<sub>t−k</sub>

### Direct vs. Indirect Effects

Consider the average price of mussels over four months:

| Month | Price ($) |
|-------|-----------|
| Jan | 50 |
| Feb | 60 |
| Mar | 150 |
| Apr | 300 |

The correlation between January and April can arise in two ways:

- **Indirect effect:** Jan → Feb → Mar → Apr — January influences February, which influences March, which influences April. The correlation is carried forward through the chain.
- **Direct effect:** Jan → Apr — January has a direct influence on April, independent of the months in between.

In general, autocorrelation **declines with increasing lag** — the further back in time you look, the weaker the relationship tends to be. This is because much of the correlation at longer lags is indirect, passed through the intermediate values.

---

## Autocorrelation Function (ACF)

The ACF measures the correlation between y<sub>t</sub> and y<sub>t−k</sub> for each lag *k*. It captures **both direct and indirect effects**.

ACF(k) = Cov(y<sub>t</sub>, y<sub>t−k</sub>) / (sd(y<sub>t</sub>) · sd(y<sub>t−k</sub>))

Which expands to:

ACF(k) = Σ(y<sub>t</sub> − ȳ)(y<sub>t−k</sub> − ȳ) / Σ(y<sub>t</sub> − ȳ)²

### Worked example (lag 1)

| t | y<sub>t</sub> (temp) | y<sub>t</sub> − ȳ | y<sub>t−1</sub> | y<sub>t−1</sub> − ȳ |
|---|---|---|---|---|
| 1 | 20 | 20 − 22.5 = −2.5 | — | — |
| 2 | 22 | 22 − 22.5 = −0.5 | 20 | 20 − 22.5 = −2.5 |
| 3 | 24 | 24 − 22.5 = 1.5 | 22 | 22 − 22.5 = −0.5 |
| 4 | 23 | 23 − 22.5 = 0.5 | 24 | 24 − 22.5 = 1.5 |
| 5 | 25 | 25 − 22.5 = 2.5 | 23 | 23 − 22.5 = 0.5 |
| 6 | 21 | 21 − 22.5 = −1.5 | 25 | 25 − 22.5 = 2.5 |

### Confidence interval

The ACF is plotted as a **correlogram** — a bar chart with one bar per lag. The plot includes a **confidence band** (typically at the 95% level):

- Bars **inside** the band are not statistically significant — the correlation at that lag could be due to chance.
- Bars **outside** the band indicate statistically significant autocorrelation at that lag.

---

## Partial Autocorrelation Function (PACF)

The PACF measures the **direct** correlation between y<sub>t</sub> and y<sub>t−k</sub>, after removing the influence of all intermediate lags (t−1, t−2, ..., t−k+1).

**Business question:** *Is the price of clams three months ago a good predictor of today's price, beyond what last month and two months ago already tell us?*

The PACF at lag *k* is the coefficient φ<sub>kk</sub> in a regression that includes all shorter lags:

y<sub>t</sub> = β<sub>0</sub> + β<sub>1</sub> y<sub>t−1</sub> + β<sub>2</sub> y<sub>t−2</sub> + ... + β<sub>k</sub> y<sub>t−k</sub>

The PACF at lag *k* is the value of β<sub>k</sub> — the coefficient on the *k*-th lag — after controlling for all lags shorter than *k*.

### Example (clam prices, lag 3)

C<sub>Apr</sub> = φ<sub>1</sub> C<sub>Mar</sub> + φ<sub>2</sub> C<sub>Feb</sub> + φ<sub>3</sub> C<sub>Jan</sub>

Here φ<sub>3</sub> is the PACF at lag 3 — the direct effect of January's price on April's price, after accounting for February and March.

---

## ACF vs PACF — Summary

| | ACF | PACF |
|---|-----|------|
| **Measures** | Total correlation (direct + indirect) | Direct correlation only |
| **Use case** | Identify the order of an MA model | Identify the order of an AR model |
| **Interpretation** | Includes carry-over effects from intermediate lags | Strips out intermediate lag effects |

---

## Interpreting the Correlogram

How the ACF and PACF behave together helps identify the appropriate time series model:

| ACF pattern | PACF pattern | Suggested model |
|-------------|--------------|-----------------|
| Gradual decay | Sharp cutoff after lag *p* | **AR(p)** — Autoregressive |
| Sharp cutoff after lag *q* | Gradual decay | **MA(q)** — Moving Average |
| Gradual decay | Gradual decay | **ARMA(p,q)** — combination of both |
| Significant spike at seasonal lag *s* | Significant spike at seasonal lag *s* | Seasonal component present |

> **Tip:** If the ACF decays very slowly (or doesn't decay), the series is likely non-stationary and should be differenced before modelling.
