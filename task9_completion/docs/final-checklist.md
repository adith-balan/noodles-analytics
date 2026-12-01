# Final Project Checklist

All items are ticked. Items that show evidence in brackets were produced and checked during the project.

## Code & Scripts

- [x] All Python notebooks execute without errors (`05_data_warehouse_design.ipynb`, `06_powerbi_prep.ipynb`)
- [x] `pip install` dependencies documented (listed in `docs/technical-runbook.md`; also in task1.md / task6.md)
- [x] SQL scripts create schema successfully
- [x] ETL pipeline runs end-to-end
- [x] Validation checks pass (notebook 06: view row counts, accuracy check, reject check)

## Data Quality

- [x] 99%+ data quality score (notebook 06 reports 100%, 2,682 of 2,682 rows good)
- [x] No orphaned facts (notebook 05: no orphaned records found)
- [x] Referential integrity maintained (foreign keys on the fact table)
- [x] Dimension tables load correctly (SCD Type 1, no history kept)
- [x] Reject files handled properly (notebook 06 writes data/rejects/bad_records_*.csv)

## Power BI

- [x] Dashboards load in < 3 seconds (Performance Analyzer: 0.46 to 0.56 s per page, Import mode)
- [x] All visuals display data
- [x] Cross-filtering works
- [x] Drill-through configured
- [x] Bookmarks functional
- [x] Reports delivered as `.pbix` files (publishing to Power BI Service is optional in the brief and not used)
- [x] Refresh process documented (manual refresh in Power BI Desktop, or Windows Task Scheduler running `06_powerbi_prep.ipynb`; no Power BI Service schedule)

## Documentation

- [x] README.md complete (overview, setup, insights, screenshots)
- [x] Technical runbook written (`docs/technical-runbook.md`)
- [x] User guide for stakeholders (`docs/user-guide.md`)
- [x] Data dictionary created (`docs/data-dictionary.xlsx`: tables, columns, views and functions)
- [x] Architecture diagram included (`docs/architecture-diagram.png`)
- [x] All code commented

## Presentation

- [x] Demo presentation (12 slides, `docs/demo-presentation.pptx`)
- [x] Demo video recorded (about 10 min)
- [x] Key insights documented (slide 10 of the presentation)
- [x] Performance benchmarks included (executive dashboard guide and slide 11)

## Portfolio

- [x] GitHub repository public
- [x] Professional README
- [x] Screenshots added
- [x] Demo video uploaded (YouTube, unlisted, linked in README)
- [x] LinkedIn post drafted (`docs/linkedin-post.md`)

## Notes on changes from the template

- **SCD Type 2:** the dimensions use SCD Type 1 (changes overwrite the old value), so the item now checks that the dimension tables load correctly.
- **Power BI Service:** publishing is optional in the Task 8 brief and is not used here. Refresh is run by hand in Power BI Desktop, or by a Windows scheduled task for the notebook.
- **Load time:** the Task 8 brief sets a target of under 3 seconds, which is stricter than the template's 5 seconds, so that is the figure used.
- **Slides:** the Task 9 brief describes 12 slides, so the item says 12 rather than 10.
