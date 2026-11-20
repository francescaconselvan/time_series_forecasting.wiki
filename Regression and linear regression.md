# Regression and Linear Regression

## 1. Regression analysis

**Definition:** regression analysis describes **how the average value of $y$ differs for different values of $x$**.

- $y$ is the **dependent** variable (outcome, target): what we want to explain or predict
- $x$ is the **explanatory** variable (predictor, regressor, feature)

### History of regression

The term was introduced by the English scientist **Francis Galton** at the end of the 19th century (Galton, 1886), in a study of the heights of parents and their adult children. He observed that:

- children's heights are **positively related** to their parents' heights: taller parents tend to have taller children. (The relationship is not *proportional*: the slope of the line is smaller than 1.)
- children's heights show a **tendency toward the mean**: very tall (or very short) parents tend to have children who are, on average, **less extreme** than themselves. Extreme parental heights do **not** correspond to equally extreme heights in the children.

Galton called this "regression towards mediocrity" — today **regression to the mean** — and the name *regression* stuck to the whole method.

Galton, F. (1886). Regression towards mediocrity in hereditary stature. *Journal of the Anthropological Institute*, 15, 246–263.

### Key concepts

1. **Regression is about a conditional expectation, $E(y \mid x)$.**  
   $E(y \mid x)$ is the **expected (average) value** of $y$ among observations with a given value of $x$. It is a *conditional expectation*, not a conditional probability: it gives an average value of $y$, not the probability of an event.

2. **Regression is a model for the conditional mean.**

   $$y^E = E(y \mid x) = f(x)$$

   $y^E$ ("expected $y$") is the value of $y$ we expect for a given $x$. Regression analysis estimates the function $f$ from the data. Linear regression (section 2) is the special case where $f$ is a straight line.

3. **Regression describes the pattern of association between $y$ and $x$.**  
   It shows the **direction** (does $y$ tend to be higher or lower when $x$ is higher?), the **shape** (linear or not) and the **size** of the difference in $y$. It is related to correlation, but not the same:

   | | Correlation | Regression |
   |---|---|---|
   | Symmetric? | Yes: $r(x, y) = r(y, x)$ | No: regressing $y$ on $x$ ≠ regressing $x$ on $y$ |
   | Tells you | How **strong** the linear association is (−1 to +1) | **How much** $y$ differs, on average, with $x$ (in the units of $y$) |

> **NB — correlation (and regression) is not causation.**
> Ice-cream sales and shark attacks are positively correlated: both increase in summer. A regression of shark attacks on ice-cream sales would show a positive slope, yet banning ice cream would not save a single swimmer. A third variable — hot weather, which brings more people to the beach and to the ice-cream stand — drives both. Such a variable is called a **confounder**.



---

## 2. Linear regression
Linear regression estimates how much a dependent variable changes in relation to one or more dependent variables. 

Examples:   
- is the height associated with the weigth of a person?
- is the heigth associated with the weigth, the sex and the diet of a person?

-----------



$$\hat{y} = a + b\,x$$

- $\hat{y}$ — the value of $y$ predicted by the line (the estimate of $y^E$)
- $a$ — **intercept**: the value of the line where it crosses the $y$ axis, i.e. the predicted $y$ when $x = 0$
- $b$ — **slope**: $y$ is on average $b$ units higher for observations with one unit higher $x$

(Some textbooks write $y = bx + a$, or $y^E = \alpha + \beta x$ as in Békés & Kézdi: same line, different notation.)

![Line equation: intercept and slope](images/line-equation.png)

### Main ideas

1. Find the **best-fitting line** to the data → **least squares**
2. Quantify how well the line describes the data → **$R^2$**
3. Check whether the relationship could be due to chance → **significance of the slope**

---

### 2.1 Find the best-fitting line — least squares

**Residual:** the vertical distance between an observed value and the line:

$$e_i = y_i - \hat{y}_i = y_i - (a + b\,x_i)$$

**Squared residual:** $e_i^2$. Residuals are squared so that positive and negative residuals do not cancel out (with an intercept, the residuals of the least-squares line **always sum to zero**) and so that large errors weigh more.

**Least squares** is the method that finds the line with the **minimum sum of squared residuals (SSR)**:

$$\text{SSR}(a, b) = \sum_{i=1}^{n} \big(y_i - (a + b\,x_i)\big)^2 \;\to\; \min$$

![Residuals and squared residuals](images/squared-residuals.png)

#### How

1. **Start with a horizontal line at the mean** $\bar{y}$ (slope 0). Its sum of squared residuals is

   $$\text{SS(mean)} = (\bar{y} - y_1)^2 + (\bar{y} - y_2)^2 + \dots + (\bar{y} - y_n)^2 = \sum_{i=1}^{n}(y_i - \bar{y})^2$$

   Among all horizontal lines, the one at $\bar{y}$ has the smallest SSR.

   ![Step 1: horizontal line at the mean](images/ls-step1-mean.png)

2. **Rotate the line**: compute the SSR for lines with different slopes. For each observation the squared residual is $\big((a + b\,x_i) - y_i\big)^2$, where $a + b\,x_i = \hat{y}_i$ is the value of the line at $x_i$.

   ![Step 2: residual of one point from a tilted line](images/ls-step2-line.png)

3. **Take the minimum**: plotting the SSR against the slope gives a U-shaped curve. At its minimum the curve is flat — the **derivative is 0**. Setting the derivatives of SSR with respect to $a$ and $b$ to zero gives the solution:

   $$b = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2} = \frac{\mathrm{Cov}(x, y)}{\mathrm{Var}(x)} \qquad\qquad a = \bar{y} - b\,\bar{x}$$

   Consequences: the least-squares line always passes through the point $(\bar{x}, \bar{y})$, and $b = r\,\dfrac{s_y}{s_x}$ — the slope has the same sign as the correlation ([Descriptive statistics](https://github.com/francescaconselvan/time_series_forecasting/wiki/Descriptive-statistics)).

![Sum of squared residuals as a function of the slope](images/least-squares-curve.png)

4. **Result**: the line $\hat{y} = a + b\,x$ with these values of $a$ and $b$.

   ![Step 4: the least-squares line](images/ls-step4-result.png)

#### Example — mouse weight and mouse size

| Mouse | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Weight $x$ | 1.0 | 1.5 | 2.5 | 3.0 | 4.0 | 4.5 | 5.5 |
| Size $y$ | 0.48 | 1.57 | 2.65 | 1.94 | 2.92 | 4.11 | 4.19 |

$\bar{x} = 3.14$, $\bar{y} = 2.55$, $b = 0.78$, $a = 2.55 - 0.78 \times 3.14 = 0.10$

$$\hat{y} = 0.10 + 0.78\,x$$

- **Slope:** a mouse that is one unit heavier is, on average, 0.78 units larger.
- **Intercept:** 0.10 is the predicted size of a mouse that weighs 0. It anchors the line but has no practical meaning — no mouse weighs 0, and $x = 0$ lies outside the observed data (**extrapolation**).

```python
import statsmodels.api as sm
x = [1.0, 1.5, 2.5, 3.0, 4.0, 4.5, 5.5]
y = [0.48, 1.57, 2.65, 1.94, 2.92, 4.11, 4.19]
res = sm.OLS(y, sm.add_constant(x)).fit()
print(res.params)      # [0.10, 0.78]  → a, b
print(res.rsquared)    # 0.886
```

---

### 2.2 $R^2$ — how much of the variation is explained

**Definition:** $R^2$ (coefficient of determination) is the **share of the variation in $y$ that is explained by $x$** through the regression line. It ranges from 0 (the line is no better than the mean) to 1 (all points lie on the line).

**Formula** — compare the squared residuals around the mean with those around the fitted line:

$$R^2 = \frac{\text{SS(mean)} - \text{SS(fit)}}{\text{SS(mean)}} = 1 - \frac{\text{SS(fit)}}{\text{SS(mean)}}$$

with $\text{SS(mean)} = \sum (y_i - \bar{y})^2$ and $\text{SS(fit)} = \sum (y_i - \hat{y}_i)^2$. Dividing both by $n$ turns them into variances, so equivalently $R^2 = \dfrac{\mathrm{Var(mean)} - \mathrm{Var(fit)}}{\mathrm{Var(mean)}}$.

![Residuals around the mean (left) and around the least-squares line (right)](images/regression-mean-vs-fit.png)

The **sum of squared residuals** around the fitted line is always smaller than or equal to the one around the mean, $\text{SS(fit)} \le \text{SS(mean)}$ (equal only if the best slope is 0), so $R^2 \ge 0$. (The plain sum of residuals is zero in both cases.)

In simple linear regression, $R^2$ is the square of the correlation coefficient: $R^2 = r^2$.

#### Interpretation

| $R^2$ | Interpretation |
|---|---|
| 0.3 | Mouse weight explains 30% of the variation in mouse size |
| 0.6 | Mouse weight explains 60% of the variation in mouse size |

#### Example

From the figure above: $\text{SS(mean)} = 10.89$, $\text{SS(fit)} = 1.24$

$$R^2 = \frac{10.89 - 1.24}{10.89} = 0.886$$

Mouse weight explains about 89% of the variation in mouse size; equivalently $r = \sqrt{0.886} = 0.94$.

#### Careful

- "Explains" is meant statistically, **not causally**.
- A high $R^2$ does not prove the relationship is linear: always look at the scatter plot and the residuals.
- In time series, two trending variables can give a very high $R^2$ without any real relationship (**spurious regression**, Granger & Newbold, 1974).

---

### 2.3 Is the relationship due to chance?

With few observations, a line can fit well just by chance. The regression output tests $H_0: b = 0$ (no linear relationship) with a **t-test** on the slope; in simple linear regression this is equivalent to the **F-test** on $R^2$. A small p-value (≤ 0.05) means the relationship is unlikely to be due to chance alone. In statsmodels: `res.summary()`, `res.pvalues`. See [Hypothesis testing](https://github.com/francescaconselvan/time_series_forecasting/wiki/Hypothesis-testing).

**Resources:** Békés & Kézdi ch. 7 (simple regression) and ch. 9 (generalising results of a regression); Nield ch. 5; StatQuest, *Linear Regression, Clearly Explained* ([YouTube](https://www.youtube.com/@statquest)); Granger, C.W.J. & Newbold, P. (1974). Spurious regressions in econometrics. *Journal of Econometrics*, 2(2), 111–120.
