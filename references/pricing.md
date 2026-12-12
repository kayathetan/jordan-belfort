# Pricing and monetisation maths

## 1. The break-even test for any price change

Before testing a price, compute what conversion has to do for the change to pay off.

With contribution margin per order m at the current price and m' at the new price:
```
required conversion ratio = m / m'
```
- Lowering price from $40 to $30 with $4 variable cost: m = 36, m' = 26, ratio = 1.38. Conversion must rise 38% just to break even on contribution.
- Raising price from $30 to $40: ratio = 26/36 = 0.72. You can lose up to 28% of buyers and still earn the same.

Price cuts need big conversion gains; price rises tolerate big losses. This asymmetry is why most small businesses are underpriced.

## 2. Elasticity from your own data

Arc elasticity between two tested prices: `E = (dQ / avg Q) / (dP / avg P)`. |E| > 1 means elastic (cutting raises revenue), |E| < 1 inelastic (raising raises revenue). Only trust elasticity from a randomised price test or a clean switch with a stable traffic mix. Surveys (Van Westendorp, Gabor-Granger) bound the range to test; they overstate willingness to pay.

## 3. Revenue-maximising vs profit-maximising

With linear demand and constant marginal cost c, the profit-maximising price is above the revenue-maximising one: maximise (P - c) x Q(P), not P x Q(P). The higher the variable cost (AI generation, fulfilment), the further apart they are. Also count downstream effects: lower prices can bring more buyers who later buy again or refer others; measure that with cohorts before using it to justify a cut.

## 4. Running a price test

- Randomise new visitors only; never show two prices to the same person (store the assignment).
- Judge on **revenue per visitor** and contribution per visitor, with refund rate as a guardrail.
- Size it with the power formula in `stats.md` on the checkout-to-pay rate if that step is where price acts.
- At low volume, run a sequential switch (price A for two full weeks, B for two, A again) and read with caution; or price test via different offers to different channels and accept confounding explicitly.
- Disclose nothing misleading: different prices for the same thing at the same time are legal in most places but must not involve false reference prices.

## 5. One-off vs subscription

Model both on contribution over 12 months per acquired customer.

```
one-off value  = first order margin + P(repeat in 12m) x repeats x repeat margin
subscription value = monthly margin x sum over months of survival(t)
```
with survival from churn (or cohort data).

**Cannibalisation.** Existing buyers who would have paid one-off prices may switch to a cheaper monthly plan. Estimate:
`net change = new subscribers x subscription value - switchers x (one-off value lost - subscription value gained)`.
A subscription wins when it brings new people (lower entry price) or raises frequency; it loses when it mostly discounts existing heavy buyers.

**Annual vs monthly.** Annual plans improve cash and retention; the discount (often 15 to 30%) is the price of that. Model refunds on annual plans separately.

**Subscriptions need a recurring reason.** If value is delivered once, a subscription is a churn machine. Recurring value: new content, daily ritual, ongoing personalisation, community.

## 6. Packaging and bundles

- Good / better / best: put the target option in the middle; make the top tier a real product, not a decoy with no buyers.
- Bundles raise AOV when items are complementary and individually valued; measure attach rate and margin per bundle.
- Upsells at the moment of highest intent (just after the core value is seen, or right after purchase). Track attach rate and refund rate.

## 7. Discounts

Discounts train waiting and lower the reference price. Use them with a real reason (launch, season, a lapsed-customer win-back), a real end date, and measure **incremental** orders against a holdout, not total orders during the sale.

## 8. Regional pricing

If a large share of traffic comes from lower-income countries with low conversion, regional prices (purchasing power parity) can raise total revenue. Guard against arbitrage with country from the card, not IP. Test one region first; measure revenue per visitor in that region.

## 9. Free vs paid boundary

Give away what proves value and creates sharing; charge for what delivers the outcome or ownership. Count the cost of free usage (generations by non-buyers) as acquisition cost and check that free users convert at a rate that pays for it: `free cost per visitor <= conversion x contribution per order`.

## 10. Ethics line

No fake countdowns, fake "only 2 left", pre-ticked add-ons, hidden renewals, or cancellation mazes. These raise short-term numbers and create refunds, disputes, regulator risk and brand damage that do not show up in the test window.
