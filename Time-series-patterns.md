# Stationarity and Non-Stationarity

## Definitions

A **stationary** time series has statistical properties — such as mean, variance, and standard deviation — that remain constant over time.

A **non-stationary** time series, by contrast, has statistical properties that change over time. Common sources of non-stationarity include:
- **Trend** — a long-term increase or decrease in the data
- **Seasonality** — regular, repeating patterns tied to calendar periods
- **Random walk** — successive values that drift unpredictably from the previous value

A **stochastic** process is one whose future values are inherently random. While we cannot predict the exact outcome, we can describe the probability of different outcomes.  
Stochastic is not chaos!  

### Examples
- **Financial markets** — stock prices often follow a stochastic process; future prices cannot be determined exactly, but their statistical behaviour can be modelled.
- **Queueing theory** — the number of people waiting at a counter fluctuates randomly depending on arrival rates.

---

## Assessing Stationarity — Unit Root Tests

The standard approach to testing for stationarity is the **unit root test**. It is framed as a hypothesis test:

- **H₀ (null hypothesis)** — the data are non-stationary (a unit root is present)
- **H₁ (alternative hypothesis)** — the data are stationary (no unit root)

### Decision rule
- If **p > 0.05** → fail to reject H₀ (evidence is insufficient to conclude stationarity)
- If **p ≤ 0.05** → reject H₀ in favour of H₁ (the data are likely stationary)

---

## Types of Stationarity Tests

1. **Augmented Dickey-Fuller (ADF) test** — tests whether a unit root is present. If the null hypothesis is not rejected, the series likely needs differencing to become stationary.

2. **Kwiatkowski-Phillips-Schmidt-Shin (KPSS) test** — takes the opposite approach: the null hypothesis assumes the series *is* stationary. Rejecting H₀ here indicates non-stationarity. Using ADF and KPSS together provides a more robust assessment.

---

# Making Data Stationary

When a time series is non-stationary, two common transformations can help:

## 1) Log Transformation
Applying a logarithm stabilises the **variance**, which is useful when fluctuations grow proportionally with the level of the series.

## 2) Differencing
Differencing removes changes in the **mean** over time, addressing trends and other shifts in level.

### First Difference
Subtract each observation from its immediate predecessor (lag 1):

y'<sub>t</sub> = y<sub>t</sub> - y<sub>t-1</sub>

### Seasonal Difference
Subtract each observation from the corresponding observation in the previous season (lag *m*):

y'<sub>t</sub> = y<sub>t</sub> - y<sub>t-m</sub>

Here *m* is the length of the seasonal cycle (e.g., 12 for monthly data with an annual pattern).
