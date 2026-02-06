# STATIONARITY and NON-STATIONARITY

## Definitions

**STATIONARY**: Statistical components (mean, variance) are CONSTANT

**NON-STATIONARY**: Statistical components are NOT constant
- Trend
- Seasonality
- Random Walk

**STOCHASTIC**: Variable changes randomly - we cannot predict what is going to happen, but we can predict its probability

### Examples
- **Financial market** - stock price can be random
- **Queue theory** - people queuing at the counter can vary by the number of people coming to the supermarket

---

## HOW TO ASSESS STATIONARITY - UNIT ROOT TEST (ρ) ADF (see below)

**H0 = null hypothesis** - data are NOT stationary  
**H1 = alternative hypothesis** - data are stationary

### Outcome: Reject or accept H0
- p > 0.05 → accept H0
- p ≤ 0.05 → accept H1

---

## TYPES of STATIONARY TESTS:

1. **AUGMENTED DICKEY-FULLER TEST (ADF)** - used to test stationarity; if time series needs to be differenced

2. **KWIATKOWSKI-PHILIPPS-SCHMIDT-SHINS TEST (KPSS)** - tests if time series is already stationary

---

# HOW TO MAKE DATA STATIONARY?

## 1) LOG
→ makes the variance constant

## 2) DIFFERENCING
→ makes the mean constant

### FIRST DIFFERENCE
Difference at lag 1

y'<sub>t</sub> = y<sub>t</sub> - y<sub>t-1</sub>

### SEASONAL DIFFERENCE
Difference at lag m

m = previous observation but at the same season

y'<sub>t</sub> = y<sub>t</sub> - y<sub>t-m</sub>