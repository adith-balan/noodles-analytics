# Technical Runbook: Noodles Crypto Analytics

**Owner:** Adith Balan
**Last updated:** 30/11/2026

---

## 1. System Overview

Python-based ETL pipeline loading stablecoin social engagement data (Twitter and Reddit) into MySQL (`noodles_dw`), with Power BI dashboards for executive reporting (connect via ODBC or the MySQL connector).

```
JSON files  >  Python (pandas) staging  >  MySQL star schema  >  aggregation tables and views  >  Power BI
```

The pipeline runs from two Jupyter notebooks. There are no separate script files.

| Notebook | What it does |
|---|---|
| `05_data_warehouse_design.ipynb` | Reads the JSON files, cleans them, and loads the star schema: DimCurrency, DimDate, DimPlatform and FactSocialEngagement |
| `06_powerbi_prep.ipynb` | Builds the aggregation tables and the four Power BI views (`vw_ExecutiveDashboard`, `vw_TimeSeries`, `vw_SocialAnalytics`, `vw_PlatformDaily`), then runs the validation cells |

Always run 05 before 06, because the aggregations are built from the warehouse tables.

---

## 2. Prerequisites

| Item | Notes |
|---|---|
| Windows 11 | The pipeline was built and run on Windows |
| Python 3.14 | The version used for this project, with `jupyter` installed |
| MySQL Server | The server must be running on `localhost:3306`; MySQL Workbench is useful for checks |
| Power BI Desktop | To open and refresh the reports |
| MySQL Connector/NET | Needed by Power BI to connect to MySQL (or use an ODBC DSN instead) |
| Python packages | `pandas`, `sqlalchemy`, `pymysql`, `python-dotenv`, `openpyxl`, `jupyter` |
| Source data | The four JSON files: `v2_token.json`, `v2_token_overview.json`, `v4_x_tweets.json`, `v5_reddit_post_engagement.json` |

---

## 3. First-Time Setup

1. Copy the project folder to the machine and open a terminal in it.
2. Create and activate a Python environment:
   ```
   python -m venv venv
   venv\Scripts\activate
   ```
3. Install the packages:
   ```
   pip install pandas sqlalchemy pymysql python-dotenv openpyxl jupyter
   ```
4. Set the MySQL connection details. Notebook 06 reads them from a `.env` file in the project root, with these variables: `DB_HOST` (default `localhost`), `DB_PORT` (`3306`), `DB_NAME` (`noodles_dw`), `DB_USER` (`root`) and `DB_PASSWORD`. Notebook 05 has the same five settings written in its connection cell, so edit `DB_USER` and `DB_PASSWORD` there to match your machine. Never commit the `.env` file or a real password.
5. Start MySQL and confirm you can connect with MySQL Workbench using the same details.
6. Put the four JSON files in the same folder as `05_data_warehouse_design.ipynb`. The notebook reads them by file name.

---

## 4. Daily Operations

### 4.1 Run the pipeline manually

1. Open a terminal in the project folder and activate the environment:
   ```
   venv\Scripts\activate
   ```
2. Start Jupyter:
   ```
   jupyter notebook
   ```
3. Open `05_data_warehouse_design.ipynb` and choose **Kernel → Restart & Run All**. Wait for the last cell to finish.
4. Open `06_powerbi_prep.ipynb` and choose **Kernel → Restart & Run All**.
5. Check the success indicators and the expected results below.

**Expected duration:** a few minutes for each notebook, depending on the machine. The run is finished when the last cell stops running and the validation output appears.

**Success indicators**
- Every cell runs with no red error output.
- The validation cells in `06_powerbi_prep.ipynb` (Cell 7 and the QA cells) show every view with more than 0 rows.
- The Twitter likes total printed by the load is greater than 0.
- The row counts match the table below.

### 4.2 Expected results after a successful run

These are the counts for the current data. They change if the source files change.

| Object | Rows |
|---|---|
| `dimcurrency` | 78 |
| `dimdate` | 2,112 |
| `dimplatform` | 2 |
| `factsocialengagement` | 2,682 |
| `CurrencySummary` | 33 |
| `DailySocialSummary` | 619 |
| `SocialEngagementSummary` | 41 |
| `FactSocialEngagementEnriched` | 2,682 |
| `vw_ExecutiveDashboard` | 33 |
| `vw_TimeSeries` | 619 |
| `vw_SocialAnalytics` | 41 |
| `vw_PlatformDaily` | 628 |

The JSON files hold 3,918 tweets and 1,797 Reddit posts (5,715 in total), but the fact table holds 2,682 rows. Only posts whose token symbol matches a token in the currency dimension are kept (an inner join on the symbol): 1,144 of the 3,918 tweets and 1,538 of the 1,797 Reddit posts. The rest are not about the 33 tokens in the warehouse, so they are left out.

### 4.3 Automated execution (optional)

This is not set up by default; the pipeline is run by hand. Only `06_powerbi_prep.ipynb` is scheduled below, because it rebuilds the aggregations and views from the warehouse tables. Re-run `05_data_warehouse_design.ipynb` by hand when the source JSON files change. A scheduled run only works while the computer is on and MySQL is running.

**Windows (Task Scheduler)**
1. Open **Task Scheduler**.
2. Choose **Create Basic Task** and name it "Noodles ETL".
3. Trigger: **Daily** at 6:00 AM.
4. Action: **Start a program**.
   - Program: `C:\path\to\noodles-analytics\venv\Scripts\jupyter.exe`
   - Arguments: `nbconvert --to notebook --execute --inplace 06_powerbi_prep.ipynb`
   - Start in: `C:\path\to\noodles-analytics` (the project folder that holds the notebook)
5. Finish, then right-click the task and choose **Run** once to test it. Check the notebook's validation cells for errors afterwards.

**Linux / Mac (cron)**
```
# Run daily at 6 AM
0 6 * * * cd /path/to/noodles-analytics && jupyter nbconvert --to notebook --execute --inplace 06_powerbi_prep.ipynb
```

The `--to notebook --inplace` options make the run save its results back into the notebook, so you can open it and read any error. Without them, `nbconvert` writes a separate HTML file instead.

### 4.4 Refresh Power BI

**Power BI Desktop (current setup)**
1. Open `NoodlesCrypto_ExecutiveDashboard.pbix` from `task9_completion/docs`.
2. Click **Home → Refresh**.
3. Check the Executive Overview: Total Engagements should read 2,682 and Active Tokens 33.

**Power BI Service (not configured)**
The report is not published, so there is no scheduled refresh or gateway. If you publish later, a gateway is needed for a local MySQL database.

---

## 5. Monitoring and Validation

Run these in MySQL Workbench against `noodles_dw`.

**Row counts of the warehouse tables**
```sql
SELECT 'dimcurrency' AS tbl, COUNT(*) AS n FROM dimcurrency
UNION ALL SELECT 'dimdate', COUNT(*) FROM dimdate
UNION ALL SELECT 'dimplatform', COUNT(*) FROM dimplatform
UNION ALL SELECT 'factsocialengagement', COUNT(*) FROM factsocialengagement;
```

**Orphaned facts (each query should return 0)**
```sql
SELECT COUNT(*) FROM factsocialengagement f
LEFT JOIN dimcurrency c ON f.CurrencyKey = c.CurrencyKey WHERE c.CurrencyKey IS NULL;

SELECT COUNT(*) FROM factsocialengagement f
LEFT JOIN dimdate d ON f.DateKey = d.DateKey WHERE d.DateKey IS NULL;

SELECT COUNT(*) FROM factsocialengagement f
LEFT JOIN dimplatform p ON f.PlatformKey = p.PlatformKey WHERE p.PlatformKey IS NULL;
```

**Twitter has likes and a non-zero score**
```sql
SELECT dp.PlatformName, COUNT(*) AS fact_rows, SUM(f.Likes) AS total_likes,
       ROUND(AVG(f.EngagementScore), 4) AS avg_engagement_score
FROM factsocialengagement f
JOIN dimplatform dp ON f.PlatformKey = dp.PlatformKey
GROUP BY dp.PlatformName;
```
Expected: Reddit 1,538 rows and Twitter 1,144 rows, both with likes above 0.

**The platform daily view has more than one date per platform**
```sql
SELECT PlatformName, COUNT(DISTINCT FullDate) AS distinct_days,
       MIN(FullDate) AS min_date, MAX(FullDate) AS max_date
FROM vw_PlatformDaily
GROUP BY PlatformName;
```

---

## 6. Troubleshooting

### ImportError: No module named 'pandas'
Install the packages in the active environment:
```
pip install pandas sqlalchemy pymysql python-dotenv openpyxl
```

### Database connection fails (sqlalchemy OperationalError)
1. Check the MySQL service is running (Windows **Services**, look for MySQL).
2. Check the user, password, host and port in the `.env` file.
3. Test the connection from a notebook cell:
   ```python
   from sqlalchemy import create_engine, text
   engine = create_engine("mysql+pymysql://USER:PASSWORD@localhost:3306/noodles_dw")
   with engine.connect() as conn:
       print(conn.execute(text("SELECT 1")).scalar())
   ```

### Tables or views are empty after a run
1. Check the JSON files are in the folder the notebook reads and can be opened.
2. Re-run `05_data_warehouse_design.ipynb`, then `06_powerbi_prep.ipynb`, in that order.
3. Read the output of the first cell that shows an error.

### Twitter engagement score is 0 in the report
The Twitter data was loaded without the `public_metrics` fields. Re-run the Twitter load cell in the Task 5 notebook, then Task 6, then refresh Power BI.

### Power BI shows only one date on the platform trend
The chart must use `vw_PlatformDaily[FullDate]` on the X-axis as a plain date, not the Day field or `LastEngagement`.

### Power BI cannot connect (MissingClientLibrary)
Install **MySQL Connector/NET** on the same Windows machine, restart Power BI Desktop, and try again. You can use an ODBC connection as an alternative.

### Views are missing in the Power BI Navigator
Re-run the view-creation cells of `06_powerbi_prep.ipynb` (Cells 6 and 7), confirm the database is `noodles_dw`, and click Refresh in the Navigator.

### Power BI shows old numbers after a run
Click **Home → Refresh** in Power BI Desktop. The report uses Import mode, so it only updates when you refresh.

---

## 7. File Locations

| Resource | Path |
|---|---|
| JSON source files | Same folder as `05_data_warehouse_design.ipynb` |
| Pipeline notebooks | `05_data_warehouse_design.ipynb`, `06_powerbi_prep.ipynb` (project root) |
| Power BI report | `task9_completion/docs/NoodlesCrypto_ExecutiveDashboard.pbix` |
| Documentation | `docs/` |
| Environment variables | `.env` in the project root, used by notebook 06 (never commit this file) |

---

## 8. Database Information

- **Server:** localhost
- **Database:** `noodles_dw`
- **Core tables:** `dimcurrency`, `dimdate`, `dimplatform`, `factsocialengagement`
- **Aggregation tables:** `CurrencySummary`, `DailySocialSummary`, `SocialEngagementSummary`, `FactSocialEngagementEnriched`
- **Reporting views:** `vw_ExecutiveDashboard`, `vw_TimeSeries`, `vw_SocialAnalytics`, `vw_PlatformDaily`
- **Authentication:** MySQL user from `.env`
- **Power BI mode:** Import

---

## 9. Key Contacts

| Role | Name |
|---|---|
| Data Engineer | Adith Balan |
| Database Admin | Adith Balan |
| Business Owner | Course project, no separate business owner |

---

## 10. Backup and Recovery

### Database backup
Run from a Windows terminal:
```
mysqldump -u root -p noodles_dw > backups\noodles_dw_YYYYMMDD.sql
```

### Restore
```
mysql -u root -p noodles_dw < backups\noodles_dw_YYYYMMDD.sql
```

After a restore, re-run `06_powerbi_prep.ipynb` if the views need rebuilding, then refresh Power BI.

### Code backup
- Code and documents are versioned in Git.
- Repository: https://github.com/adith-balan/noodles-analytics
