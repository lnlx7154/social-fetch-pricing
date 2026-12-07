# Social Fetch discount code: is there a coupon at all, what do the plans cost today, and which tier fits your request volume?

There is no Social Fetch discount code to type in. Every promotion the company runs is applied automatically at checkout, and the most recent one, a double-credits offer for Black Friday and Cyber Monday 2026, closed at 08:00 UTC on 1 December 2026. Plan prices today are the same as they were during the sale. What you missed was bonus credits, not a price cut.

That leaves a plain buying decision: which tier, from $29 to $2,430, matches the number of API calls you actually make. The sections below give current prices, the per-credit math, and the promo rules worth knowing if another double-credit window opens.

> **Quick pick:** Growth at $79/month covers 50,000 credits, about 1,667 requests a day, which is where most agent and pipeline workloads sit. If you need one bulk pull with no monthly commitment, the Growth pack is $59 for 25,000 credits that never expire. 👉 [See the current Social Fetch plans and prices](https://socialfetch.dev/r/cash20)

## Every plan and pack on the pricing page

| Plan | Credits | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Starter | 18,000/month | $29/mo or $310/yr | Monthly or annual | [ Start with Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000/month | $79/mo or $850/yr | Monthly or annual | [ Start with Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000/month | $225/mo or $2,430/yr | Monthly or annual | [ Start with Scale](https://socialfetch.dev/r/cash20) |
| Growth pack | 25,000 one-time | $59 one-time | No subscription, credits never expire | [ Buy the Growth pack](https://socialfetch.dev/r/cash20) |
| Scale pack | 230,000 one-time | $379 one-time | No subscription, credits never expire | [ Buy the Scale pack](https://socialfetch.dev/r/cash20) |

All three subscriptions include the same product: one API key for public social data across 87 platforms, delivered as JSON through a REST API and a hosted MCP server. Profiles, posts, comments, transcripts and search come back in one schema, so an agent written against TikTok doesn't need a separate parser for Reddit.

Annual billing saves a flat-ish 10% across the board:

| Plan | Monthly × 12 | Annual | Saving |
| --- | --- | --- | --- |
| Starter | $348 | $310 | $38 |
| Growth | $948 | $850 | $98 |
| Scale | $2,700 | $2,430 | $270 |

## Why you can't find a code

Four deal trackers that actually opened the vendor page all record the same thing: coupon code none listed, not required, not needed. Social Fetch discounts are baked into the checkout price, so a code has never existed for this product. Pages promising a Social Fetch coupon code are either copying each other or showing an offer whose status was never updated after 1 December. At least one directory I checked still displays a "live for Black Friday" status next to its own timestamp reading "Ended Dec 1, 2026."

The other stale-data trap is subtler. A few listings describe the $59 Growth pack as "50,000 credits," which was only true while the sale doubled it. At $59 today you get 25,000 credits.

## What the double-credit window actually included

Worth reading even though it's over, because it tells you what to watch for next time. The sale ran from 19 November 2026, 00:00 UTC to 1 December 2026, 08:00 UTC, and the official page states plainly: "It won't be extended."

- **Monthly plans:** included credits doubled in month one only. Starter 36,000, Growth 100,000, Scale 300,000.
- **Annual plans:** doubled for the first three months. Starter 54,000 extra, Growth 150,000 extra, Scale 450,000 extra in total.
- **Growth pack:** 25,000 credits plus 25,000 free.
- **Scale pack:** 230,000 credits plus 50,000 free.

Prices never moved, so the entire value of the promotion was extra credits. The rules were once per workspace (one plan with double credits, plus one of each pack deal), no stacking with other offers, and no coverage for existing plans, the Starter pack, refill packs or auto top-up. On the Growth pack, the sale bonus replaced the first-purchase bonus rather than adding to it.

## What a credit costs, plan by plan

One credit equals one request on most endpoints, and failed requests cost nothing, so a broken target URL doesn't eat your balance. That makes per-credit price the only number worth comparing.

| Where the credits come from | Effective price per credit |
| --- | --- |
| Scale, annual | $0.00135 |
| Growth, annual | $0.00142 |
| Starter, annual | $0.00144 |
| Scale, monthly | $0.00150 |
| Growth, monthly | $0.00158 |
| Starter, monthly | $0.00161 |
| Scale pack | $0.00165 |
| Growth pack | $0.00236 |

Subscriptions beat packs on unit price at every tier. The Growth pack is the most expensive credit on the page because 25,000 credits for $59 is a small bundle; the official page notes that the same credits normally cost $118 when bought that way. What packs buy you is optionality: no renewal, no monthly commitment, and credits that never expire.

👉 [Compare the plans yourself before choosing a tier](https://socialfetch.dev/r/cash20)

## Which tier matches your request volume

Divide monthly credits by 30 and you get a daily request budget.

**Starter, 18,000 credits:** about 600 requests a day. Enough to enrich a few hundred profiles per run, prototype an agent, or monitor a short list of accounts. If your use case is "check a handful of creators once a day," this is the tier and nothing above it is justified.

**Growth, 50,000 credits:** about 1,667 requests a day. The realistic fit for a production agent that pulls comments, transcripts and post histories across several platforms, where one job can burn a few hundred credits.

**Scale, 150,000 credits:** about 5,000 requests a day. Built for bulk collection, backfills, or monitoring thousands of handles continuously.

Two edge cases where the packs win despite the higher unit price. If you'd use fewer than roughly 600 requests a day and only sporadically, the $59 Growth pack costs less up front than a $29 subscription renewed for three months, and the credits don't vanish if you skip a month. If you're doing a single large backfill, the $379 Scale pack delivers 230,000 credits without committing to $2,430 a year.

## The fine print that decides the purchase

**Renewals don't reprice.** The official FAQ answers "what do I pay when my plan renews" with "the same price. Nothing about your plan's price changes." The $29, $79 and $225 are not introductory rates.

**Auto-refill is on by default** the first time a purchase creates your billing settings. Worth checking the threshold and spend cap in your billing account before you leave it running unattended.

**Refunds are narrow.** Social Fetch does offer a money-back guarantee on the same terms as always, with the full conditions in the Terms. Outside that first-payment guarantee, prepaid purchases including subscription renewals, credit packs and auto-refill charges are non-refundable once credits are delivered. A refund also ends the plan and its credits, bonus included.

**Unused credits are forfeited on account closure.** Pay-as-you-go and refill-pack credits survive cancelling a subscription while the account stays active, but closing the account ends them after a 30-day restoration window.

**Seats are capped by tier.** Starter includes one team member, Growth five, Scale twenty-five, and Growth and Scale can add seats as a paid add-on. Credits also belong to a workspace and can't be moved between them without asking support.

👉 [Open the Social Fetch plans page and pick a tier](https://socialfetch.dev/r/cash20)

## Before you pay

Match the tier to your daily request count, not to the platform count: 600 requests a day means Starter, 1,667 means Growth, 5,000 means Scale, and a one-off job means a pack. Then confirm two things on the checkout page. First, that the monthly credit allowance covers your worst week rather than your average one, since top-ups cost more per credit than the plan itself. Second, that you're inside the first-payment guarantee terms if there's any chance you'll want the money back, because renewals and packs aren't refundable once the credits land.

Order by that rule and the missing discount code stops mattering. The price is the price, the credits are what you're really buying, and the only number that changes the outcome is how many requests you send.
