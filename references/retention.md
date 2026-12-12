# Retention, cohorts and customer behaviour

## 1. Cohorts first

Group customers by first purchase (or signup) month. For each cohort, track by period since start:
- share still active (subscriptions) or share who purchased again (one-off products),
- cumulative revenue and gross profit per customer.

A curve that flattens means a retained core and a real product. A curve that falls towards zero means acquisition is refilling a leaking bucket. Compare cohorts only at equal ages.

## 2. Day-N retention

For products with usage (listening, logging in, generating), D1, D7, D30, D60 and D90 retention = share of a start cohort active on (or within a window around) that day. Choose one definition, "active on day N" or "active in days N to N+6", and keep it. For one-off purchase products without usage tracking, use repeat purchase at 30, 90 and 180 days instead.

## 3. Activation

Activation is the first moment of real value. Find it by comparing early behaviours of retained vs churned customers (rung 1 evidence), then test by nudging new users towards it (rung 5). Report: activation rate, time to activation, and retention of activated vs not.

## 4. Churn and survival

- Monthly churn = cancelled in month / active at start of month. Separate voluntary (cancelled) from involuntary (failed payment); involuntary churn is often 20 to 40% of the total and is fixable with retries and card-update emails.
- Use Kaplan-Meier survival when subscribers joined at different times; it handles still-active subscribers (censored) correctly.
- Median lifetime = time where survival crosses 50%.

## 5. Repeat purchase and intervals

Repeat rate at horizon H = customers with 2+ orders within H of first order / customers whose first order is at least H ago (only count cohorts old enough). Purchase interval distribution (median days between orders) tells you when to remind and whether a subscription matches natural frequency.

## 6. Segmentation

Segment by acquisition source, first product, country, device and engagement. For each: customer count, repeat rate, revenue and contribution per customer. High-value customer characteristics are hypotheses for targeting, not facts, until a test confirms them. RFM (recency, frequency, monetary) is a fine simple segmentation for one-off businesses.

## 7. Reactivation

Win-back campaigns to lapsed customers: measure against a random holdout of lapsed customers, otherwise you count people who would have returned anyway. Consent rules apply to every marketing email.

## 8. Predicting LTV and churn

At small scale, simple beats clever: cohort-average curves extrapolated with a ceiling, or a logistic regression on a few early behaviours. Probabilistic models (BG/NBD for repeat purchase, shifted-beta-geometric for subscriptions) need a few hundred customers and at least a few months of history. State the data volume next to any prediction.
