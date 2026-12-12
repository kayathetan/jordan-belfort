# Unit economics: definitions and the traps in each

Write the formula and the window next to every metric you report. Most bad startup maths is a definition problem.

## Revenue metrics

| Metric | Formula | Trap |
| --- | --- | --- |
| Revenue per visitor (RPV) | revenue / unique visitors, same window | The best single top-of-funnel metric for one-off sales; use it to compare price tests |
| AOV (average order value) | revenue / orders | Not the same as revenue per customer when customers buy more than once |
| ARPU (average revenue per user) | revenue / all users (including free) | Define "user" once and keep it |
| ARPPU (per paying user) | revenue / paying users | Rises when you lose cheap customers; check counts too |
| Net revenue | gross - refunds - disputes - chargeback fees | Report net for profit, gross for funnel |
| MRR | sum of monthly-normalised active subscription prices | Annual plans count as price / 12; exclude one-off sales and trials |

## Cost and margin

**Variable cost per order** = payment processing (percentage + fixed fee, plus international and currency fees) + generation or API cost + storage and bandwidth + email and delivery + expected refund cost + expected dispute cost + support time x hourly value.

**Gross margin** = (net revenue - cost of goods sold) / net revenue. For AI products, inference is cost of goods, not overhead.

**Contribution margin** = net revenue - all variable costs (including variable marketing such as affiliate commissions and paid acquisition). This is what each extra sale adds to paying the fixed costs.

**Fixed costs**: hosting minimums, tool subscriptions, domain, software, the founder's time if you choose to price it.

**Break-even orders per month** = fixed costs / contribution per order.

**Operating leverage**: the share of costs that are fixed. High leverage means profit grows faster than revenue once fixed costs are covered, and falls faster too.

### AI generation cost

Cost per generation = sum over model calls of (input tokens x input price + output tokens x output price) + audio or image generation per unit x units + storage per file x retention months + egress per download x downloads per order.
Also count **failed and abandoned generations**: generations by visitors who never buy are acquisition cost. Free generations per paying customer = total generations / paying customers.

## Payment fees

Look up the processor's current fees for the business's country and card mix; do not assume. Model international cards and currency conversion separately: they often add 1.5 to 2 percentage points. A dispute usually costs the order plus a fixed fee, win or lose.

## Lifetime value

Use gross profit, not revenue, and say which formula you used.

| Business | Formula | Notes |
| --- | --- | --- |
| Subscription, steady churn | LTV = monthly gross profit per subscriber / monthly churn | Churn from cohort data, not one month. Cap lifetime at 24 to 36 months for young businesses |
| Subscription with discounting | LTV = m x (1 + d) / (d + c) for monthly margin m, monthly discount rate d, churn c (payments at start of month) | Use when payback horizon matters |
| One-off purchases | LTV = first order margin + sum over periods of P(repeat in period) x repeat order margin | Estimate P(repeat) from cohorts at fixed horizons (30, 90, 180 days) |
| Early-stage | Observed cumulative gross profit per customer at day 30, 90, 180 by cohort | The honest version when history is short: report what cohorts have actually produced, not a formula's projection |

**Trap:** LTV from one month of churn data on a young product is fiction. Show the cohort curve and say how many months of data exist.

## Acquisition cost

| Metric | Formula | Trap |
| --- | --- | --- |
| Paid CAC | paid spend / customers incrementally caused by paid | Attributed customers overstate; many would have bought anyway |
| Blended CAC | all acquisition spend / all new customers | Hides bad paid channels behind free organic customers |
| Content CAC | production cost (including founder hours x rate) / incremental customers | Organic is not free; it is paid in hours |
| LTV:CAC | LTV / CAC | 3:1 is a common investor heuristic, not a law; bootstrapped founders care more about payback |
| CAC payback (months) | CAC / monthly gross profit per customer | For one-off products: CAC / first order contribution; payback under 1 means the first order pays for acquisition |

## Product-level profitability

For each product, show: units, net revenue, variable cost per unit, contribution, share of support time, refund rate. Products with good revenue and bad contribution are common in AI businesses where generation is expensive.

## Cash

Small businesses die from cash, not from accounting losses. Track: cash on hand, monthly net burn or surplus, runway in months, upcoming annual bills, payout delays from the processor, and reserve or rolling holds.
