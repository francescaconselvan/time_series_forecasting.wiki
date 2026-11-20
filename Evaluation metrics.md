# Evaluation Metrics (Regression)

**Notation:** $y_i$ = actual value, $\hat{y}_i$ = predicted (forecast) value, $n$ = number of observations.

Each metric below is described with the same four headings: **Measures**, **Pros**, **Cons** and **Interpretation**.

---

## 1) MAE — Mean Absolute Error

$$MAE = \frac{1}{n}\sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert$$

**Measures:** the **accuracy** of the model: the average size of the errors, ignoring their sign.

**Pros**
- Easy to interpret: it is in the same units as the data (e.g. kWh).
- Robust to outliers: every error counts in proportion to its size, so a few large errors do not dominate.
- A good starting point.

**Cons**
- Does not penalise large errors more than small ones; if large errors are especially costly, use RMSE.
- Scale-dependent: cannot be compared across series with different units or levels.

**Interpretation:** on average, the predictions deviate by approximately [MAE value] from the actual values. Lower = more accurate.

---

## 2) MSE — Mean Squared Error

$$MSE = \frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

**Measures:** the **accuracy** of the model: the average squared error.

**Pros**
- Penalises large errors: e.g. an error of 10 units counts four times as much as an error of 5 units ($10^2 = 100$ vs $5^2 = 25$).
- Smooth and differentiable, so it is the standard **loss function** for fitting models (e.g. least squares).

**Cons**
- Hard to interpret: it is in **squared** units (e.g. kWh²).
- Sensitive to outliers: one large error can dominate the value.
- Scale-dependent.

**Interpretation:** no direct reading in the units of the data; use it to compare models on the same data. Lower = more accurate.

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

---

## Summary table

| Metric | Formula | Measures | Units | Main pro | Main con |
|---|---|---|---|---|---|
| MAE | $\frac{1}{n}\sum \lvert y_i - \hat{y}_i \rvert$ | Accuracy | Same as data | Easy to interpret; robust to outliers | Does not penalise large errors more |
| MSE | $\frac{1}{n}\sum (y_i - \hat{y}_i)^2$ | Accuracy | Squared | Penalises large errors; standard loss function | Hard to interpret; sensitive to outliers |
| RMSE | $\sqrt{MSE}$ | Accuracy | Same as data | Penalises large errors, in the data's units | Sensitive to outliers |
| MPE | $\frac{100\%}{n}\sum \frac{y_i - \hat{y}_i}{y_i}$ | Bias | % | Shows over- vs under-prediction | Errors cancel out; undefined at $y_i = 0$ |
| MAPE | $\frac{100\%}{n}\sum \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$ | Accuracy | % | Scale-free; easy to communicate | Undefined at $y_i = 0$; favours under-prediction |
