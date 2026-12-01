# User Guide: Noodles Crypto Dashboards

## Overview

This guide explains how to open and use the Noodles dashboards. They show how much attention stablecoin tokens get on social media (Twitter and Reddit), which platform drives more engagement, and how the quality of that engagement differs. They do not contain price, market cap or trading volume data.

---

## 1. Opening the Dashboards

The reports are Power BI Desktop files in the project repository (the README lists the folders):

| File | What it is |
|---|---|
| `NoodlesCrypto_ExecutiveDashboard.pbix` | The main Executive Dashboard (3 pages) |
| `NoodlesCrypto_TopPerformers.pbix` | The Top Performers report (4 pages) |

**To open one**
1. Install Power BI Desktop (free from Microsoft) if you do not already have it.
2. Double-click the `.pbix` file, or open Power BI Desktop and choose **File → Open report**.
3. The report opens with the data it was last saved with. You can use it straight away.

**To load the latest data (optional)**
Click **Home → Refresh**. This needs access to the Noodles MySQL database, so ask the data team if the refresh asks for a password or fails. The reports are not published to the Power BI Service.

---

## 2. Available Dashboards

### 2.1 Executive Dashboard (`NoodlesCrypto_ExecutiveDashboard.pbix`)

**Purpose:** a management overview of which tokens and platforms get the most engagement.

**Page 1: Executive Overview**
- **Cards:** Active Tokens, Average Engagement Score and Total Engagements
- **Engagement trend:** a line chart of daily engagement over time
- **Top Performers table:** tokens ranked by engagement, with a colour scale on the average score (red is low, yellow is medium, green is high)
- **Platform share:** a donut chart showing Twitter versus Reddit
- **Engagement quality by platform:** a column chart comparing the average score of each platform
- **Controls:** a date range slider and a Top N Count slider

**Page 2: Platform Performance Analysis**
- A trend line for each platform over time
- A table with one row per platform (Twitter and Reddit)
- A date range slider

**Page 3: Token Drill-through**
- Details for one token, opened from the Executive Overview (see section 3.4)

### 2.2 Top Performers report (`NoodlesCrypto_TopPerformers.pbix`)

**Purpose:** find the tokens with the most engagement and look at them in detail.

**Pages:** Executive Dashboard, Time Series Analysis, Platform Analysis and Currency Deep Dive.

**How to use it**
- Use the Top N Count slider to choose how many tokens to show (5 to 50).
- Choose a token with the Currency slicer on the Currency Deep Dive page, or right-click a token on the first page and choose **Drill through → Currency Deep Dive**.
- Click a token or platform on any chart to filter the other charts.

---

## 3. Common Tasks

### 3.1 Filter by date range
1. Find the date slider near the top of the page.
2. Drag the two circles, or type start and end dates into the boxes.
3. The trend charts and the token page update to that period.

The cards, the Top Performers table and the platform donut on the Executive Overview always show all-time totals. Their data has no post date, so the date slider does not change them.

### 3.2 Show more or fewer tokens
Drag the **Top N Count** slider. At 5 the table shows the top 5 tokens; at 20 it shows the top 20.

### 3.3 Filter by clicking
Click a token in the table or a platform in the donut. Other charts that share that data are filtered. Click the same item again, or an empty space, to clear the filter.

The overall trend line on the Executive Overview shows all tokens together, so it does not change when you pick one token.

### 3.4 See the detail for one token (drill-through)
1. On the Executive Overview, **right-click** a token in the Top Performers table.
2. Choose **Drill through → Token Drill-through**.
3. The page opens for that token. Use the **back arrow** at the top left to return.

### 3.5 See more detail on a chart
Hover the mouse over a point on a line chart or a slice of the donut. A box appears with extra figures, such as posts, active tokens, average score and platform share.

### 3.6 Save the report as a PDF
1. Choose **File → Export → Export to PDF**.
2. Choose where to save it.

---

## 4. Understanding Key Metrics

| Metric | What it means | How to use it |
|---|---|---|
| Total Engagements | The number of social media posts counted for a token or platform | See where the most attention is |
| Average Engagement Score | The average quality score of the engagement. Higher means stronger interaction | Compare quality, not just volume |
| Active Tokens | The number of tokens with engagement data | Check coverage |
| Engagement Rank | A token's position by total engagements (1 is the highest) | Find the leaders |
| Engagement Quality | A one-word label from the average score: Excellent (40 or more), Good (20 to 39), Average (10 to 19), Low (below 10) | Quick quality check |
| Platform Engagement Share % | A platform's share of all engagements | See which platform drives more |
| Likes, Comments, Retweets | Counts of each type of interaction | See how people engage |
| 7-day average | A smoothed line that averages the last seven days | Spot the real trend behind daily spikes |

Tokens with only a few engagements can show very high or very low average scores. Read those with care.

---

## 5. Tips and Best Practices

**Do**
- Refresh the data before an important meeting.
- Use the date slider and Top N slider to focus on what matters.
- Check the platform quality chart as well as the platform totals.
- Compare the volume and the quality of engagement before drawing conclusions.

**Don't**
- Treat engagement as a measure of price or market performance. The data has no price information.
- Compare tokens with very few engagements to tokens with many.
- Share the `.pbix` files outside the team without checking first.

---

## 6. FAQ

**Q: How often is the data updated?**
A: The data is updated when the data team re-runs the pipeline and the report is refreshed. It is not updated automatically.

**Q: Why do the cards on the Executive Overview not change when I move the date slider?**
A: Those visuals use all-time totals per token and platform, which have no post date. The trend charts and the token page do respond to the date slider.

**Q: Why does the Twitter line cover only a short period?**
A: The Twitter data in this project covers a short window of about two weeks in October 2025, while Reddit covers several years. Narrow the date slider to that window to compare them.

**Q: Why do I see only one row or a few rows?**
A: Check the Top N Count slider and any token you clicked. Click an empty area to clear filters.

**Q: Does this show prices or market cap?**
A: No. It shows social media engagement only.

**Q: Who do I contact for questions?**
A: See the Support section below.

---

## 7. Support

- Contact: Adith Balan
- Project repository: https://github.com/adith-balan/noodles-analytics
- Setup and troubleshooting: see the technical runbook (`task9_completion/docs/technical-runbook.md`)
