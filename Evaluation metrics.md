# Evaluation Metrics (Regression)

**Notation:** $y_i$ = actual value, $\hat{y}_i$ = predicted (forecast) value, $n$ = number of observations.

---

## 1) MAE — Mean Absolute Error

$$MAE = \frac{1}{n}\sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert$$

**Information:** measures the accuracy of the model. A good starting point.

**Con:** it weights all errors in proportion to their size, so large errors are not penalised more than small ones (outliers do not dominate).

**Value interpretation:** on average, the predictions deviate by approximately [MAE value] from the real data. The lower the value, the more accurate the model.

---

## 2) MSE — Mean Squared Error

$$MSE = \frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

**Pro:** it penalises large errors. E.g. an error of 10 units counts four times as much as an error of 5 units ($10^2 = 100$ vs $5^2 = 25$).

---

## 3) RMSE — Root Mean Squared Error

$$RMSE = \sqrt{MSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

**Useful for:** it penalises large errors, and tells us how much our predictions deviate from the actual values.

**Value interpretation:** the lower the value, the more accurate the model.

---

## 4) MPE — Mean Percentage Error

$$MPE = \frac{100\%}{n}\sum_{i=1}^{n} \frac{y_i - \hat{y}_i}{y_i}$$

**Information:** measures the **bias** of the model, but **not the accuracy** (for accuracy, use MAPE).

---

## 5) MAPE — Mean Absolute Percentage Error

$$MAPE = \frac{100\%}{n}\sum_{i=1}^{n} \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$$

**Information:** average absolute percentage deviation from the actual values.

**Value interpretation:** e.g. MAPE = 15% → on average, the predicted values deviate 15% from the real values.

---

## Summary table

| Metric | Formula | Information | Value interpretation |
|---|---|---|---|
| MAE | $\frac{1}{n}\sum \lvert y_i - \hat{y}_i \rvert$ | Accuracy; all errors weighted in proportion to their size | Average deviation from the real data; lower = more accurate |
| MSE | $\frac{1}{n}\sum (y_i - \hat{y}_i)^2$ | Penalises large errors | — |
| RMSE | $\sqrt{MSE}$ | Penalises large errors; how much predictions deviate from actual values | Lower = more accurate |
| MPE | $\frac{100\%}{n}\sum \frac{y_i - \hat{y}_i}{y_i}$ | Bias, not accuracy | — |
| MAPE | $\frac{100\%}{n}\sum \left\lvert \frac{y_i - \hat{y}_i}{y_i} \right\rvert$ | Accuracy in % | E.g. 15% = predictions deviate 15% on average from the real values |
