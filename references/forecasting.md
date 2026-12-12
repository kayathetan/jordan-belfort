# Forecasting, scenarios and targets

## 1. Build forecasts from drivers, not from revenue trends

Forecast the inputs of the revenue tree (traffic by channel, conversion per step, order value, repeat rate, churn) and multiply. A trend line through 6 months of revenue hides why it moved and cannot answer "what if".

## 2. Three scenarios, with ranges

For each driver give low / base / high, where low and high are roughly the 10th and 90th percentile of what you believe. Base must be grounded in observed data; low and high in observed variability or comparable cases. Write the basis next to each.

## 3. Monte Carlo when inputs interact

When several uncertain drivers multiply, the product's range is wider than intuition suggests, and combining "all base" is not the median outcome. Sample each driver (triangular or lognormal from low/base/high), multiply, repeat 10,000 times, report P10 / P50 / P90 and the probability of reaching a target.

Use Monte Carlo only when it changes a decision. For a single uncertain driver, a three-row table is enough.

## 4. Sensitivity

Vary each driver from low to high while holding the others at base; rank drivers by the swing in profit (a tornado table). The top driver is where better data or effort pays most.

## 5. Target back-solving

For a monthly revenue target T:
```
required visitors = T / (conversion x order value x (1 + repeat uplift))
```
Show a grid: for each plausible conversion rate and order value, the visitors needed, and compare with current traffic and its realistic growth. Then say which lever has to move most and whether that is plausible.

Also check what breaks at the target: support load, generation costs, API rate limits, payment reserves, refund handling, tax registration thresholds.

## 6. "What if traffic doubles?"

Not everything scales linearly:
- New traffic is usually colder: conversion falls.
- Variable costs scale; some fixed costs step up (plans, tiers, rate limits).
- Support and refunds scale with orders.
- Payment processors may impose reserves on sudden volume.
State which of these apply.

## 7. Seasonality and demand

With under two years of data, seasonality estimates are guesses; use calendar knowledge (holidays, exam periods, new year) and label them as assumptions. Note platform-driven spikes (a viral upload) separately from baseline.

## 8. Leading and lagging indicators

| Lagging (what happened) | Leading (what predicts it) |
| --- | --- |
| Revenue | Tagged arrivals, checkout starts, email list growth |
| Churn | Usage drop in the prior two weeks, failed payments |
| Customer count | Upload cadence, click-through per view, reach |
| Refunds | Delivery errors, support tickets |

Put two or three leading indicators in the weekly review.

## 9. Forecast hygiene

Record each forecast in `BUSINESS.md` with date and inputs; compare with actuals each month. A founder whose base case is always too high should shift the base case, and this log is how they find out.
