# Evaluation Metrics (Regression)

**Notation:** $y_i$ = actual value, $\hat{y}_i$ = predicted (forecast) value, $n$ = number of observations.

Each metric below is described with the same four headings: **Measures**, **Pros**, **Cons** and **Interpretation**. The interpretation of every metric uses the same running example, so you can compare what each metric tells you about the same forecast.

---

## Running example

A bakery uses a model to forecast how many loaves of bread it will sell each day. Over 5 days, the forecasts and the actual sales were:

| Day | Actual sales $y_i$ | Forecast $\hat{y}_i$ | Error $y_i - \hat{y}_i$ | $\lvert y_i - \hat{y}_i \rvert$ | $(y_i - \hat{y}_i)^2$ | % error $\frac{y_i - \hat{y}_i}{y_i}$ | $\lvert$% error$\rvert$ |
|---|---|---|---|---|---|---|---|
| 1 | 100 | 90 | +10 | 10 | 100 | +10.00% | 10.00% |
| 2 | 120 | 125 | −5 | 5 | 25 | −4.17% | 4.17% |
| 3 | 80 | 85 | −5 | 5 | 25 | −6.25% | 6.25% |
| 4 | 150 | 130 | +20 | 20 | 400 | +13.33% | 13.33% |
| 5 | 110 | 105 | +5 | 5 | 25 | +4.55% | 4.55% |
| **Sum** | | | **+25** | **45** | **575** | **+17.46%** | **38.30%** |

A positive error means the forecast was **too low** (under-prediction: the bakery would have baked too little and run out of bread); a negative error means it was **too high** (over-prediction: bread left over at the end of the day). Note day 4: the bakery sold 20 loaves more than forecast, a much larger error than on the other days.

---

## 1) MAE — Mean Absolute Error

$$MAE = \frac{1}{n}\sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert$$

**What**: It is the average size of the errors, ignoring their sign.

**What for**: It measures the model's **prediction accuracy**, but it doesn't shows whether the errors are due to over- or under-prediction. it is a good starting point for model evaluation.  of the model. 

**Pros**
- Easy to interpret: it is in the same units as the data.
- Robust to outliers: every error counts in proportion to its size, so a few large errors do not dominate.
- A good starting point.

**Cons**
- Does not penalise large errors more than small ones; if large errors are especially costly, use RMSE.
- Scale-dependent: cannot be compared across series with different units or levels.

**Interpretation:** on average, the predictions deviate by approximately [MAE value] from the actual values. Lower = more accurate.

*Example:* $MAE = \frac{45}{5} = 9$ loaves → on average, the forecast is off by **9 loaves** per day, too high or too low. Every error counts equally: the miss of 20 loaves on day 4 counts exactly twice as much as the miss of 10 loaves on day 1.

---

## 2) MSE — Mean Squared Error

$$MSE = \frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

It measures the **accuracy** of the model: the average squared error.

**Pros**
- Penalises large errors: e.g. an error of 10 units counts four times as much as an error of 5 units ($10^2 = 100$ vs $5^2 = 25$).
- Smooth and differentiable, so it is the standard **loss function** for fitting models (e.g. least squares).

**Cons**
- Hard to interpret: it is in **squared** units (e.g. loaves², which has no practical meaning).
- Sensitive to outliers: one large error can dominate the value.
- Scale-dependent.

**Interpretation:** no direct reading in the units of the data; use it to compare models on the same data. Lower = more accurate.

*Example:* $MSE = \frac{575}{5} = 115$ loaves² → this number cannot be read as "115 loaves off"; it only says something when compared with the MSE of another model on the same 5 days. Note that day 4 alone contributes 400 of the 575 (≈ 70%): squaring makes the single large error dominate.

---

## 3) RMSE — Root Mean Squared Error

$$RMSE = \sqrt{MSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

**Measures:** the **accuracy** of the model: the typical size of the errors, with large errors weighted more.

**Pros**
- Penalises large errors, like MSE.
- Easy to interpret: it is back in the same units as the data.

**Cons**
- Sensitive to outliers, like MSE.
- Scale-dependent.

**Interpretation:** the predictions typically deviate by about [RMSE value] from the actual values. Lower = more accurate. RMSE is always $\ge$ MAE; a large gap between the two means a few large errors.

*Example:* $RMSE = \sqrt{115} \approx 10.7$ loaves → the forecast is typically off by about **10.7 loaves** per day. This is higher than the MAE (9 loaves) because the large error of 20 loaves on day 4 is weighted more heavily. If all five errors had been the same size, RMSE and MAE would be equal.

---

## 4) MPE — Mean Percentage Error

$$MPE = \frac{100\%}{n}\sum_{i=1}^{n} \frac{y_i - \hat{y}_i}{y_i}$$

**Measures:** the **bias** of the model, but **not the accuracy** (for accuracy, use MAPE).

**Pros**
- Shows the **direction** of the errors: whether the model systematically over- or under-predicts.
- Scale-free (in %), so it can be compared across series.

**Cons**
- Positive and negative errors cancel out: a model with large errors can still have MPE ≈ 0.
- Undefined when an actual value is 0, and unstable when actual values are close to 0.

**Interpretation:** MPE ≈ 0 → no systematic bias. MPE > 0 → the model **under-predicts** on average (e.g. MPE = 5%: predictions are about 5% below the actual values). MPE < 0 → the model **over-predicts**.

*Example:* $MPE = \frac{17.46\%}{5} \approx +3.5\%$ → the model has a slight tendency to **under-predict**: on average, the forecast is about 3.5% below the actual sales. This does **not** mean the forecast is off by only 3.5%: the over-predictions on days 2 and 3 (negative errors) cancel part of the under-predictions on days 1, 4 and 5. For the size of the errors, look at MAPE.

---

## 5) MAPE — Mean Absolute Percentage Error

$$MAPE = \frac{100\%}{n}\sum_{i=1}^{n} \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$$

**Measures:** the **accuracy** of the model as the average absolute percentage deviation from the actual values.

**Pros**
- Easy to communicate: a percentage.
- Scale-free, so it can be compared across series with different units or levels.

**Cons**
- Undefined when an actual value is 0, and explodes when actual values are close to 0.
- Asymmetric: for positive data, over-predictions can produce errors above 100%, while under-predictions are capped at 100%, so it favours models that under-predict.

**Interpretation:** e.g. MAPE = 15% → on average, the predicted values deviate 15% from the actual values. Lower = more accurate.

*Example:* $MAPE = \frac{38.30\%}{5} \approx 7.7\%$ → on average, the forecast deviates **7.7%** from the actual sales, in either direction. It is more than twice the MPE (3.5%) because here the negative errors no longer cancel the positive ones.

---

## Reading the metrics together (running example)

| Metric | Value | What it tells us |
|---|---|---|
| MAE | 9 loaves | Average error size: 9 loaves per day |
| MSE | 115 loaves² | Only useful to compare models; dominated by day 4 |
| RMSE | 10.7 loaves | Typical error size, with large errors weighted more |
| MPE | +3.5% | Slight under-prediction (bias) |
| MAPE | 7.7% | Average error size in %: 7.7% per day |

- **MAE vs RMSE** (9 vs 10.7): RMSE is somewhat larger → there is at least one larger error (day 4). The bigger the gap, the more the errors are driven by a few large misses.
- **MPE vs MAPE** (3.5% vs 7.7%): MPE is positive but much smaller than MAPE → the model tends to under-predict, but its errors go in both directions and partly cancel out in MPE.
- **Absolute vs percentage** (9 loaves vs 7.7%): MAE and RMSE are in loaves and only meaningful for this bakery: an error of 9 loaves is large for a small bakery but tiny for a supermarket selling 2,000 loaves a day. MAPE (7.7%) can be compared directly between the two.

---

## Summary table

| Metric | Formula | Measures | Units | Main pro | Main con |
|---|---|---|---|---|---|
| MAE | $\frac{1}{n}\sum \lvert y_i - \hat{y}_i \rvert$ | Accuracy | Same as data | Easy to interpret; robust to outliers | Does not penalise large errors more |
| MSE | $\frac{1}{n}\sum (y_i - \hat{y}_i)^2$ | Accuracy | Squared | Penalises large errors; standard loss function | Hard to interpret; sensitive to outliers |
| RMSE | $\sqrt{MSE}$ | Accuracy | Same as data | Penalises large errors, in the data's units | Sensitive to outliers |
| MPE | $\frac{100\%}{n}\sum \frac{y_i - \hat{y}_i}{y_i}$ | Bias | % | Shows over- vs under-prediction | Errors cancel out; undefined at $y_i = 0$ |
| MAPE | $\frac{100\%}{n}\sum \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$ | Accuracy | % | Scale-free; easy to communicate | Undefined at $y_i = 0$; favours under-prediction |
