# Executive Dashboard Guide – Social Analytics

**Report file:** `reports/NoodlesCrypto_ExecutiveDashboard.pbix`
**Author:** [your name]
**Last updated:** 11 November 2026

---

## 1. Overview

The Executive Dashboard provides a **management-level overview** of:
- Token engagement levels
- Engagement trends over time
- Comparison of performance across social media platforms (Twitter, Reddit)
- Engagement quality (Avg Engagement Score)

The dashboard is built from **optimized views** in the Data Warehouse (`noodles_dw`, MySQL) to ensure:
- High performance
- Easy scalability
- Suitable for executive-level reporting

---

## 2. Key Features

- **Executive KPIs**
  - Total Engagements
  - Average Engagement Score
  - Active Tokens
  - Total Likes / Comments / Retweets
- **Time-based Analysis**
  - Daily engagement trends, with a 7-day rolling average
  - Platform trends over time
- **Platform Comparison**
  - Twitter vs Reddit: volume, share and quality of engagement
- **Interactive Filtering**
  - Filter by time period
  - Filter by token
  - Top N slider to show the top 5 to 50 tokens
- **Drill-through**
  - Right-click a token to view its details
- **Bookmarks** *(delete this item if you did not build bookmarks)*
  - Quickly switch between analysis views
- **Optimized for Performance**
  - Uses summary views instead of the raw fact table, except for the per-token trend

### 2.1 Data model

| Table / view | Type | Used for |
|---|---|---|
| `vw_executivedashboard` | View | Page 1 KPIs and Top Performers table |
| `vw_timeseries` | View | Daily engagement trend (all tokens combined) |
| `vw_socialanalytics` | View | Platform totals, share and quality |
| `vw_platformdaily` | View | Platform trend over time |
| `factsocialengagement` | Fact (one row per post) | Per-token trend on the drill-through page |
| `dimcurrency`, `dimdate`, `dimplatform` | Dimensions | Slicers, drill-through, relationships |

`dimdate` is marked as the date table on `FullDate`. All relationships are one-to-many with single filter direction.

---

## 3. Report Pages

### 3.1 Executive Overview

**Purpose:**
Provides a quick overview of which tokens are experiencing the highest engagement.

**Primary Data Sources:**
- `vw_executivedashboard`
- `vw_timeseries`
- `vw_socialanalytics`

**Main Visuals:**
- KPI cards: Total Engagements, Average Engagement Score, Active Tokens, Engagement Quality
- Engagement trend over time (line chart, with 7-day average)
- Top Performers table: token, name, engagements, average score, rank
- Platform Engagement Share (donut)
- Engagement Quality by Platform (column chart)

**How to Use:**
- Sort by `TotalEngagements`
- Use the **Top N Count** slider to focus on prominent tokens
- Colour scale on the score column: red is low, yellow is medium, green is high

---

### 3.2 Platform Performance Analysis

**Purpose:**
To compare the effectiveness of different social media platforms over time.

**Main Data Sources:**
- `vw_platformdaily`
- `vw_socialanalytics`

**Main Visuals:**
- Platform engagement trend (line chart, one line per platform)
- Platform totals (table with one row per platform)

**Usage:**
- Compare Twitter vs Reddit
- Evaluate the quality of engagement, not just the quantity
- Set the date slicer to a period where both platforms have data (the Twitter sample covers about 15 days in October 2025)

---

### 3.3 Token Drill-through (Currency Details)

**Purpose:**
Detailed analysis of a specific token.

**Main Data Sources:**
- `factsocialengagement`
- `dimdate`
- `dimcurrency`

**Key Visuals:**
- Token engagement trend over time

**How to use:**
- Drill through from the Executive Overview (see 4.3)
- Use the back arrow at the top left to return

---

### 3.4 Executive Storytelling *(optional bonus)*

[Describe this page if you built it, or write "Not built" and delete this section.]

---

## 4. How to Use Dashboard

### 4.1 Date Range Filtering

- Slicer: `dimdate[FullDate]`, style Between, synced across pages
- Used for:
  - Monthly comparisons
  - Short-term / long-term analysis
- **Scope:** it filters the trend charts and the token drill-through chart. The Executive Overview cards, Top Performers table and platform donut come from views with no post date, so they always show all-time totals.

---

### 4.2 Token Filtering

- Click directly on the token in the table or chart
- Or use a slicer on `dimcurrency[Symbol]`
- Visuals that share a relationship with the token are cross-filtered automatically. The all-token daily trend line does not change, because its view has no currency column.

---

### 4.3 Drill-through

- Right-click the token in the Top Performers table on the Executive Overview
- Select **Drill through → Token Drill-through**
- View the token's engagement over time

Drill-through is offered from the Executive Overview only.

---

### 4.4 Bookmarks *(delete this section if you did not build bookmarks)*

Available bookmarks:
- **Overview** – Market overview
- **Top Engagement** – Featured tokens
- **Platform Comparison** – Platform comparison

Use the buttons to quickly switch between views.

---

## 5. Key Metrics Explained

| Metric | Meaning |
|---|---|
| TotalEngagements | Number of engagement records (posts) counted for a token or platform. Likes, comments and retweets are counted separately and are not added into this total |
| AvgEngagementScore | Average engagement quality score per token. Scores in this data run from about 1 to 134, with an average near 26 |
| Average Engagement Score (measure) | Average of the per-token scores on the dashboard |
| Engagement Quality | Label from the average score: 40 or more is Excellent, 20 to 39 is Good, 10 to 19 is Average, below 10 is Low |
| Engagement Rank | Position of a token by total engagements (1 is highest) |
| TotalLikes | Total likes |
| TotalComments | Total comments |
| TotalRetweets | Total shares |
| TotalPosts | Number of posts |
| ActiveCurrencies / Active Tokens | Number of tokens with engagement data |
| Platform Engagement Share % | A platform's share of all engagements |

Full formulas are in `reports/dax-measures-reference.md`.

---

## 6. Refresh & Performance

- **Local refresh:** Home → Refresh in Power BI Desktop (required during development)
- **Service refresh (optional):** daily at 06:00 AM if the report is published; MySQL via On-premises Gateway (ODBC). *Not configured unless you published the report.*
- **Expected refresh time:** under 5 minutes (Service, if configured)
- **Dashboard load time:** target under 3 seconds (Import mode). Measured with Power BI Performance Analyzer (export `PowerBIPerformanceData2.json`, 12 November 2026):

  | Page | Visuals | Time to render all visuals | Slowest visual |
  |---|---|---|---|
  | Platform Performance Analysis | 5 | 0.46 s | Table, 320 ms |
  | Token Drill-through | 7 | 0.51 s | Table, 312 ms |
  | Executive Overview | 8 | 0.56 s | Card, 380 ms |

  Every page loaded in under 0.6 seconds and every visual finished in under 0.4 seconds, so the under-3-seconds target is met. Most of the time is spent in the data queries and in drawing the visuals, not in processing the results.

---

## 7. Troubleshooting

- **No data found**
  - Check the date range slicer
  - Check that no token or platform is selected
- **A visual shows the same value for every token**
  - That visual's view has no currency column; use the token drill-through page for per-token data
- **Top N slider does nothing**
  - Check that the **Is In Top N** measure is in the visual's filter pane and set to 1
- **Slow dashboard loading**
  - Reduce the date filter interval
- **Refresh fail**
  - Check gateway status
  - Check MySQL / ODBC credentials on the gateway

---

## 8. Contact

If there are any issues with the data or dashboard:
- Data Team – Noodles

---

## Screenshots

Saved in `reports/screenshots/`:

- [ ] `page1-executive-overview.png`
- [ ] `page2-platform-performance.png`
- [ ] `page3-token-drill-through.png`
- [ ] `page4-executive-storytelling.png` (if built)
