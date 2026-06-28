# Business Insights

Each insight below is derived directly from `data/dashboard_sales_data.xlsx`
and corresponds to a view in `tableau/executive_dashboard.twbx`.

---

## 1. Sales Trend

**Observation:** Monthly sales fluctuate across the two-year window
(Jan 2024 – Dec 2025) without a single dominant seasonal spike, ranging
roughly between $7.5M and $10.9M per month.

**Data evidence:** Monthly sales totals computed from `order_date` and
`sales` (e.g. Jan 2024: $9.45M; May 2024: $7.46M — the lowest point in
the early window; Aug 2025: $10.86M — among the highest).

**Business interpretation:** Revenue is reasonably stable month to
month rather than driven by a single seasonal peak (e.g. a holiday
quarter spike), which suggests demand is broad-based across the year
rather than concentrated in a short window.

**Recommended action / follow-up question:** Investigate what drove
the May 2024 dip and the Aug 2025 peak specifically — were these
tied to specific campaigns, regions, or categories? A month-over-month
breakdown by category would clarify whether the dip is broad or
isolated to one product line.

---

## 2. Regional Performance

**Observation:** South is the top-performing region by total sales
($64.7M) and North is second ($54.6M), but **margin is nearly identical
across all four regions** (15.1%–15.6%).

**Data evidence:** Region-level sales/profit/margin: South $64.69M /
15.44% margin; North $54.56M / 15.24%; West $48.91M / 15.14%; East
$48.86M / 15.55%.

**Business interpretation:** The sales gap between South/North and
West/East is a volume story, not a profitability story — every region
converts sales to profit at essentially the same rate. There's no
region that's quietly destroying margin while looking fine on revenue.

**Recommended action / follow-up question:** Since profitability is
consistent, growth investment should focus on closing the *volume* gap
in West and East (e.g. more sales coverage, marketing spend) rather
than fixing a margin problem, since none exists at the region level.

---

## 3. Category & Sub-Category Profitability

**Observation:** **Furniture is the weakest category by margin (6.9%)**
despite solid sales ($51.6M), while Technology leads both sales
($153.9M) and margin (18.2%). Within Furniture, **Tables (5.7% margin)
and Bookcases (5.7% margin)** are the two weakest sub-categories
company-wide.

**Data evidence:** Category margins: Technology 18.2%, Office Supplies
14.9%, Furniture 6.9%. Sub-category margin floor: Tables 5.7%
($12.9M sales), Bookcases 5.7% ($12.5M sales) — both far below the
14.9%–18.5% margin range of Technology's sub-categories (Phones,
Accessories, Machines, Copiers).

**Business interpretation:** Furniture is generating meaningful revenue
but at a margin profile closer to break-even than the rest of the
business. Tables and Bookcases specifically look like they may be
overdiscounted, have high shipping/handling cost, or are priced too
close to cost.

**Recommended action / follow-up question:** Review pricing and
discount policy specifically for Tables and Bookcases — are these
being discounted more heavily than other sub-categories? A
discount-by-sub-category cut would confirm or rule this out directly.

---

## 4. Customer Segment Behavior

**Observation:** All three segments generate similar sales and margin,
but **Home Office has a noticeably higher return rate (5.7%)** compared
to Consumer (3.9%) and Corporate (4.0%).

**Data evidence:** Segment sales/margin/return rate: Consumer $71.9M /
15.3% margin / 3.9% returns; Corporate $70.6M / 15.2% / 4.0%; Home
Office $74.5M / 15.5% / 5.7%.

**Business interpretation:** Home Office customers buy similarly to
the other two segments and are equally profitable on paper, but
something about their purchases — product fit, expectations, or
delivery experience — is driving more returns. Since returns carry
real cost (restocking, shipping, lost margin) that isn't fully visible
in the headline profit number, this segment may be less profitable
than it appears once return cost is accounted for.

**Recommended action / follow-up question:** Cross the Home Office
segment against category and sub-category to see if its higher return
rate is concentrated in specific products (e.g. Furniture, which is
already the lowest-margin category) or spread evenly.

---

## 5. Discount Impact on Profit

**Observation:** Profit margin declines steadily and consistently as
discount increases, and **discounts above 30% push margin negative**
on average.

**Data evidence:** Margin by discount band: 0% discount → 20.6% margin;
0–10% → 17.0%; 10–20% → 13.6%; 20–30% → 8.0%; 30%+ → **−5.0% margin**
(on $2.07M of sales and 64 orders).

**Business interpretation:** This is the clearest, most actionable
pattern in the dataset. Every discount tier erodes margin in a roughly
linear way, and crossing the 30% threshold doesn't just shrink margin —
it makes the average order in that band lose money outright.

**Recommended action / follow-up question:** Cap or require
additional approval for discounts above 30%, and investigate why these
deep discounts are being offered at all (clearance stock? specific
sales reps? specific customers?). A discount-approval policy tied to
this threshold is a low-effort, high-confidence fix.

---

## 6. Shipping & Delivery Performance

**Observation:** **Standard Class is both the most-used shipping mode
and the slowest** (4.7 days average delivery), while Same Day is
fastest (0.4 days) but used far less often.

**Data evidence:** Average delivery days by ship mode: Standard Class
4.71 days (2,435 orders, the majority of all orders); Second Class
2.68 days (894 orders); First Class 1.77 days (630 orders); Same Day
0.40 days (241 orders).

**Business interpretation:** Most of the order volume is on the
slowest shipping tier. If delivery speed correlates with customer
satisfaction or returns (worth checking against `customer_rating` and
`return_flag`), this is a large-scale, not edge-case, exposure.

**Recommended action / follow-up question:** Check whether
`customer_rating` is lower for Standard Class orders than faster tiers
— if so, there's a case for shifting marginal-cost-acceptable orders
to Second Class to improve satisfaction without a large cost increase.

---

## 7. Return Pattern

**Observation:** **Furniture has more than double the return rate of
Technology** (7.7% vs 3.0%), and this gap is far larger than any
regional or segment-level difference observed.

**Data evidence:** Return rate by category: Furniture 7.7%, Office
Supplies 3.7%, Technology 3.0%. For comparison, the widest regional
spread is under 1 percentage point (4.3%–4.9%) and the widest segment
spread is under 2 points (3.9%–5.7%).

**Business interpretation:** Returns are overwhelmingly a *category*
problem, not a regional or segment one. Combined with Furniture's
already-thin margin (Insight #3), high returns compound the
profitability issue: Furniture is both the lowest-margin category and
the highest-return category.

**Recommended action / follow-up question:** Investigate Furniture
return reasons specifically (if reason codes exist outside this
dataset) — is it product damage in transit, sizing/fit issues, or
quality complaints? This category may need a dedicated quality or
packaging review independent of the pricing fix suggested in Insight #5.

---

## 8. Business Risk / Opportunity

**Observation — Risk:** The combination of Furniture's low margin
(6.9%), high return rate (7.7%), and the fact that **Tables and
Bookcases are the two single weakest sub-categories company-wide**
represents a concentrated, identifiable risk area rather than a vague
"furniture is weak" statement.

**Observation — Opportunity:** **Organic is the largest and most
profitable campaign channel** ($88.8M sales, $13.4M profit), more than
double the next-largest channel (Paid, $40.1M sales), while Referral
is the smallest channel ($21.2M sales) despite typically being a
high-trust acquisition source.

**Data evidence:** Campaign channel sales/profit: Organic $88.78M /
$13.44M; Paid $40.11M / $6.05M; Email $34.51M / $5.36M; Social $31.10M
/ $4.91M; Referral $21.21M / $3.34M (smallest).

**Business interpretation:** The business is heavily dependent on
Organic traffic for both volume and profit — a healthy sign of brand
strength, but also a concentration risk if organic visibility ever
drops (e.g. SEO/algorithm changes). Referral being the smallest channel
is the converse opportunity: referral programs are often cheap to scale
and the channel is currently under-leveraged relative to its typical
ROI profile in retail.

**Recommended action / follow-up question:** (Risk) Build a contingency
view of what a 10–20% Organic decline would do to total revenue, to
size the concentration risk. (Opportunity) Test whether investing in a
formal referral incentive program grows that channel's currently-small
base, given its profit-per-sale ratio (15.7%) is comparable to the
other channels.
