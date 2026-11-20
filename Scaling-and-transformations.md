# Scaling and Transformations

## 1) Min–max scaling (0–1 range)

$$x_{\text{scaled}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

**Example**

$x = [10,\ 11,\ 18,\ 15,\ 20]$

$x_{\text{scaled}} = [0,\ 0.1,\ 0.8,\ 0.5,\ 1]$

**Pros**
- Simple
- Maintains the relationship between the data

**Cons**
- Sensitive to outliers

---

## 2) Log transformation

$$\log(x)$$

**Pros**
- Compresses large values and is good for right-skewed data

*(Sketch: a right-skewed distribution becomes approximately symmetric after the log transformation.)*
