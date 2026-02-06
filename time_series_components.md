# Seasonal Decomposition

A time series can be broken down into its underlying components. This process is called **decomposition**.

## 1) Observed
The observed series is the raw data, which can be expressed as a combination of its components:

Observed = Trend + Seasonality + Residual (white noise)

## 2) Trend
The trend captures the long-term direction of a time series — a systematic increase or decrease over time.

### a. Isolating the trend
To extract the trend, we need to remove seasonality and residual noise. Common techniques include:
- **First differencing**
- **Log transformation**
- **Moving average smoothing**

### b. Types of trend

**Linear:** y<sub>t</sub> = α + βt

The series changes by a constant **amount** per time period.

**Exponential:** y<sub>t</sub> = α · e<sup>βt</sup>

The series changes by a constant **rate** (percentage) per time period — not a constant absolute amount.

Taking the natural logarithm linearises an exponential trend:

- ln(y<sub>t</sub>) = ln(α · e<sup>βt</sup>)
- = ln(α) + ln(e<sup>βt</sup>)
- = ln(α) + βt · ln(e)
- = ln(α) + βt

### c. Trend is non-stationary

A trending series is non-stationary because its mean changes over time. First differencing can remove the trend:

FIRST DIFFERENCE: Δy<sub>t</sub> = y<sub>t</sub> - y<sub>t-1</sub>

After differencing, the result should be stationary — fluctuating around a constant mean that reflects the average change per period.

#### Example
y = α + βt, where α is the starting level and β ≈ 2,000 is the average change per period.

| t | Sales | Change (trend) |
|---|-------|----------------|
| 1 | 12,000 | — |
| 2 | 14,500 | +2,500 |
| 3 | 16,000 | +1,500 |
| 4 | 18,500 | +2,500 |
| 5 | 20,000 | +1,500 |
| 6 | 22,500 | +2,500 |

Mean increase per period ≈ 2,000

---

## De-trending with First Differencing

| t | y<sub>t</sub> | Δy<sub>t</sub> = y<sub>t</sub> − y<sub>t-1</sub> |
|---|------|---------------------------------------------------|
| 1 | 12,000 | — |
| 2 | 14,500 | 14,500 − 12,000 = 2,500 |
| 3 | 16,000 | 16,000 − 14,500 = 1,500 |
| 4 | 18,500 | 18,500 − 16,000 = 2,500 |
| 5 | 20,000 | 20,000 − 18,500 = 1,500 |
| 6 | 22,500 | 22,500 − 20,000 = 2,500 |

The differenced values fluctuate around a constant mean (≈ 2,000), confirming that the trend has been removed and the result is stationary.

---

## Why First Differencing Matters

Many time series are non-stationary. Running a regression directly on non-stationary data can produce **spurious results** — relationships that appear statistically significant but are meaningless. Differencing removes the trend and helps ensure that any modelled relationships are genuine.

---

## 3) Seasonality
Seasonality refers to patterns that **repeat over a fixed, known period** (e.g., monthly, weekly, daily). Seasonal patterns are predictable because the cycle length is constant.

This is distinct from **cyclical behaviour**, which also repeats but over irregular, non-fixed periods (e.g., business cycles).

*Example: an ice cream shop sees sales peak every summer and dip every winter — a clear seasonal pattern with a 12-month cycle.*

### a. Two types of seasonality

**Additive:**
The seasonal fluctuations are roughly **constant in size** regardless of the level of the series.

Observed = Trend + Seasonal + Residual

**Multiplicative:**
The seasonal fluctuations are **proportional to the trend** — as the trend grows, the amplitude of the seasonal swings grows with it.

Observed = Trend × Seasonal × Residual

> **How to choose:** If the seasonal swings stay the same size over time, use additive decomposition. If they grow (or shrink) in proportion to the trend, use multiplicative. A multiplicative model can be converted to additive by taking the logarithm of the data.

---

## 4) Residual (White Noise)
The residual is what remains after the trend and seasonality have been removed. Ideally, the residuals should resemble **white noise** — a sequence of random, uncorrelated values with zero mean and constant variance. If structure remains in the residuals, it suggests the model has not fully captured the patterns in the data.
