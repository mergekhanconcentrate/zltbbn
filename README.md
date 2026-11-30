> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Financial Market Return and Risk Analysis

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white) ![Data](https://img.shields.io/badge/Data-Public%20historical%20data-0F766E) ![Scope](https://img.shields.io/badge/Scope-282%20months-475569)

This analysis explains price movements and risk in financial markets using time-series data.

**Analysis focus:** time-series analysis, return calculation, risk indicators, and data quality validation

| Purpose | Deliverable |
| --- | --- |
| View results | [Key metrics](results/metrics.json) · [Annual SQL aggregates](results/sql_result.csv) · [Analysis of worst months](results/worst_months.csv) |
| Review analysis code | [Python](analyze.py) · [SQL](analysis.sql) |
| Review data definitions | [Analysis CSV](data/fact.csv) · [Data dictionary](data/DICTIONARY.md) |
| Check reproducibility | [Validation results](results/validation.json) · [Dependencies](requirements.txt) |
| View the report | [HTML report](report.html) — download and extract, then open in a browser |
| Future BI work | [Power BI build specification](powerbi/BUILD.md) · [DAX examples](powerbi/measures.dax) — not verified in Desktop |


Public historical data. This does not represent corporate performance or employer data.

## Question
Can long-term price growth and downside risk during the holding period be visualized separately?

## Method
I checked data types, uniqueness, missing values, and the time series, then calculated metrics in Python. I aggregated separately in SQLite and cross-checked counts and key metrics. Processing results are recorded in results/validation.json.

## Key results
Cumulative price return was 204.8%, and the annualized growth rate was 4.9%. Meanwhile, the maximum drawdown based on monthly observations was -50.8%; growth alone does not explain risk.

## Suggested improvements
View returns and drawdowns on the same screen. For the next validation, add a dividend-inclusive index and a yen-converted series, and use a consistent comparison period. Do not provide buy/sell recommendations.

## Additional validation and interpretation
The peak month of the maximum drawdown was 2007-10, and the bottom month was 2009-03. The recovery month that exceeded the same monthly average price was 2013-03. Because highs before the start month are not included, the result depends on the period.

## Interpretation constraints
Public monthly data from January 2000 to June 2023. This compares monthly average prices and is not based on month-end closing prices, daily risk, or dividend-inclusive returns. It excludes fees, taxes, and foreign exchange. No investment strategy backtesting or future forecasting was performed. Data from July 2023 onward is outside the scope because the source structure changes.

## Reproduction steps
On Python 3.11 or later, run `python -m pip install -r requirements.txt`, then run `python analyze.py`. You can reproduce the results from the bundled data without downloading anything. Fixed seed=20261030. Output is written to this folder. The analysis process does not modify the input data (the mock-case raw.csv is regenerated).

## Deliverables
- report.html: an analysis report that can be viewed in a browser
- data/fact.csv and DICTIONARY.md: analysis data and definitions
- analyze.py: execution code for generation, processing, analysis, and validation
- analysis.sql and results/analysis.sqlite: executed SQL and DB
- charts/: SVG graphs
- powerbi/: DAX and Desktop build specification (PBIX not created)

Technologies used: Python, Pandas, NumPy, SQLite, SVG. Power BI is design-only and is not listed as an implemented skill.


## Chart preview

![market](./charts/market.svg)

![risk](./charts/risk.svg)

To view the HTML report, download and extract this repository, then open `report.html` in a browser.


## Related portfolios

- [business-process-kpi-portfolio](https://github.com/livemlife/business-process-kpi-portfolio)
- [software-quality-defect-portfolio](https://github.com/livemlife/software-quality-defect-portfolio)

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
