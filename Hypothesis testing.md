# Hypothesis Testing

**Definition:** a hypothesis test uses sample data to decide whether a claim about a **population parameter** (e.g. the population mean $\mu$) is supported by the evidence. Because we only observe a sample, the decision is always made under uncertainty: a test controls *how often* we are wrong, it does not prove anything with certainty.

> Population, sample, standard error and confidence intervals: see [Descriptive statistics](https://github.com/francescaconselvan/time_series_forecasting/wiki/Descriptive-statistics) and [Estimations and confidence intervals](https://github.com/francescaconselvan/time_series_forecasting/wiki/Estimations-and-confidence-intervals).

Running example on this page: a coffee machine is supposed to fill cups with **200 ml**. We measure **25 cups** and find a sample mean $\bar{x} = 197.6$ ml and a sample standard deviation $s = 5$ ml. Is the machine under-filling, or is the difference just chance?

---

## 1. Null and alternative hypothesis

**Definition**
- **$H_0$ — null hypothesis:** the default claim, "nothing special is going on". It is the hypothesis we try to find evidence *against*. It always contains an equality.
- **$H_1$ — alternative hypothesis:** what we conclude if the data provide enough evidence against $H_0$.

**Formula** (test on a mean, $\mu_0$ = value claimed under $H_0$)

| Type of test | $H_0$ | $H_1$ |
|---|---|---|
| Two-tailed | $\mu = \mu_0$ | $\mu \neq \mu_0$ |
| One-tailed (left) | $\mu = \mu_0$ (or $\mu \ge \mu_0$) | $\mu < \mu_0$ |
| One-tailed (right) | $\mu = \mu_0$ (or $\mu \le \mu_0$) | $\mu > \mu_0$ |

**Example:** $H_0$: $\mu = 200$ ml (the machine works correctly); $H_1$: $\mu \neq 200$ ml.

The hypotheses are always about the **population** ($\mu$), never about the sample ($\bar{x}$): we already know that $\bar{x} = 197.6 \neq 200$.

---

## 2. Test statistic

**Definition:** a number computed from the sample that measures **how far the data are from what $H_0$ predicts**, in units of standard error. If $H_0$ is true, the test statistic follows a known distribution (normal, t, $\chi^2$, F…), which tells us which values are "normal" and which are surprising.

**Formula** (one-sample t-test on a mean)

$$t = \frac{\bar{x} - \mu_0}{SE} = \frac{\bar{x} - \mu_0}{s / \sqrt{n}} \qquad \text{with } n - 1 \text{ degrees of freedom}$$

General structure of most test statistics:

$$\text{test statistic} = \frac{\text{estimate} - \text{value under } H_0}{\text{standard error of the estimate}}$$

**Example**

$$SE = \frac{5}{\sqrt{25}} = 1 \qquad t = \frac{197.6 - 200}{1} = -2.40 \qquad df = 24$$

The sample mean is 2.4 standard errors below the value claimed by $H_0$.

---

## 3. Significance level and p-value

**Definition**
- **Significance level $\alpha$:** the probability of rejecting $H_0$ when it is actually true that we are willing to accept. Chosen **before** looking at the data, usually $\alpha = 0.05$ (5%); also 0.01 or 0.10.
- **p-value:** the probability of obtaining a test statistic **at least as extreme as the one observed, if $H_0$ were true**. The smaller the p-value, the more surprising the data would be under $H_0$, and the stronger the evidence against it.
- **Critical value:** the value of the test statistic that cuts off an area $\alpha$ in the tail(s) of the distribution under $H_0$. Values beyond it form the **rejection region**.

![p-value and rejection region](images/p-value.png)

**Formula** (two-tailed t-test)

$$p = P\big(|T_{n-1}| \ge |t_{\text{observed}}|\big) = 2 \cdot P\big(T_{n-1} \le -|t_{\text{observed}}|\big)$$

**Example:** with $t = -2.40$ and 24 degrees of freedom, $p = 0.025$.

---

## 4. Decision rule

| p-value | Decision | Conclusion |
|---|---|---|
| $p \le \alpha$ | **Reject $H_0$** | The result is **statistically significant**: the data support $H_1$ |
| $p > \alpha$ | **Fail to reject $H_0$** | Not enough evidence against $H_0$ |

Equivalent rule: reject $H_0$ when the test statistic falls in the **rejection region**, i.e. $|t| \ge$ critical value.

**Example:** $p = 0.025 \le 0.05$ → reject $H_0$. Equivalently, $|t| = 2.40 \ge 2.06$ (critical value for $\alpha = 0.05$, two-tailed, 24 df). The data indicate that the machine fills **less than 200 ml on average**.

> ⚠️ **"Fail to reject" is not "accept".** A large p-value does not prove that $H_0$ is true: the sample may simply be too small or too noisy to detect a difference. Absence of evidence is not evidence of absence.
>
> ⚠️ The p-value is **not** the probability that $H_0$ is true, and $1 - p$ is not the probability that $H_1$ is true.

---

## 5. One-tailed vs two-tailed tests

**Definition**
- **Two-tailed test:** $H_1$ allows a difference in **either direction** ($\neq$). $\alpha$ is split between the two tails ($\alpha/2$ each).
- **One-tailed test:** $H_1$ specifies **one direction** ($<$ or $>$). All of $\alpha$ is in one tail, so the critical value is smaller and it is easier to reject $H_0$ — but only in the chosen direction.

**Example**

![One-tailed vs two-tailed test](images/one-vs-two-tailed.png)

| | $H_1$ | Critical value ($\alpha = 0.05$) | p-value |
|---|---|---|---|
| Two-tailed | $\mu \neq 200$ | ±2.06 | 0.025 |
| One-tailed (left) | $\mu < 200$ | −1.71 | 0.012 |

The direction must be chosen **before** seeing the data and justified by the question (e.g. a consumer association only cares about under-filling). Choosing a one-tailed test after seeing the result, to get a smaller p-value, is not legitimate. When in doubt, use two-tailed (the default in most software).

---

## 6. Steps of a hypothesis test

1. **State the hypotheses** $H_0$ and $H_1$ (one- or two-tailed).
2. **Choose the significance level** $\alpha$ (usually 0.05).
3. **Choose the test** and check its assumptions (e.g. independent observations; for the t-test with small samples, approximately normal data).
4. **Compute the test statistic** from the sample.
5. **Compute the p-value** (or find the critical value).
6. **Decide:** reject or fail to reject $H_0$.
7. **Interpret in words**, in the context of the problem — including the size of the effect, not only its significance.

**Example:** (1) $H_0$: $\mu = 200$, $H_1$: $\mu \neq 200$ → (2) $\alpha = 0.05$ → (3) one-sample t-test → (4) $t = -2.40$ → (5) $p = 0.025$ → (6) reject $H_0$ → (7) on average the machine under-fills by about 2.4 ml (95% CI: 195.5 to 199.7 ml).

```python
from scipy import stats
cups = ...                                            # array of 25 measurements
stats.ttest_1samp(cups, popmean=200)                  # two-tailed
stats.ttest_1samp(cups, popmean=200, alternative="less")   # one-tailed (left)

# from summary statistics
t = (197.6 - 200) / (5 / 25**0.5)                     # -2.40
p = 2 * stats.t.cdf(-abs(t), df=24)                   # 0.025
```

---

## 7. Type I and Type II errors

**Definition:** because the decision is based on a sample, it can be wrong in two ways.

| | $H_0$ is true | $H_0$ is false |
|---|---|---|
| **Reject $H_0$** | **Type I error** (false positive) — probability $\alpha$ | ✔ Correct — probability = **power** $= 1 - \beta$ |
| **Fail to reject $H_0$** | ✔ Correct — probability $1 - \alpha$ | **Type II error** (false negative) — probability $\beta$ |

**Power:** the probability of rejecting $H_0$ when it is false, i.e. of detecting a real effect. It increases with:
- a larger **sample size** $n$ (smaller standard error)
- a larger **true effect** (difference between the true $\mu$ and $\mu_0$)
- a larger $\alpha$
- less **variability** in the data

There is a trade-off: lowering $\alpha$ (e.g. from 0.05 to 0.01) reduces Type I errors but increases Type II errors, for the same sample size.

**Example**
- Type I error: we conclude the machine under-fills and send it for repair, but it actually works correctly.
- Type II error: the machine really under-fills, but our sample of 25 cups is not enough to detect it.

---

## 8. Hypothesis tests and confidence intervals

**Definition:** a two-tailed test at level $\alpha$ and a $(1 - \alpha)$ confidence interval give the **same decision**: $H_0$: $\mu = \mu_0$ is rejected at $\alpha = 0.05$ exactly when $\mu_0$ lies **outside** the 95% confidence interval.

**Formula**

$$\bar{x} \pm t_{n-1,\,1-\alpha/2} \cdot \frac{s}{\sqrt{n}}$$

**Example:** $197.6 \pm 2.06 \times 1 = [195.5,\ 199.7]$ ml. The value 200 is outside the interval → reject $H_0$, consistent with $p = 0.025$.

The confidence interval is often more informative than the p-value alone: it shows **how large** the effect plausibly is, not only whether it is different from zero.

---

## 9. Common hypothesis tests

| Test | Question | $H_0$ | Python |
|---|---|---|---|
| **One-sample t-test** | Is the mean equal to a given value? | $\mu = \mu_0$ | `scipy.stats.ttest_1samp` |
| **Two-sample t-test** (Welch) | Do two independent groups have the same mean? | $\mu_1 = \mu_2$ | `scipy.stats.ttest_ind(a, b, equal_var=False)` |
| **Paired t-test** | Did the mean change between two measurements on the same units (before/after)? | mean difference $= 0$ | `scipy.stats.ttest_rel` |
| **Chi-square test of independence** | Are two categorical variables related? | The variables are independent | `scipy.stats.chi2_contingency` |
| **Test on a correlation** | Is the correlation different from 0? | $\rho = 0$ | `scipy.stats.pearsonr` |
| **t-test on a regression coefficient** | Is the slope different from 0? | $b = 0$ | `res.pvalues` in statsmodels — see [Regression and linear regression](https://github.com/francescaconselvan/time_series_forecasting/wiki/Regression-and-linear-regression) |
| **Normality tests** (Shapiro–Wilk, Jarque–Bera) | Are the data normally distributed? | The data are normal | `scipy.stats.shapiro`, `scipy.stats.jarque_bera` |

Time series have their own tests — e.g. ADF and KPSS for stationarity, Ljung–Box for autocorrelated residuals. They follow exactly the same logic; what changes is the content of $H_0$. Always check **what $H_0$ states** before reading a p-value: for some tests (e.g. normality tests, KPSS) $H_0$ is the "desired" situation, so a *large* p-value is the good news. See [Stationarity and non-stationarity](https://github.com/francescaconselvan/time_series_forecasting/wiki/Time-series-patterns).

---

## 10. Pitfalls

- **Statistical vs practical significance:** with very large samples (e.g. years of half-hourly data), even tiny, irrelevant differences become "significant". With small samples, important differences can be non-significant. Always report the size of the effect (e.g. with a confidence interval).
- **Multiple testing:** running many tests at $\alpha = 0.05$ produces about 5% false positives by chance — e.g. testing 40 lags of an autocorrelation function, about 2 will look significant even if there is no autocorrelation.
- **Independence:** most classical tests assume independent observations. Time series observations are usually autocorrelated, which makes standard errors too small and p-values too optimistic.
- **p-hacking:** changing the test, the hypotheses or the data until $p \le 0.05$ invalidates the result. Decide the analysis before looking at the outcome.

---

## Summary table

| Concept | Definition | Formula / rule | Example (coffee machine) |
|---|---|---|---|
| $H_0$ | Default claim, tested against the data | Contains an equality: $\mu = \mu_0$ | $\mu = 200$ ml |
| $H_1$ | Conclusion if $H_0$ is rejected | $\mu \neq \mu_0$, $\mu < \mu_0$ or $\mu > \mu_0$ | $\mu \neq 200$ ml |
| Test statistic | Distance of the data from $H_0$, in standard errors | $t = (\bar{x} - \mu_0)/(s/\sqrt{n})$ | $t = -2.40$, 24 df |
| Significance level $\alpha$ | Accepted probability of a Type I error | Usually 0.05 | 0.05 |
| p-value | Probability of a result at least as extreme as observed, if $H_0$ is true | Small p = strong evidence against $H_0$ | 0.025 |
| Critical value | Boundary of the rejection region | Depends on $\alpha$, tails and distribution | ±2.06 |
| Decision | Reject or fail to reject $H_0$ | Reject if $p \le \alpha$ (or statistic beyond critical value) | Reject $H_0$ |
| One- vs two-tailed | Direction of $H_1$ | Two-tailed: $\alpha/2$ per tail; one-tailed: $\alpha$ in one tail | Two-tailed p = 0.025; one-tailed p = 0.012 |
| Type I error | Rejecting a true $H_0$ (false positive) | Probability $\alpha$ | Repairing a machine that works |
| Type II error | Not rejecting a false $H_0$ (false negative) | Probability $\beta$ | Missing a real under-filling |
| Power | Probability of detecting a real effect | $1 - \beta$; grows with $n$ and effect size | — |
| Confidence interval | Same decision as a two-tailed test | Reject $H_0$ if $\mu_0$ is outside the $(1-\alpha)$ CI | [195.5, 199.7] excludes 200 |

**Resources:** Békés & Kézdi ch. 5 (generalising from data) and ch. 6 (testing hypotheses); Nield ch. 3; Rice ch. 9; StatQuest videos on p-values and hypothesis testing ([YouTube](https://www.youtube.com/@statquest)).
