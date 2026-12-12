# Statistics for small businesses: honest inference at low volume

## 1. Count events, not visitors

Uncertainty depends mainly on the number of conversions. 12 purchases out of 1,000 visitors gives a 95% interval of roughly 0.7% to 2.1% for the conversion rate, a factor of three. Always report the count behind a rate.

Wilson interval (use it, not the normal approximation, for small counts):
```
centre = (x + z^2/2) / (n + z^2)
half   = z * sqrt(x(n - x)/n + z^2/4) / (n + z^2)
```
with z = 1.96 for 95%.

## 2. Reading A/B tests the Bayesian way

For conversion rates, use Beta(1 + conversions, 1 + non-conversions) for each arm (a flat prior), or a weakly informative prior centred on the historical rate with the weight of about 20 to 50 visitors.

Report:
- **P(B beats A)**: share of posterior draws where B's rate > A's.
- **Expected loss of choosing B**: mean of max(A - B, 0) across draws. Ship B when the expected loss is below a threshold you set in advance (for example, under 0.1 percentage points of conversion, or under $X per month).
- **Credible interval for the relative lift.**

This suits small businesses because it answers the real question ("how much do I risk by switching?") and does not pretend you can wait for 95% significance.

For price tests, compare **revenue per visitor**, not conversion: RPV = rate x price. A lower price that converts better can still lose money.

## 3. Planning: power and minimum detectable effect

Visitors per arm, two-sided alpha 0.05, power 0.8:
```
n ~ (1.96 + 0.84)^2 x [p1(1 - p1) + p2(1 - p2)] / (p2 - p1)^2
```
Shortcut: `16 x (1 - p) / (p x L^2)` for relative lift L.

| Base rate | Lift to detect | Visitors per arm (shortcut) |
| --- | --- | --- |
| 1% | 20% | ~39,600 |
| 1% | 50% | ~6,300 |
| 1% | 100% | ~1,600 |
| 5% | 20% | ~7,600 |
| 15% (checkout to pay) | 30% | ~1,000 |

If the business cannot reach the sample in 4 to 6 weeks, do not run that test. Instead: test a bigger change, test at a deeper funnel step where the rate is higher, or decide with expected loss and accept the risk explicitly.

## 4. Mistakes that create fake wins

| Mistake | Why it misleads | Defence |
| --- | --- | --- |
| Peeking and stopping when significant | Inflates false positives from 5% to 20 to 30% | Fixed sample size, or a sequential method, or Bayesian expected loss |
| Many metrics, many segments | One in twenty will look significant by chance | One primary metric; segments are hypotheses for the next test |
| Novelty effect | New things get clicked; effect fades | Read week 2 separately from week 1 |
| Seasonality, day-of-week | Before/after comparisons confound time | Run both arms at once; full weeks |
| Regression to the mean | A change made after a bad week "works" | Compare with a long baseline |
| Survivorship | Studying only customers who stayed | Include those who left |
| Selection bias | Users who opt into a feature differ from those who do not | Randomise, or compare like with like |
| Simpson's paradox | A mix shift (channel, device) reverses the aggregate | Check the result within the main segments |
| Sample ratio mismatch | Arms that should be 50/50 are 55/45: assignment is broken | Chi-square test of arm sizes before reading the result |
| Measuring the wrong thing | A "purchase" event that also fires on page refreshes | Reconcile with the payment processor first |

## 5. Causation ladder

From weakest to strongest evidence that X causes Y:
1. Correlation in observational data.
2. Correlation that survives controls for obvious confounders (regression), still weak.
3. Before/after with a stable comparison group (difference-in-differences).
4. Natural experiment (an outage, a platform change, a launch in one region only).
5. Randomised experiment or holdout.

Label claims by rung. "Customers who use feature F retain better" is rung 1 until tested.

## 6. Regression, used carefully

Use regression to estimate how much each factor explains (for example, video views, length and topic vs downstream sales) when you have at least 10 to 20 observations per variable. Report coefficients with intervals. Watch for multicollinearity and do not read coefficients as causal effects.

## 7. Expected value and decisions

EV = sum of P(outcome) x value(outcome) - cost. For reversible, cheap decisions, act on EV with wide uncertainty. For irreversible or costly ones, gather data until the decision is robust to the plausible range. Compare options on the same horizon (usually 90 days or 12 months).

## 8. When to say "not enough data"

Say it when: fewer than about 20 events per group, the window includes a known tracking bug, or the effect is smaller than the week-to-week noise. Then name the cheapest way to get enough data, or the qualitative method that would answer it faster.
