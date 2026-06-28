# Chart Selection Justification

This document explains the chart type chosen for each major view in
`executive_dashboard.twbx` and the design reasoning behind it.

---

## 1. Sales Trend View — Line Chart

- **Question answered:** How is total sales changing over time?
- **Why this chart type:** A line chart is the standard, least
  ambiguous way to show a continuous measure (sales) against a
  continuous time axis (order_date). It makes trend direction and
  month-to-month volatility immediately readable.
- **Fields used:** `order_date` (continuous, by month) on Columns;
  `SUM(sales)` on Rows. Color is left as a single series (no
  unnecessary color split) unless a region or category breakdown is
  added as a secondary line.
- **Design principle applied:** Continuous data → continuous chart.
  No dual axes, no unnecessary trend annotations that aren't backed by
  enough data to support them.
- **Mistake avoided:** Not using a bar chart for a multi-month
  continuous trend, which would make the underlying continuity of time
  harder to perceive and would visually overstate gaps between months.

## 2. Regional Performance View — Bar Chart (Sales & Profit by Region)

- **Question answered:** Which region performs best, and is sales
  volume aligned with profitability?
- **Why this chart type:** A bar chart ranks discrete categories
  (4 regions) clearly. Showing sales and profit margin side by side
  (or profit as a secondary measure) lets the viewer see that the
  sales leader (South) and the margin story are not the same thing —
  margin is nearly flat across regions while sales varies.
- **Fields used:** `region` on Columns (sorted descending by sales);
  `SUM(sales)` as bar length; color encodes `region` consistently with
  other views, or profit margin as a sequential color scale if shown
  on the same view.
- **Design principle applied:** Sorted bars (descending by the primary
  measure) so the ranking is immediately visible without requiring the
  viewer to scan and compare lengths manually.
- **Mistake avoided:** Not defaulting to a map merely because the
  field is geographic — with only 4 regions, a map adds visual
  decoration without adding more information than a sorted bar chart;
  a bar chart is the more honest, more readable choice here. (A
  state-level map is a reasonable *secondary* view if more geographic
  granularity is wanted, since there are many more states than
  regions.)

## 3. Category Profitability View — Bar Chart (Category & Sub-Category)

- **Question answered:** Which categories and sub-categories drive
  profit, and which are dragging margin down?
- **Why this chart type:** A bar chart sorted by profit margin
  surfaces the Furniture/Tables/Bookcases problem immediately — the
  weakest performers land visually at one end with no need to read
  every number. A treemap is a reasonable alternative for sales volume,
  but margin comparison is clearer as a sorted bar.
- **Fields used:** `category` and `sub_category` (sub-category nested
  under category, or as a drill-down); `SUM(profit)/SUM(sales)`
  (the Profit Margin calculated field) for bar length/color; color
  optionally encodes margin on a diverging scale (red for negative or
  low margin, green for high) to make the Furniture problem visually
  obvious at a glance.
- **Design principle applied:** Diverging color scale used
  *meaningfully* (tied to a real threshold — negative or low margin),
  not decoratively.
- **Mistake avoided:** Not using a pie chart for category comparison —
  pie charts make it hard to compare more than 2–3 slices accurately,
  and this view needs to compare up to 17 sub-categories.

## 4. Customer Segment View — Bar Chart (Segment Comparison)

- **Question answered:** How do Consumer, Corporate, and Home Office
  compare on sales, margin, and return rate?
- **Why this chart type:** With only 3 categories and 2–3 measures to
  compare per category, a small multiple of bar charts (or one bar
  chart per measure) is clearer than cramming everything into a single
  chart type like a bubble chart, which would force the viewer to
  decode size and position simultaneously for a comparison this simple.
- **Fields used:** `customer_segment` on Columns; `SUM(sales)`,
  Profit Margin, and Return Rate as separate small bar charts or a
  small-multiple layout.
- **Design principle applied:** Matching chart complexity to data
  complexity — a simple 3-category comparison doesn't need a complex
  chart type to look sophisticated.
- **Mistake avoided:** Not forcing all three measures (sales, margin,
  return rate) onto one dual/triple-axis chart, which is a common way
  to mislead viewers about relationships between measures that aren't
  actually on comparable scales.

## 5. Shipping Performance View — Bar Chart (Ship Mode vs. Avg Delivery Days)

- **Question answered:** Which shipping mode causes the most delay, and
  how much order volume rides on it?
- **Why this chart type:** A bar chart of average delivery days by
  ship mode, with a second measure (order count) shown via label or a
  secondary bar, directly answers both "which is slowest" and "how much
  volume is affected" in one view — both matter for the recommendation
  (Standard Class is both slowest and highest-volume).
- **Fields used:** `ship_mode` on Columns (sorted by avg delivery
  days); `AVG(delivery_days)` as the primary bar measure;
  `COUNT(order_id)` as a label or secondary encoding.
- **Design principle applied:** Surfacing two related facts (speed and
  volume) in one view rather than forcing the viewer to mentally
  combine two separate charts.
- **Mistake avoided:** Not showing delivery days as a raw distribution
  (e.g. a dense histogram) when the business question is a simple
  ranking across 4 ship modes — that level of detail isn't needed for
  this audience or this decision.

## 6. Discount vs. Profit View — Scatter Plot

- **Question answered:** How does discount level relate to profit
  (or profit margin) at the order level?
- **Why this chart type:** A scatter plot is the correct chart for
  showing the relationship between two continuous measures
  (`discount` and `profit`/margin) at the individual order level — it
  reveals the shape of the relationship (in this case, a fairly linear
  decline, with a clear breakpoint past 30% discount) in a way a bar
  chart of pre-aggregated buckets would smooth over.
- **Fields used:** `discount` on Columns; `profit` (or Profit Margin)
  on Rows; one mark per order, optionally colored by `category` to see
  if the pattern differs by category.
- **Design principle applied:** Using the chart type that matches the
  statistical question (relationship between two continuous variables)
  rather than defaulting to a bar chart because it's more familiar.
- **Mistake avoided:** Not pre-bucketing discount into bands for this
  specific view (bucketing is used in the business_insights.md
  narrative for readability, but the dashboard's scatter view keeps
  the underlying continuous relationship visible rather than hiding it
  behind aggregation, which is a real design trade-off worth stating
  explicitly).

## 7. Return Analysis View — Bar Chart (Return Rate by Category/Segment)

- **Question answered:** Which categories or segments carry the
  highest return risk?
- **Why this chart type:** A sorted bar chart of return rate by
  category (with a secondary breakdown by segment, e.g. as a
  color-coded or small-multiple view) makes the outsized Furniture
  return rate immediately visible relative to the other two
  categories.
- **Fields used:** `category` (and `customer_segment` as a secondary
  cut) on Columns; `AVG(return_flag)` — i.e. the Return Rate
  calculated field — as bar length.
- **Design principle applied:** Consistent color encoding with the
  Category Profitability view, so a viewer can connect "Furniture has
  low margin" and "Furniture has high returns" as the same category
  across two different charts without remapping colors mentally.
- **Mistake avoided:** Not using a stacked bar chart of
  returned-vs-not-returned counts, which would make the *rate*
  (the thing that actually matters for comparison across categories of
  different sizes) harder to read than a direct rate comparison.

## General Design Principles Applied Across the Dashboard

- **Consistent color encoding:** the same category/region color
  mapping is reused across views so a color in one chart means the
  same thing in every other chart on the dashboard.
- **Sorting:** every ranked bar chart is sorted by its primary measure,
  not left in alphabetical or source-data order, so the viewer doesn't
  have to hunt for the highest/lowest bar.
- **Minimal clutter:** gridlines, unnecessary axis labels, and
  decorative chart elements are removed or minimized; titles are
  business questions, not field names (e.g. "Which category drives
  profit?" rather than "category vs profit").
- **No misleading scales:** axes start at zero for bar charts; no
  truncated y-axes that would visually exaggerate small differences
  (this matters in particular for the region margin comparison, where
  the real story is that the differences are small — a truncated axis
  would falsely make them look large).
