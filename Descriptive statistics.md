# Descriptive Statistics

## Population vs sample

- **Population** is the entire group we want to describe (e.g. the daily closing price of a stock on every trading day since its listing).
- **Sample** is the subset of observations we actually have to estimate the true value for the whole population, which we cannot measure directly (e.g. he 1,000 voters interviewed in an opinion poll to estimate the share of all voters who support a candidate).

**Notation:** $N$ = population size, $n$ = sample size, $x_i$ = the $i$-th observation.

| | Population (parameter) | Sample (statistic) |
|---|---|---|
| Mean | $\mu$ | $\bar{x}$ |
| Variance | $\sigma^2$ | $s^2$ |
| Standard deviation | $\sigma$ | $s$ (or $sd$) |


---

## Mean

**Definition:** the arithmetic average. It measures the **centre** of the data. It is sensitive to outliers: one extreme value pulls it towards itself.

| Population | Sample |
|---|---|
| $\mu = \dfrac{1}{N}\displaystyle\sum_{i=1}^{N} x_i$ | $\bar{x} = \dfrac{1}{n}\displaystyle\sum_{i=1}^{n} x_i$ |

**Example**

$$\bar{x} = \frac{2 + 3 + 3 + 4 + 8}{5} = \frac{20}{5} = 4$$

Without the extreme value 8, the mean would be 3: a single observation moves it by a third. Python: `x.mean()`

**Resources:** Békés & Kézdi ch. 3; Nield ch. 3; Rice ch. 10.

---

## Median

**Definition:** the middle value of the **sorted** data: half of the observations lie below it, half above. It measures the **centre** and is **robust to outliers**.

**Formula** (data sorted, $x_{(1)} \le \dots \le x_{(n)}$):

$$\text{median} = \begin{cases} x_{\left(\frac{n+1}{2}\right)} & n \text{ odd} \\[4pt] \dfrac{x_{\left(\frac{n}{2}\right)} + x_{\left(\frac{n}{2}+1\right)}}{2} & n \text{ even} \end{cases}$$


---

## Mode

**Definition:** the most frequent value. Mainly useful for **discrete or categorical** data (e.g. the most common weekday of peak demand); for continuous data every value is usually unique, so the mode is read from the peak of a histogram.

**Formula:** $\text{mode} = \arg\max_{v} \; \text{count}(x_i = v)$


---

## Variance

**Definition:** the average squared distance of the observations from the mean. It measures the **spread** of the data. Because the deviations are squared, it is expressed in squared units (e.g. kWh²), which makes it hard to interpret directly.

| Population | Sample |
|---|---|
| $\sigma^2 = \dfrac{\sum_{i=1}^{N} (x_i - \mu)^2}{N}$ | $s^2 = \dfrac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}$ |

### Why $n - 1$ (Bessel's correction)

In a sample we do not know $\mu$, so we measure the deviations from $\bar{x}$ instead. Because $\bar{x}$ is calculated from the same observations, the data are on average closer to $\bar{x}$ than to the true $\mu$. Dividing by $n$ would therefore **underestimate** the population variance. Dividing by $n - 1$ corrects this bias: $s^2$ is an **unbiased** estimator of $\sigma^2$. (Its square root $s$ is still slightly biased for $\sigma$, but the bias is negligible except for very small samples.)

Another way to see it: once $\bar{x}$ is known, only $n - 1$ deviations are free to vary (they must sum to zero). $n - 1$ is the number of **degrees of freedom**.



---

## Standard deviation

**Definition:** the square root of the variance. It measures the **typical distance of the observations from the mean**, in the same units as the data (e.g. kWh), so it is easier to interpret than the variance.

| Population | Sample |
|---|---|
| $\sigma = \sqrt{\dfrac{\sum_{i=1}^{N} (x_i - \mu)^2}{N}}$ | $s = \sqrt{\dfrac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}}$ |


---

## Range, quantiles and interquartile range (IQR)

**Definition**
- **Range:** distance between the largest and smallest value. Uses only two observations, so it is very sensitive to outliers.
- **Quantile** $Q(p)$: the value below which a share $p$ of the observations lies. Quartiles: $Q_1 = Q(0.25)$, $Q_2 = Q(0.5)$ = median, $Q_3 = Q(0.75)$. Percentiles: $p$ in steps of 0.01.
- **IQR:** the spread of the middle 50% of the data. Robust to outliers.

**Formula**

$$\text{Range} = x_{\max} - x_{\min} \qquad\qquad IQR = Q_3 - Q_1$$

**Outlier rule (box-plot whiskers):** values below $Q_1 - 1.5\,IQR$ or above $Q_3 + 1.5\,IQR$ are flagged as potential outliers.

There are several conventions for computing quantiles in small samples; pandas and NumPy interpolate linearly by default (position $(n-1)p$ in the sorted data), so results can differ slightly from hand calculations in textbooks.



---

## Skewness

**Definition:** a measure of the **asymmetry** of the distribution.
- $> 0$ (right-skewed): long tail of high values, mean > median
- $= 0$: symmetric
- $< 0$ (left-skewed): long tail of low values

**Formula** (moment coefficient):

$$g_1 = \frac{\frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^3}{\left(\frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2\right)^{3/2}}$$

**Example:** cubed deviations $-8, -1, -1, 0, 64$ → mean $= 54/5 = 10.8$; denominator $= 4.4^{3/2} = 9.23$ → $g_1 = 1.17$: right-skewed, driven by the reading 8.

Python: `scipy.stats.skew(x)` → 1.17. pandas `x.skew()` applies a small-sample correction and gives 1.74. With $n = 5$ the two differ a lot: shape measures need large samples to be reliable.

**Resources:** Békés & Kézdi ch. 3; Rice ch. 10.

---

## Kurtosis

**Definition:** a measure of the **heaviness of the tails** — how often extreme values occur compared with a normal distribution. A normal distribution has kurtosis 3; **excess kurtosis** = kurtosis − 3, so the normal has excess kurtosis 0.
- Excess kurtosis $> 0$ (leptokurtic): heavy tails, more extreme values than a normal (e.g. price spikes)
- Excess kurtosis $< 0$ (platykurtic): light tails

**Formula** (excess kurtosis):

$$g_2 = \frac{\frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^4}{\left(\frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2\right)^{2}} - 3$$

**Example:** fourth-power deviations $16, 1, 1, 0, 256$ → mean $= 274/5 = 54.8$; denominator $= 4.4^2 = 19.36$ → $g_2 = 2.83 - 3 = -0.17$.

> ⚠️ Both `scipy.stats.kurtosis(x)` and pandas `x.kurt()` return **excess** kurtosis (normal = 0), not kurtosis (normal = 3). pandas also applies a small-sample correction: here it returns 3.32 instead of −0.17. With $n = 5$, do not interpret kurtosis at all.

**Resources:** Rice ch. 10.

---

## Covariance

**Definition:** whether two variables move **together** (positive) or in **opposite directions** (negative). Its size depends on the units of both variables (e.g. °C × kWh), so it cannot be compared across datasets.

**Formula**

| Population | Sample |
|---|---|
| $\sigma_{xy} = \dfrac{\sum_{i=1}^{N}(x_i - \mu_x)(y_i - \mu_y)}{N}$ | $s_{xy} = \dfrac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{n - 1}$ |



---

## Correlation

**Definition:** covariance standardised to the range $[-1, +1]$, so it is unit-free. **Pearson's $r$** measures the strength of the **linear** relationship between two variables.
- $r = +1$: perfect positive linear relationship; $r = 0$: no *linear* relationship; $r = -1$: perfect negative

**Formula**

$$r = \frac{s_{xy}}{s_x\, s_y} = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i - \bar{x})^2}\;\sqrt{\sum_{i=1}^{n}(y_i - \bar{y})^2}}$$

**Spearman's $\rho$** is Pearson's $r$ computed on the **ranks** of the data: it measures any **monotonic** relationship (not only linear) and is robust to outliers.


---

## Summary table

| Measure | Describes | Robust to outliers? |
|---|---|---|
| Mean | Centre | No |
| Median | Centre | Yes |
| Mode | Most frequent value | Yes |
| Variance, standard deviation | Spread | No |
| Range | Spread | No |
| IQR | Spread | Yes |
| Coefficient of variation | Relative spread | No |
| Skewness | Asymmetry | No |
| Kurtosis (excess) | Tail heaviness | No |
| Covariance, correlation | Joint variation of two variables | No (Spearman: yes) |

The standard error and confidence intervals, which describe the uncertainty of an **estimate** rather than the data, are on the page [Estimations and confidence intervals](https://github.com/francescaconselvan/time_series_forecasting/wiki/Estimations-and-confidence-intervals).
