# Data audit: what you know, what you think you know, and what is wrong

## 1. The inventory

For every data source, record one row. This becomes the "Data sources" section of `BUSINESS.md`.

| Field | What to write |
| --- | --- |
| Source | Payment processor, database table, analytics tool, platform analytics, email tool, spreadsheet |
| Holds | The entities and events it records |
| Grain | One row per order / session / event / day |
| Since | First date the data is trustworthy (not first date it exists) |
| Access | How to read it: API, dashboard, export, SQL, an internal report endpoint |
| Joins on | The key that links it to other sources (order id, email hash, customer id, UTM campaign) |
| Trust | Verified (reconciled), Unverified, Known broken (with dates) |
| Owner cost | Minutes per week to maintain |

Then list **missing data**: things the decisions need that no source holds. Common gaps in small businesses: customer id on orders (blocks repeat analysis), cost per order (blocks margin), source on non-tagged traffic, refund reasons, checkout abandonment reasons.

## 2. Reconciliation: the first analysis you run

1. Pick a closed window (last full calendar month).
2. Count orders and gross revenue in the payment processor. This is truth.
3. Count the same in analytics events, your own database and any dashboard.
4. Any gap over 5% is a bug until explained. Typical causes:
   - **Re-fires:** a "purchase" event fires every time the thank-you page loads, so refreshes and revisits count as sales. Fix with a server-side "new order" flag or by sending the event only from the payment webhook.
   - **Test orders:** test-mode or owner purchases in production data. Exclude by flag, email or a `test` marker.
   - **Refunds and disputes:** gross versus net. Report both.
   - **Currencies:** mixed currencies summed as one. Convert at order date or report per currency.
   - **Ad blockers and consent:** client-side events miss 10 to 40% of visitors depending on audience. Server-side counts beat client-side for totals.
   - **Bots:** spikes from one user agent, zero-second sessions, traffic from data-centre regions.
   - **Self-tests:** the founder clicking their own tagged links.
   - **Timezones:** processor in UTC, dashboard in local time; day boundaries shift orders.
5. Write the reconciliation result and the date into `BUSINESS.md`. Everything measured before a fix date is flagged as affected.

## 3. Event semantics audit

For each funnel event, check what actually triggers it, not what its name says.

- Does it fire for every path into that step? Visitors arriving by redirect or deep link often skip the event that marks "entered the funnel", making a later step look larger than an earlier one.
- Does it fire once per person, once per session or once per page view?
- Is it client-side (lossy) or server-side (complete)?
- Did its definition change? Note the date.

A funnel where a later step has more people than an earlier step is broken instrumentation, not a miracle.

## 4. The tracking plan

Keep a table of events with name, trigger, properties and owner. Minimum useful set for a digital product:

| Stage | Event | Server or client |
| --- | --- | --- |
| Arrival | landing with source tags (UTM or referrer) | Server if possible |
| Engagement | started the core action (build, generate, configure) | Client |
| Value seen | saw the output or preview | Client |
| Intent | clicked checkout / reached payment page | Client plus server session creation |
| Purchase | payment succeeded (from the webhook) | Server |
| Delivery | product delivered or download succeeded / failed with reason | Both |
| Return | second visit, second purchase, login | Server |

Carry the first-touch source through checkout into the order record (payment metadata), so revenue can be joined to source without cookies.

## 5. Privacy and cost

- Store aggregates where aggregates answer the question. Reports should not show emails or names.
- Collect personal data only for a named purpose; marketing email needs recorded consent with the wording shown.
- Hash identifiers you need only for joining.
- Set retention periods and delete on schedule.
- Every new event costs maintenance. Add one only when it feeds a decision on the backlog.

## 6. Audit output

Write into `BUSINESS.md`:
1. Data sources table.
2. Reconciliation result with dates and known-bad windows.
3. Metrics you can trust today, with values.
4. Missing and unreliable data, each with the decision it blocks and the cost to fix.
5. A tracking backlog ranked by the value of the decision each item unblocks.
