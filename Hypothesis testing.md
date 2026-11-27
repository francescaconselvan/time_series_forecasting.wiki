# Hypothesis Testing

**Definition:** a hypothesis test uses sample data to decide whether a claim about a **population** is supported by the evidence. Because we only observe a sample, the decision is always made under uncertainty: a test tells us how surprising our data would be if the claim were true — it never proves anything with certainty.

> Population, sample, standard error and confidence intervals: see [Descriptive statistics](https://github.com/francescaconselvan/time_series_forecasting/wiki/Descriptive-statistics) and [Estimations and confidence intervals](https://github.com/francescaconselvan/time_series_forecasting/wiki/Estimations-and-confidence-intervals).

**Running example:** a coffee machine is supposed to fill cups with **200 ml**. We measure **25 cups** and find an average of **197.6 ml**. Is the machine really under-filling, or is the difference just chance?

---

## 1. Null and alternative hypothesis

**Definition**
- **$H_0$ — null hypothesis:** the default claim, "nothing special is going on". It is the hypothesis we try to find evidence *against*.
- **$H_1$ — alternative hypothesis:** what we conclude if the data provide enough evidence against $H_0$.

**Example**
- $H_0$: the machine works correctly — on average it fills 200 ml.
- $H_1$: the machine does not fill 200 ml on average.

The hypotheses are always about the **population** (all the cups the machine fills), never about the sample: we already know that our 25 cups average 197.6 ml, not 200.

---

## 2. Test statistic

**Definition:** a single number computed from the sample that measures **how far the data are from what $H_0$ predicts**. It is expressed in units of standard error, so that we can judge whether the distance is large or small given the natural variability of the data.

In words:

$$\text{test statistic} = \frac{\text{what we observe} - \text{what } H_0 \text{ predicts}}{\text{standard error}}$$

If $H_0$ is true, the test statistic follows a known distribution, which tells us which values are normal and which are surprising.

**Example:** the average of 197.6 ml is **2.4 standard errors below** the 200 ml claimed by $H_0$ (test statistic $t = -2.40$).

---

## 3. Significance level and p-value

**Definition**
- **Significance level $\alpha$:** the threshold chosen **before** looking at the data, usually **0.05** (5%). It is the risk we accept of rejecting $H_0$ when it is actually true.
- **p-value:** the probability of obtaining a result **at least as extreme as the one observed, if $H_0$ were true**. The smaller the p-value, the more surprising the data would be under $H_0$, and the stronger the evidence against it.

![p-value and rejection region](images/p-value.png)

If the p-value is smaller than or equal to $\alpha$, we **reject $H_0$**; otherwise we **fail to reject $H_0$** — which is not the same as proving that $H_0$ is true.

**Example:** if the machine really filled 200 ml on average, a sample of 25 cups as far from 200 ml as ours would occur only 2.5% of the time ($p = 0.025$). Since $0.025 \le 0.05$, we reject $H_0$: the machine is under-filling.

---

## 4. Hypothesis tests and confidence intervals

**Definition:** a test and a confidence interval tell the same story. At the 5% level, $H_0$ is rejected exactly when the value it claims lies **outside the 95% confidence interval**.

**Example:** the 95% confidence interval for the average fill is **195.5 to 199.7 ml**. The value 200 ml is outside the interval → reject $H_0$, the same conclusion as the p-value.

The confidence interval is often more informative than the p-value alone: it shows **how large** the difference plausibly is (here, between about 0.3 and 4.5 ml), not only whether there is one.

---

## Summary table

| Concept | What it means | Coffee machine example |
|---|---|---|
| $H_0$ (null hypothesis) | Default claim, "nothing special is going on" | The machine fills 200 ml on average |
| $H_1$ (alternative hypothesis) | What we conclude if the data contradict $H_0$ | The machine does not fill 200 ml on average |
| Test statistic | How far the data are from $H_0$, in standard errors | 2.4 standard errors below 200 ml |
| Significance level $\alpha$ | Threshold chosen in advance; risk of wrongly rejecting $H_0$ | 0.05 |
| p-value | How surprising the data would be if $H_0$ were true | 0.025 |
| Decision | Reject $H_0$ if p-value ≤ $\alpha$; otherwise fail to reject (≠ accept) | Reject $H_0$: the machine under-fills |
| Confidence interval | Same conclusion as the test; also shows the size of the effect | 195.5–199.7 ml, excludes 200 |

**Resources:** Békés & Kézdi ch. 5 and 6; Nield ch. 3; StatQuest videos on p-values and hypothesis testing ([YouTube](https://www.youtube.com/@statquest)).
