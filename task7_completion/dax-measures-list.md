# DAX Reference: NoodlesCrypto_TopPerformers

All DAX in `NoodlesCrypto_TopPerformers.pbix`, plus proposed measures that are not in the model yet. For the rest of the report (pages, visuals, data sources), see `powerbi-report-guide.md`.

**Source:** the seven measures below were exported with `EVALUATE INFO.MEASURES()` in DAX query view. Home tables are taken from the table IDs and formulas in that export. Calculated columns, calculated tables and relationships have not been exported yet (see section 6).

---

## 1. Measures at a glance

| # | Measure | Home table | DAX | Format | Used in |
|---|---|---|---|---|---|
| 1 | Total Engagements | `vw_ExecutiveDashboard` | `SUM(vw_ExecutiveDashboard[TotalEngagements])` | `0` | Executive Dashboard card and table, tooltip page, Top 10 filter ranking |
| 2 | Total Likes | `vw_ExecutiveDashboard` | `SUM(vw_ExecutiveDashboard[TotalLikes])` | default | Executive Dashboard table, tooltip page |
| 3 | Total Comments | `vw_ExecutiveDashboard` | `SUM(vw_ExecutiveDashboard[TotalComments])` | default | Executive Dashboard table, tooltip page |
| 4 | Total Retweets | `vw_ExecutiveDashboard` | `SUM(vw_ExecutiveDashboard[TotalRetweets])` | default | Executive Dashboard table, tooltip page |
| 5 | Avg Engagement Score | `vw_ExecutiveDashboard` | `AVERAGE(vw_ExecutiveDashboard[AvgEngagementScore])` | default | Executive Dashboard card and table |
| 6 | Engagement by Platform | `vw_SocialAnalytics` | `SUM(vw_SocialAnalytics[TotalEngagements])` | `0` | Not used by any visual |
| 7 | Top N Count Value | `Top N Count` | `SELECTEDVALUE('Top N Count'[Top N Count], 10)` | `0` | Not used by any visual yet |

---

## 2. Measure details

### 2.1 Total Engagements

```dax
Total Engagements =
SUM ( vw_ExecutiveDashboard[TotalEngagements] )
```

Adds up engagement for the currencies and dates currently in filter context. It is the main KPI and also the ranking measure behind the bar chart's Top 10 filter.

### 2.2 Total Likes, Total Comments, Total Retweets

```dax
Total Likes    = SUM ( vw_ExecutiveDashboard[TotalLikes] )
Total Comments = SUM ( vw_ExecutiveDashboard[TotalComments] )
Total Retweets = SUM ( vw_ExecutiveDashboard[TotalRetweets] )
```

Each sums one type of engagement. They respond to the same filters as Total Engagements, so they can sit side by side in the Executive Dashboard table and the Social Metrics Tooltip page.

### 2.3 Avg Engagement Score

```dax
Avg Engagement Score =
AVERAGE ( vw_ExecutiveDashboard[AvgEngagementScore] )
```

Averages the view's `AvgEngagementScore` column.

**Watch out:** if the view has one row per currency, this is an *average of averages*. Each currency counts equally, however many posts it has, so the headline score can differ from the true average across all posts. See the weighted alternative in section 4.

### 2.4 Engagement by Platform

```dax
Engagement by Platform =
SUM ( vw_SocialAnalytics[TotalEngagements] )
```

Total engagement from `vw_SocialAnalytics`, which is grouped by currency and platform. No visual uses it: the platform bar chart, the donut and the Executive Dashboard bar chart aggregate the `TotalEngagements` column directly (an implicit measure). Either point those visuals at this measure or delete it.

### 2.5 Top N Count Value

```dax
Top N Count Value =
SELECTEDVALUE ( 'Top N Count'[Top N Count], 10 )
```

Reads the number picked in the Top N Count slicer. `SELECTEDVALUE` returns the value when exactly one is selected, and the fallback **10** when nothing or several values are selected. Keep the slicer single-select so the result is predictable.

---

## 3. How the Top N slider currently works

The bar chart on the Executive Dashboard uses Power BI's built-in Top N filter, fixed at **Top 10** by Total Engagements. `Top N Count Value` exists but nothing uses it, so moving the slider changes nothing. Section 4 has the measures that connect them.

---

## 4. Proposed measures (not in the model yet)

Add these to `vw_ExecutiveDashboard` (or a dedicated measures table). Check column names against your model first.

### 4.1 Make the Top N slider work

```dax
Currency Rank =
RANKX (
    ALLSELECTED ( vw_ExecutiveDashboard[CurrencySymbol] ),
    [Total Engagements],
    ,
    DESC,
    DENSE
)
```

```dax
Show In Top N =
IF ( [Currency Rank] <= [Top N Count Value], 1, 0 )
```

Then on the bar chart: remove the fixed Top 10 filter, drag `Show In Top N` into **Filters on this visual**, set it to **is 1**, and apply. Test by moving the slider from 3 to 15 and counting the bars.

Optional dynamic title (apply with the visual's Title > fx option):

```dax
Top N Title =
"Top " & [Top N Count Value] & " Currencies by Engagement"
```

### 4.2 Weighted average engagement score

Only if the view has a post-count column (confirm the name; `TotalPosts` is used here as an example):

```dax
Avg Engagement Score (Weighted) =
DIVIDE (
    SUMX (
        vw_ExecutiveDashboard,
        vw_ExecutiveDashboard[AvgEngagementScore] * vw_ExecutiveDashboard[TotalPosts]
    ),
    SUM ( vw_ExecutiveDashboard[TotalPosts] )
)
```

### 4.3 Share of total (useful on the Platform Analysis page)

```dax
Platform Share % =
DIVIDE (
    [Engagement by Platform],
    CALCULATE ( [Engagement by Platform], ALL ( vw_SocialAnalytics[PlatformName] ) )
)
```

---

## 5. Observations

- **Good:** all measures are explicit, clearly named, and simple to audit.
- **Average of averages:** Avg Engagement Score may not match the true overall average (section 2.3).
- **Unused measures:** Engagement by Platform and Top N Count Value are defined but not used by any visual.
- **Implicit measures:** several visuals sum a column directly instead of using a measure. One shared measure per metric keeps numbers consistent.
- **Mixed tables on one chart:** the Executive Dashboard bar chart ranks with a `vw_ExecutiveDashboard` measure but plots `vw_SocialAnalytics` values. Use a single measure for both so rank and bar length always agree.
- **No `DIVIDE` or time intelligence yet:** fine for now; percentage and growth measures should use `DIVIDE`.

---

## 6. Still to export

Run these in DAX query view and add the results here:

```dax
EVALUATE INFO.CALCULATEDCOLUMNS()
EVALUATE INFO.CALCULATEDTABLES()
EVALUATE INFO.RELATIONSHIPS()
```

---

## 7. DAX quick reference

| Concept | Meaning | Example |
|---|---|---|
| Measure | A calculation evaluated at query time, based on the current filters | `Total Engagements` |
| Calculated column | A value computed row by row and stored in the model | Category flag per row |
| Filter context | The filters from slicers, rows and columns that apply to a calculation | A currency selected on a bar |
| `SUM` | Adds a column | `SUM(table[col])` |
| `SUMX` | Evaluates an expression row by row, then adds | Weighted average numerator |
| `AVERAGE` | Mean of a column | `AVERAGE(table[col])` |
| `DIVIDE` | Safe division that returns blank on divide-by-zero | `DIVIDE(a, b)` |
| `CALCULATE` | Evaluates a measure with changed filters | `CALCULATE([m], ALL(t[c]))` |
| `ALL` | Removes filters from a table or column | Grand totals |
| `ALLSELECTED` | Removes filters from rows or bars but keeps the user's slicer choices | Ranking within the chosen date range |
| `SELECTEDVALUE` | Returns the single selected value, or a fallback | Reading a parameter slicer |
| `RANKX` | Ranks an item against others | `Currency Rank` |

---

## 8. Interview questions

**What is the difference between a measure and a calculated column?**
A calculated column is computed row by row when the data loads and stored in the model. A measure is calculated on demand and responds to the filters in the visual, so it is the right choice for totals, averages and ratios.

**What does `SELECTEDVALUE` do, and why the second argument?**
It returns the value when exactly one is selected in the filter context. The second argument is the fallback for none or several selected; here it is 10, so the chart always has a sensible default.

**Why can't Power BI's Top N filter read a slicer?**
The built-in filter takes a fixed number. A rank measure compared with the slicer's value makes it dynamic.

**`ALL` versus `ALLSELECTED`?**
`ALL` ignores every filter, including the user's slicers. `ALLSELECTED` keeps the user's slicer selections but ignores the filter from the individual row or bar, which is what a ranking within the chosen date range needs.

**Why use explicit measures instead of dragging a column into a visual?**
One definition can be reused, formatted and tested across visuals. Implicit sums are defined separately in each visual, so they can drift apart.

**What can go wrong when averaging a pre-aggregated column?**
An average of group averages gives each group the same weight regardless of size. A weighted average, using the post count, fixes that.

**Why use `DIVIDE` instead of `/`?**
`DIVIDE` returns blank (or a chosen value) on divide-by-zero instead of an error.
