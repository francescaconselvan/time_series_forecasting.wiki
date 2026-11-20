# Estimations and Confidence Intervals

## Standard error (of the mean)

**Definition:** the standard deviation of the **sample mean** $\bar{x}$ across repeated samples. It measures **how precisely $\bar{x}$ estimates $\mu$**: how much $\bar{x}$ would vary if we drew many samples of size $n$ from the same population.

The standard deviation describes the spread of the **data**; the standard error describes the uncertainty of the **estimate**.

$$SE = \sqrt{\frac{\sigma^2}{n}} = \frac{\sigma}{\sqrt{n}}$$

In practice $\sigma$ is unknown, so we replace it with the sample standard deviation:

$$SE = \frac{s}{\sqrt{n}}$$

**Properties**
- The bigger the sample, the smaller the SE — but only in proportion to $\sqrt{n}$: to halve the SE you need **four times** as many observations.
- With very large samples (e.g. years of half-hourly data, $n > 70{,}000$) the SE becomes tiny, so even small differences look precise.

**Limitations**
- Unreliable with **small samples**: $s$ itself is a poor estimate of $\sigma$.
- Does not fix **poorly collected or biased data**: the SE measures random sampling error only, not systematic errors.
- Assumes **independent observations**. In time series, consecutive values are usually autocorrelated, so the formula $s/\sqrt{n}$ **underestimates** the true uncertainty. For an AR(1)-like series with lag-1 autocorrelation $\rho_1$, the **effective sample size** is approximately $n_{\text{eff}} \approx n\,\dfrac{1 - \rho_1}{1 + \rho_1}$: with $\rho_1 = 0.9$, 1,000 observations carry about as much information as 53 independent ones.

---

## Confidence intervals

**Definition:** a range of values, built around a sample statistic, that is likely to contain the unknown population parameter (e.g. $\mu$). It expresses **how close $\bar{x}$ is likely to be to $\mu$**.

**Interpretation of a 95% CI:** if we repeated the sampling many times and built an interval each time, about **95% of those intervals would contain the true $\mu$**. The parameter $\mu$ is fixed; it is the interval that varies from sample to sample. It means that you are 95% confident that the true average for all population falla between the +- 0.5 of the range. 

E.g. We want to know the average daily screen time for *all* teeneagers. We survey 100 teenagers and find an average of 4 hours per day. Based on that, our margin of error is +-0.5, whihc means that we are 95% confident that the true average screen for *all* teenagers falls between 3.5 and 4.5 hours. 

### General formula

$$CI = \bar{x} \pm \text{critical value} \times SE$$

The **critical value** depends on the confidence level and on what we know about $\sigma$:

| Situation | Critical value | Formula |
|---|---|---|
| $\sigma$ **known**, or $n$ large (roughly $n \ge 30$) as an **approximation** | **z-score** (standard normal distribution) | $\bar{x} \pm z \dfrac{\sigma}{\sqrt{n}}$ |
| $\sigma$ **unknown** — the exact choice for any $n$, essential with **small samples** | **t-score** (Student's t distribution, $n - 1$ degrees of freedom) | $\bar{x} \pm t_{n-1} \dfrac{s}{\sqrt{n}}$ |

The t distribution has heavier tails than the normal, giving wider intervals to account for the extra uncertainty of estimating $\sigma$ with $s$. As $n$ grows, $t$ approaches $z$.

### Assumptions

- **Independent observations** (see the limitation of the standard error above: not true for most time series).
- **Small samples ($n < 30$):** the t interval assumes the data come from an approximately **normal** distribution. Check with a histogram or Q–Q plot.
- **Large samples:** by the **Central Limit Theorem**, the sampling distribution of $\bar{x}$ is approximately normal whatever the distribution of the data, so both intervals work.

### z critical values

| Confidence level | $z$ |
|---|---|
| 90% | 1.645 |
| 95% | 1.96 |
| 99% | 2.576 |

Higher confidence → larger critical value → **wider** interval.

### Example

$\bar{x} = 0.988$, $s = 0.028$, $n = 135$, confidence level 95% → $z = 1.96$ (large sample)

$$SE = \frac{0.028}{\sqrt{135}} = \frac{0.028}{11.62} = 0.0024$$

$$CI = 0.988 \pm 1.96 \times 0.0024 = 0.988 \pm 0.0047 = [0.983,\ 0.993]$$

We are 95% confident that the population mean $\mu$ lies between 0.983 and 0.993.

(With the t distribution, $t_{134} \approx 1.978$ gives $0.988 \pm 0.0048$ — practically the same, because $n$ is large.)

---

The descriptive measures used here (mean, variance, standard deviation) are defined on the page [Descriptive statistics](https://github.com/francescaconselvan/time_series_forecasting/wiki/Descriptive-statistics).
