# DAX Measures Reference – NoodlesCrypto Executive Dashboard

**Report:** `reports/NoodlesCrypto_ExecutiveDashboard.pbix`
**Last updated:** 11 November 2026

> Delete the row and section for any measure you did not create in your report, and add any extra ones you made. Table names are shown in lowercase, as Power BI displays them after loading from MySQL.

---

## 1. Summary

| # | Measure | Home table | Used on |
|---|---|---|---|
| 1 | Total Engagements | vw_executivedashboard | Page 1 cards, bar chart, rank |
| 2 | Total Likes | vw_executivedashboard | Engagement mix |
| 3 | Total Comments | vw_executivedashboard | Engagement mix |
| 4 | Total Retweets | vw_executivedashboard | Engagement mix |
| 5 | Average Engagement Score | vw_executivedashboard | Page 1 card, Engagement Quality |
| 6 | Active Tokens | vw_executivedashboard | Page 1 card |
| 7 | Engagement Rank | vw_executivedashboard | Top Performers table, Top N filter |
| 8 | Is In Top N | vw_executivedashboard | Visual filter on Top Performers table |
| 9 | Engagement Quality | vw_executivedashboard | Page 1 card |
| 10 | Total Engagements (Time) | vw_timeseries | Trend line chart |
| 11 | Engagements 7D Avg | vw_timeseries | Trend line chart (second line) |
| 12 | Platform Total Engagements | vw_socialanalytics | Donut, platform table |
| 13 | Platform Avg Engagement Score | vw_socialanalytics | Quality column chart, tooltips |
| 14 | Platform Engagement Share % | vw_socialanalytics | Donut tooltip, platform table |
| 15 | Token Engagements | factsocialengagement | Page 3 token trend |

Optional measures from the brief: Engagements Previous Day, Engagement Growth %, Token Engagement Rank, Engagement Share %, Platform Total Comments, Last Engagement Date, Likes Share %, Comments Share %.

---

## 2. Executive KPI measures

### Total Engagements
```DAX
Total Engagements = SUM ( vw_executivedashboard[TotalEngagements] )
```
- **Purpose:** total engagements across the selected tokens.
- **Format:** whole number with thousands separator.

### Total Likes / Total Comments / Total Retweets
```DAX
Total Likes = SUM ( vw_executivedashboard[TotalLikes] )
Total Comments = SUM ( vw_executivedashboard[TotalComments] )
Total Retweets = SUM ( vw_executivedashboard[TotalRetweets] )
```
- **Purpose:** the components of engagement.
- **Format:** whole number.

### Average Engagement Score
```DAX
Average Engagement Score = AVERAGE ( vw_executivedashboard[AvgEngagementScore] )
```
- **Purpose:** average quality of engagement across tokens.
- **Format:** 2 decimals.
- **Note:** an average of per-token averages, as specified in the brief. Tokens with very few engagements can pull it around.

### Active Tokens
```DAX
Active Tokens = DISTINCTCOUNT ( vw_executivedashboard[CurrencySymbol] )
```
- **Purpose:** number of tokens with engagement data.

---

## 3. Ranking and Top N

### Engagement Rank
```DAX
Engagement Rank =
RANKX (
    ALLSELECTED ( vw_executivedashboard ),
    [Total Engagements],
    ,
    DESC,
    DENSE
)
```
- **Purpose:** rank 1 is the token with the most engagements.
- **Why `ALLSELECTED` on the whole table:** the Top Performers table shows several columns per token (symbol, name, score). Clearing the filters on every column of the view makes each row compare against all the other tokens. A version that cleared only one column returned rank 1 on every row.

### Is In Top N
```DAX
Is In Top N =
IF ( [Engagement Rank] <= [Top N Count Value], 1, 0 )
```
- **Purpose:** lets the **Top N Count** slider control how many rows or bars show.
- **How it is used:** added to a visual's filter pane, Basic filtering, value = 1.
- **Why a measure:** Power BI's built-in Top N filter cannot read a parameter.
- **Depends on:** `Top N Count Value`, created automatically by Modeling → New parameter (whole number, 5 to 50, default 10).

### Token Engagement Rank (optional)
```DAX
Token Engagement Rank =
RANKX (
    ALL ( vw_executivedashboard[CurrencySymbol] ),
    [Total Engagements],
    ,
    DESC,
    DENSE
)
```
- **Purpose:** rank over all tokens, ignoring slicers.
- **Limitation:** only correct in a visual that has `CurrencySymbol` and no other currency columns.

---

## 4. Quality label

### Engagement Quality
```DAX
Engagement Quality =
SWITCH (
    TRUE (),
    [Average Engagement Score] >= 40, "Excellent",
    [Average Engagement Score] >= 20, "Good",
    [Average Engagement Score] >= 10, "Average",
    "Low"
)
```
- **Purpose:** one-word summary of engagement quality for executives.
- **Thresholds:** scaled to this data, where scores run from about 1 to 134 with an average near 26. The brief's 0.8 / 0.6 / 0.4 would label everything "Excellent".

---

## 5. Time intelligence

Requires `dimdate` marked as a date table on `FullDate`, and the relationship `dimdate[FullDate]` to `vw_timeseries[FullDate]`.

### Total Engagements (Time)
```DAX
Total Engagements (Time) = SUM ( vw_timeseries[TotalEngagements] )
```
- **Purpose:** daily engagement totals for the trend line.

### Engagements 7D Avg
```DAX
Engagements 7D Avg =
CALCULATE (
    [Total Engagements (Time)],
    DATESINPERIOD ( dimdate[FullDate], MAX ( dimdate[FullDate] ), -7, DAY )
) / 7
```
- **Purpose:** rolling seven-day average, shown as a second line to smooth spikes.
- **Note:** the X-axis must use `dimdate[FullDate]` for this to vary by day.

### Engagements Previous Day (optional)
```DAX
Engagements Previous Day =
CALCULATE ( [Total Engagements (Time)], DATEADD ( dimdate[FullDate], -1, DAY ) )
```

### Engagement Growth % (optional)
```DAX
Engagement Growth % =
DIVIDE (
    [Total Engagements (Time)] - [Engagements Previous Day],
    [Engagements Previous Day],
    0
) * 100
```
- **Format:** decimal number, shown as a percentage value (already multiplied by 100).

---

## 6. Platform measures

### Platform Total Engagements
```DAX
Platform Total Engagements = SUM ( vw_socialanalytics[TotalEngagements] )
```
- **Purpose:** engagements per platform. Base measure for the two below.

### Platform Avg Engagement Score
```DAX
Platform Avg Engagement Score = AVERAGE ( vw_socialanalytics[AvgEngagementScore] )
```
- **Purpose:** quality of interaction per platform, shown beside quantity.
- **Format:** 2 decimals.

### Platform Engagement Share %
```DAX
Platform Engagement Share % =
DIVIDE (
    [Platform Total Engagements],
    CALCULATE ( [Platform Total Engagements], ALLSELECTED ( vw_socialanalytics[PlatformName] ) ),
    0
)
```
- **Purpose:** each platform's share of total engagements.
- **Format:** Percentage, 1 decimal. There is no `* 100`, because the Percentage format multiplies by 100 already.

### Optional helpers
```DAX
Platform Total Comments = SUM ( vw_socialanalytics[TotalComments] )
Last Engagement Date = MAX ( vw_socialanalytics[LastEngagement] )
```
- `LastEngagement` is the warehouse load date, not a post date. Do not use it on a trend axis.

### Optional share measures (from the brief)
```DAX
Engagement Share % =
DIVIDE (
    [Total Engagements],
    CALCULATE ( [Total Engagements], ALL ( vw_executivedashboard ) ),
    0
) * 100

Likes Share % =
DIVIDE ( SUM ( vw_socialanalytics[TotalLikes] ), [Platform Total Engagements], 0 ) * 100

Comments Share % =
DIVIDE ( SUM ( vw_socialanalytics[TotalComments] ), [Platform Total Engagements], 0 ) * 100
```
- **Engagement Share %:** a token's share of all engagements (value already multiplied by 100, so format as a decimal number, not a percentage).
- **Likes Share % / Comments Share %:** platform likes or comments relative to platform engagements. Use only on visuals built from `vw_socialanalytics`, and not with `Total Comments`, which comes from a different view.

---

## 7. Token detail (Page 3)

### Token Engagements
```DAX
Token Engagements = COUNTROWS ( factsocialengagement )
```
- **Purpose:** number of posts or engagements for the token chosen by drill-through, by date.
- **Why not `Total Engagements`:** `vw_executivedashboard` has no date column, so it cannot vary over time.
- **Relationships used:** `dimcurrency[CurrencyKey]` to `factsocialengagement[CurrencyKey]`, and `dimdate[DateKey]` to `factsocialengagement[DateKey]`.

---

## 8. Validation (spot-checks)

| Check | Expected (at time of writing) |
|---|---|
| Total Engagements card | Matches the total row of the Top Performers table (2,682) |
| Platform Total Engagements | Reddit 1,538 and Twitter 1,144, adding to 2,682 |
| Platform Engagement Share % | About 57.3% and 42.7%, adding to 100% |
| Engagement Rank | 1, 2, 3 in descending order of Total Engagements |
| Token Engagements for one token | Adds up to that token's TotalEngagements in the table |
| Top N slider at 5 and at 20 | Table shows 5 rows, then 20 rows |

If a number differs after you refresh the data, update this table.
