# Power BI Report Guide: NoodlesCrypto_TopPerformers

Task 7 of the data analyst course. This guide documents the report as it is built in `NoodlesCrypto_TopPerformers.pbix`: the data, the five pages, each visual, the Top N Count slicer, and a list of things to check before showing it in an interview.

> **How this guide was made:** it is based on the report layer of the .pbix file (pages, visuals, fields, filters, drill-through and tooltip settings). The data model's DAX measures and relationships are stored in a compressed section of the file that could not be read, so those parts are marked **(confirm in Power BI)**.

---

## 1. Purpose

The report shows how stablecoin currencies perform on social media (Twitter and Reddit). It answers:

- Which currencies get the most engagement?
- How does engagement change over time?
- Which platform performs better?
- How does one currency compare, in detail?

**Audience:** a manager who wants the answer in seconds. Page 1 is the summary; the other pages explain it.

---

## 2. Report at a glance

| Item | Detail |
|---|---|
| File | `NoodlesCrypto_TopPerformers.pbix` |
| Canvas | 1920 x 1080, Fit to page |
| Theme | Fluent 2 base theme with the CopilotDefault custom theme |
| Pages | 4 report pages plus 1 tooltip page |
| Source | MySQL database `noodles_dw` |

### Pages in order

| # | Page | Type |
|---|---|---|
| 1 | Executive Dashboard | Report page (opens first) |
| 2 | Time Series Analysis | Report page |
| 3 | Platform Analysis | Report page |
| 4 | Currency Deep Dive | Report page (drill-through target) |
| 5 | Social Metrics Tooltip | Tooltip page (400 x 300) |

---

## 3. Data model

### Tables in the model

| Table | Role |
|---|---|
| `dimcurrency` | Dimension: currency name, symbol |
| `dimdate` | Dimension: calendar (`FullDate`) |
| `dimplatform` | Dimension: platform (Twitter, Reddit) |
| `factsocialengagement` | Fact: engagement per post/day, including `CurrencyKey` and `EngagementScore` |
| `vw_executivedashboard` | Summary view by currency; holds the report's measures |
| `vw_socialanalytics` | Summary view by currency and platform |
| `vw_timeseries` | Summary view by date |
| `vw_platformdaily` | Summary view by platform and day (not used by any visual in the file; confirm) |
| `Top N Count` | Parameter table for the Top N slicer |

### Measures used in visuals

All live on `vw_executivedashboard` (definitions: **confirm in Power BI**):

- Total Engagements
- Avg Engagement Score
- Total Comments
- Total Likes
- Total Retweets

### How the views and the star schema fit together

The model has a star schema (`factsocialengagement` with three dimensions) plus pre-aggregated `vw_` views loaded from MySQL. Views are convenient and fast, but they are already grouped, so:

- Do not mix fields from different views in one visual unless a relationship connects them (see section 8).
- Totals from a view and totals from the fact table should be reconciled with a SQL check.

---

## 4. Page-by-page

### Page 1: Executive Dashboard

**Goal:** the whole story at a glance.

| Visual | What it shows | Fields |
|---|---|---|
| Bar chart (left, large) | Top currencies by total engagement | Axis: `vw_executivedashboard[CurrencySymbol]`; value: sum of `vw_socialanalytics[TotalEngagements]`; visual filter: Top 10 by Total Engagements |
| Card | Total Engagements | `vw_executivedashboard[Total Engagements]` |
| Card | Avg Engagement Score | `vw_executivedashboard[Avg Engagement Score]` |
| Card | Number of currencies | Aggregation of `vw_executivedashboard[CurrencySymbol]` (confirm it is a distinct count) |
| Table (right, tall) | One row per currency | Currency name, symbol, Avg Engagement Score, Total Comments, Total Engagements, Total Likes, Total Retweets |
| Slicer | Date | `dimdate[FullDate]` |
| Slicer | Top N Count | `Top N Count[Top N Count]` |
| Title shape | Page header | Shape at top-left |

**Interaction:** the table uses the **Social Metrics Tooltip** page, so hovering a currency shows its likes, comments and retweets in a small chart.

### Page 2: Time Series Analysis

**Goal:** when engagement rises and falls.

| Visual | Fields |
|---|---|
| Line chart (left) | `vw_timeseries`: TotalEngagements, TotalPosts, AvgEngagementScore, ActiveCurrencies over time |
| Area chart (top right) | `vw_timeseries[TotalPosts]` over time |
| Column chart (bottom right) | `vw_timeseries`: TotalLikes, TotalComments, TotalRetweets |

Tip: four measures with very different scales on one line chart can flatten the smaller lines. Consider splitting them or using a secondary axis.

### Page 3: Platform Analysis

**Goal:** compare Twitter and Reddit.

| Visual | Fields |
|---|---|
| Column chart | Average engagement score by `PlatformName` |
| Bar chart | Total engagements by `PlatformName` |
| Table | Platform, Avg Engagement Score, Total Engagements, Total Likes, Total Retweets |

All three use `vw_socialanalytics`.

### Page 4: Currency Deep Dive

**Goal:** focus on one currency.

| Visual | Fields |
|---|---|
| Slicer (advanced slicer) | `dimcurrency[Symbol]` |
| Line chart | `dimdate[FullDate]` with `factsocialengagement[EngagementScore]` |
| Donut chart | Total engagements by platform (`vw_socialanalytics`) |
| Button (top-left) | Navigation or back button (confirm its action) |

**Drill-through:** this page receives drill-through from the currency field. It is filtered by:

- `dimcurrency[Symbol]`
- `factsocialengagement[CurrencyKey]`
- `vw_socialanalytics[Symbol]`
- `vw_executivedashboard[CurrencySymbol]`

Users right-click a currency on another page and choose **Drill through > Currency Deep Dive**.

### Page 5: Social Metrics Tooltip

A hidden-style tooltip page (400 x 300) with a clustered column chart of Total Likes, Total Comments, Total Retweets and Total Engagements. It appears when hovering the Executive Dashboard table.

---

## 5. Top N Count slicer

The Executive Dashboard has a **Top N Count** slicer that is meant to control how many currencies show in the bar chart.

### Current state in the file

The bar chart's Top N filter is set to a fixed **Top 10** by Total Engagements. The slicer reads from the `Top N Count` parameter table but is not connected to that filter, because Power BI's built-in Top N filter cannot read a slicer value.

### How to make the slicer drive the chart

1. Keep the `Top N Count` parameter (Modeling > New parameter > Numeric range, for example 1 to 20, default 10). Power BI creates a measure named `Top N Count Value`.
2. Add a rank measure on `vw_executivedashboard` (adjust names to your model):

```dax
Currency Rank =
RANKX (
    ALLSELECTED ( vw_executivedashboard[CurrencySymbol] ),
    [Total Engagements],
    ,
    DESC,
    DENSE
)
```

3. Add a flag measure:

```dax
Show In Top N =
IF ( [Currency Rank] <= [Top N Count Value], 1, 0 )
```

4. On the bar chart, remove the fixed Top 10 filter.
5. Drag `Show In Top N` into **Filters on this visual**, set it to **is 1**, and apply.
6. Test by moving the slider from 3 to 15 and checking the number of bars.

Optional dynamic title:

```dax
Top N Title = "Top " & [Top N Count Value] & " Currencies by Engagement"
```

---

## 6. Interactions and navigation

| Feature | Where | Notes |
|---|---|---|
| Date slicer | Executive Dashboard | Filters visuals that share the date relationship |
| Top N slicer | Executive Dashboard | See section 5 |
| Currency slicer | Currency Deep Dive | Single currency focus |
| Drill-through | Currency Deep Dive | From currency fields on other pages |
| Report-page tooltip | Executive Dashboard table | Uses the Social Metrics Tooltip page |

Check View > Sync slicers if the date slicer should also apply to pages 2 to 4.

---

## 7. Design notes

- Fixed 1920 x 1080 canvas on every page keeps the layout consistent.
- Each page starts with a title shape in the top-left corner.
- The Executive Dashboard puts the bar chart on the left, KPI cards in the middle and the detail table on the right.
- Keep one colour per platform on every page, and format numbers consistently (thousands separators, one decimal for scores).

---

## 8. Things to check before showing this report

Items found while reading the file. Check each in Power BI.

1. **Top N slicer is not wired.** The bar chart uses a fixed Top 10, so moving the slicer does nothing (see section 5).
2. **Bar chart mixes two views.** Its axis comes from `vw_executivedashboard[CurrencySymbol]` while the bars sum `vw_socialanalytics[TotalEngagements]`. Make sure a relationship connects them, or use one table for both, otherwise totals may repeat or mismatch. The Top 10 ranking uses the executive view's measure while the bars show another view's total, so the ranking and bar lengths could disagree.
3. **Stored drill-through value.** The Currency Deep Dive page has a saved filter on `vw_executivedashboard[CurrencySymbol]` set to `EURRUSD`. Confirm it is only a leftover from testing and that the page responds when you drill through from other currencies.
4. **Mixed sources on the Deep Dive page.** The line chart uses `dimdate` and `factsocialengagement`, while the donut uses `vw_socialanalytics`. Check both respond to the same currency selection.
5. **Unused view.** `vw_platformdaily` is loaded but no visual uses it. Remove it if not needed, or use it on the Platform Analysis page for a daily trend.
6. **Currency count card.** It aggregates `CurrencySymbol` and the saved query shows a Minimum aggregation while the label says Count. Switch it to **Count (Distinct)** so it shows the number of currencies.
7. **Four metrics on one line chart** (Time Series page) may be hard to read; consider small multiples or separate charts.
8. **Visual titles.** None of the visuals has a custom title in the file. Add clear titles that state what the chart shows.

---

## 9. Validation checklist

- [ ] Total Engagements on the card matches a SQL `SUM` on `noodles_dw` for the same date range
- [ ] The number of currencies matches `SELECT COUNT(*) FROM dimcurrency`
- [ ] The platform totals add up to the overall total
- [ ] The Top N slicer changes the number of bars (after the fix above)
- [ ] Drill-through opens the Deep Dive page filtered to the chosen currency
- [ ] Tooltip appears on the table and shows the right currency
- [ ] No "(Blank)" categories in charts or slicers
- [ ] Date slicer behaves as intended on every page

---

## 10. Interview talking points

A two-minute walkthrough:

1. **Problem:** "I analysed stablecoin social media engagement to see which currencies and platforms perform best."
2. **Data:** "The data sits in a MySQL warehouse, `noodles_dw`, with a fact table, three dimensions and summary views."
3. **Report:** "It has four pages, from an executive overview to a single-currency deep dive, plus a custom tooltip page."
4. **Features:** "I used drill-through to jump from any currency to its detail page, a report-page tooltip to show likes, comments and retweets on hover, and a Top N control for the bar chart."
5. **Insight:** state one real finding from your data, such as which currency or platform leads, and what a business could do with it.

### Likely questions

**Why use summary views as well as the star schema?**
Views pre-aggregate the data in the database, which keeps the report fast and puts business logic in SQL. The trade-off is that you must be careful not to mix views at different grains.

**How does drill-through work?**
A page is set up with a drill-through field. Right-clicking a value on another page and choosing Drill through opens that page, filtered to the selected value.

**What is a tooltip page?**
A small report page used as a hover tooltip, so users see extra detail without leaving the page.

**Why can't the Top N filter use a slicer directly?**
The built-in Top N filter takes a fixed number. A rank measure compared with the slicer's value makes it dynamic.

**How did you validate the numbers?**
Compared the KPI cards with SQL totals from `noodles_dw` for the same period.

**What would you improve next?**
Wire the Top N slicer, add sentiment data, and set up a scheduled refresh.
