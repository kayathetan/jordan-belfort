# Acquisition, attribution and content economics

## 1. Attribution: what each model is good for

| Model | Credits | Use for | Bias |
| --- | --- | --- | --- |
| First touch | The source that brought the person in | Which channels create demand | Ignores what closed the sale |
| Last touch | The final source before purchase | Which channels capture demand | Over-credits branded search, email and retargeting |
| Linear / position-based | Spread across touches | Businesses with long, multi-touch journeys and good identity data | Needs reliable cross-session identity, which small sites rarely have |
| Self-reported ("how did you hear about us?") | What the customer remembers | Dark social, word of mouth, podcasts, video | Recall bias, but catches what tags miss |
| Incrementality (holdout, on/off, geo) | What would not have happened otherwise | Deciding spend | Costs time and some revenue to measure |

For a small business, use **first touch from tags plus a one-question self-report on the purchase or thank-you page**. Multi-touch only earns its complexity when there are hundreds of orders a month and logged-in identity.

## 2. Tagging conventions

- `utm_source`: the platform (youtube, tiktok, instagram, newsletter, partner name).
- `utm_medium`: the surface (description, pinned-comment, bio, card, end-screen, post, email, affiliate, paid).
- `utm_campaign`: the specific piece (video slug, post id, campaign name).
- `utm_content`: the variant (link position, CTA wording).
- Use short redirect links (`/yt`, `/go/<slug>`) that add tags server-side, so links stay clean and tags cannot be mistyped.
- Store first touch at arrival, persist it, and send it through checkout metadata into the order record.
- Exclude self-tests with a marker.

## 3. Dark social and untagged traffic

Direct and untagged traffic is mostly people who heard about you somewhere you did not tag: copied links, word of mouth, screenshots, memory of your name. Estimate it by:
- Self-report question at purchase.
- Branded search volume and direct traffic trend against your content release dates (a lift in the days after an upload suggests the content drove it).
- Comparing the share of untagged orders before and after a tagged-link change.

## 4. Incrementality

The question is never "how many sales did this channel touch?" but "how many would we lose if we stopped?"
- **On/off test:** pause a channel or link surface for two weeks, compare to the previous and following periods, watch total orders not attributed orders.
- **Holdout:** for email or retargeting, randomly exclude 10 to 20% and compare.
- **Geo test:** run a promotion in some regions only.
At small volumes, these tests need large effects to read. Use them for the biggest channel, where the decision matters most.

## 5. Content and creator-led businesses

Treat each video, post or upload as an asset with a funnel:

```
views -> link clicks (click-through) -> site visitors -> buyers -> revenue
```

| Metric | Formula | Notes |
| --- | --- | --- |
| Click-through per view | tagged arrivals / views | The usual bottleneck; most viewers never see the link |
| Visitor conversion | orders / tagged arrivals | Compare across videos only with 20+ orders per group |
| Revenue per 1,000 views (RPM-to-site) | revenue attributed / views x 1,000 | Compare with platform ad RPM to judge what the content earns directly vs indirectly |
| Subscriber monetisation | revenue per month / subscribers | Track over time; falling means audience-product drift |
| Content ROI | (attributed contribution + estimated untagged share) / (production hours x rate + costs) | Count founder hours honestly |

**Placement matters more than copy.** Surfaces in rough order of reach on long-form video platforms: in-video verbal call to action, pinned comment, first line of description, end screen, cards. Autoplay and playlist viewers rarely see descriptions or comments.

**Topic economics.** Rank topics by downstream revenue and subscribers per 1,000 views, not by views. Algorithm-favoured topics often bring passive viewers who never buy.

**Saturation.** If conversion per 1,000 views falls across successive uploads on the same topic, the warm audience is used up; the next customers must come from new audiences.

**Platform dependency.** If one platform drives over 70% of revenue, list what happens if reach falls 50% for a quarter, and build an owned channel (email list, community, app) with a measurable growth target.

## 6. Creators, affiliates and influencers

| Structure | Good when | Risk |
| --- | --- | --- |
| Flat fee | Creator has proven conversion for similar products | You carry all risk |
| Revenue share / commission | Unknown creators, long tail | Creators may not bother; need tracking that survives |
| Flat fee + commission | Mid-size creators | Negotiate the flat part down using conversion data |
| Product swap / gifting | Micro creators | Disclosure still required |

Judge creators on **incremental customers and contribution**, not views. Use unique codes plus unique links (codes catch dark social). Expected value of a creator deal = expected views x click-through x conversion x contribution per order - fee. Compare with what your own content produces per hour.

Always require paid promotion to be disclosed under the local advertising rules.

## 7. Geographic and device segmentation

Report conversion and revenue per visitor by country and device, with counts. Common findings: high-traffic countries with low purchasing power (consider regional pricing), mobile conversion far below desktop (checkout friction), one country with unusually high refunds or disputes (fraud). Do not act on a segment with fewer than about 20 conversions.

## 8. Existing audience vs cold traffic

Separate buyers who already followed you (subscribers, email list, returning visitors) from cold arrivals. Warm audiences convert several times higher and saturate; cold audiences are where growth is but cost more. Growth plans that assume warm-audience conversion on cold traffic are the most common forecasting error.
