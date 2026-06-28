# Executive Dashboard Story

**Audience:** Leadership team
**Scope:** Jan 2024 – Dec 2025 retail sales performance ($217.0M total
sales, $33.3M total profit, 4,200 orders)

## Executive Summary

The business is healthy at the headline level — $217M in sales at a
15.3% overall margin, growing from a consistent base of recurring
demand rather than a single seasonal spike. But that headline number
hides two clear, fixable problems: **discounting above 30% is actively
losing money**, and **Furniture is simultaneously the weakest-margin
and highest-return category**. Neither is a mystery once you look —
both show up clearly and consistently across every cut of the data.
The recommended actions below are narrow and specific, not "review
everything" — that's the benefit of having looked at the dashboard as
a connected set of views rather than charts in isolation.

## What Is Performing Well

- **Technology** is the strongest category on every axis that matters:
  largest category by sales ($153.9M) and highest margin (18.2%). It
  is carrying the business's profitability.
- **Margin is consistent across all four regions** (15.1%–15.6%) —
  there is no region quietly underperforming on profitability, only on
  volume (South and North outsell West and East, but all four convert
  sales to profit at essentially the same rate).
- **Organic acquisition** is the largest and most profitable campaign
  channel ($88.8M sales, $13.4M profit) — more than double the next
  channel. The core business and brand are healthy enough to generate
  this without paid spend driving it.
- **Consumer and Corporate segments** post the lowest return rates
  (3.9% and 4.0%) alongside solid, comparable margins — these are
  "as expected" segments with no visible red flags.

## What Is Underperforming

- **Furniture** sits at 6.9% margin — roughly a third of Technology's
  18.2% — despite contributing real sales volume ($51.6M). Within it,
  **Tables and Bookcases are the two weakest sub-categories in the
  entire dataset** (5.7% margin each).
- **Furniture also has the highest return rate of any category**
  (7.7%, more than double Technology's 3.0%) — the same category is
  underperforming on two independent dimensions, not just one.
- **Referral is the smallest acquisition channel** ($21.2M sales)
  despite having a margin profile (15.7%) on par with every other
  channel — it isn't underperforming on quality, just on scale.
- **Home Office customers return at a noticeably higher rate** (5.7%)
  than Consumer or Corporate (3.9%–4.0%), without a corresponding
  difference in sales or margin that would explain why.

## Risks Visible in the Data

- **Deep discounting (30%+) is not a growth lever, it's a loss.** That
  band of orders averages **−5.0% margin** — the only segment of the
  entire business currently unprofitable on average, on $2.07M of
  sales (64 orders). If this pattern is driven by a specific team,
  region, or customer group, it's a controllable risk, not a structural
  one.
- **Revenue concentration in Organic traffic.** Being the largest
  channel by a wide margin is a strength today, but it's also a single
  point of dependency — a meaningful drop in organic visibility (search
  ranking changes, brand search decline) would hit total revenue
  disproportionately, with no comparably-sized channel to absorb it.
- **Most order volume rides on the slowest shipping tier.** Standard
  Class carries the majority of all orders (2,435 of 4,200) and is
  also the slowest (4.71 days average) — if delivery speed is linked
  to satisfaction or returns, this is a volume-scale exposure, not an
  edge case.

## Opportunities Visible in the Data

- **A discount policy fix is a near-immediate margin recovery lever.**
  Margin declines in a clean, linear pattern as discount increases —
  capping or gating discounts above 30% (where margin turns negative)
  is a low-effort change with a directly observable upside.
- **Furniture pricing and quality review** could lift both margin and
  reduce returns at once, since the same category is the weak point on
  both metrics — a single workstream addresses two problems.
- **Referral channel investment** is the cleanest growth opportunity
  on the acquisition side: it already converts at a comparable margin
  to every other channel, it's simply small. Scaling it doesn't require
  fixing a quality problem, only a volume one.

## Recommended Business Actions

1. **Cap discounts above 30%** (or require explicit approval) given the
   demonstrated shift to negative margin past that threshold.
2. **Open a focused pricing and quality review for Furniture**,
   specifically Tables and Bookcases, addressing both the margin and
   return-rate problem together.
3. **Invest in scaling the Referral channel**, given its margin is
   already competitive — this is a volume play, not a fix.
4. **Investigate the Home Office segment's elevated return rate**
   against category mix, to determine whether it's a product-fit issue
   concentrated in a few sub-categories or a segment-wide pattern.
5. **Build a contingency plan for Organic-channel concentration risk**,
   sizing the revenue impact of a plausible decline scenario.

## Limitations of This Dashboard

- The dataset covers sales, returns, and shipping at the order level
  but does not include return *reason codes*, customer service
  contacts, or product cost breakdowns beyond `profit` — so the "why"
  behind Furniture's return rate or the deep-discount pattern can be
  identified as a problem here, but not fully diagnosed.
- `customer_rating` is included in the data but is not yet cross-cut
  against shipping mode or delivery delay in the current dashboard
  views — this is flagged as a natural next analysis rather than left
  unexamined.
- The two-year window (2024–2025) is enough to see consistent patterns
  but not enough to confidently separate genuine seasonality from
  one-off events in any single month's dip or spike.
- All profitability figures are at the `sales`/`profit` level provided
  in the dataset; no allocation of fixed overhead, marketing spend by
  channel, or shipping cost by mode was available to refine the margin
  figures further.

## Suggested Next Analysis

- Cross delivery delay and ship mode against `customer_rating` and
  `return_flag` to test whether slow shipping is actually driving
  returns or dissatisfaction, or whether the two are independent.
- Break down the 30%+ discount band by region, sales rep (if available
  outside this dataset), or customer to find the controllable lever
  behind the loss-making discount tier.
- Segment the Furniture return rate by sub-category and city/region to
  determine whether it's a packaging/logistics issue (concentrated in
  specific shipping lanes) or a product issue (concentrated in specific
  sub-categories regardless of where they ship).
