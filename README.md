# 📊 Leon Bantune | Data Analytics Portfolio

Welcome to my portfolio. I use SQL, Python and Power BI to turn datasets into clear analysis and interactive reports. My projects explore corporate expansion, UAE property investment and NBA player performance.

This page brings together my project repositories, analysis code and dashboards. Each project appears under the tools used, so you can explore the part most relevant to you.

## 📚 Table of Contents

- [Projects at a Glance](#projects-at-a-glance)
- [SQL](#sql)
- [Python](#python)
- [Power BI](#power-bi)
- [Datasets and Supporting Work](#datasets-and-supporting-work)
- [Analytical Context](#analytical-context)

---

## Projects at a Glance

| Project | Focus | Main Question |
| --- | --- | --- |
| [🌍 Mirath — Corporate Expansion Intelligence](https://github.com/Donlee000/mirath_east-africa_intel) | Economic, trade, company and infrastructure analysis | Where could expansion signals point to commercial and industrial property opportunities across East Africa? |
| [🏙️ Edge Realty — UAE Investment Strategy](https://github.com/Donlee000/edge-realty-investment-strategy) | Property scenarios and constrained portfolio allocation | How could an AED 250 million ceiling be allocated across residential or institutional candidates? |
| [🏀 ScoutSync — NBA Player Impact](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact) | Regular-season plus-minus and performance consistency | Which players recorded the strongest scoring margins during their minutes, and how consistent were those results? |

---

## SQL

| Project / Code | Area of Analysis | Project Description |
| --- | --- | --- |
| [Mirath SQL Pipeline](https://github.com/Donlee000/mirath_east-africa_intel/blob/main/sql/azure_sql_pipeline.sql) | Data modelling, analytical views, opportunity rankings | Built staging, analytics and audit schemas, a country dimension and analytical views combining economic, company, trade and infrastructure indicators. Used rankings to compare investment signals across markets. |
| [Edge Realty SQL Analysis](https://github.com/Donlee000/edge-realty-investment-strategy/blob/main/sql/UAE_Sql_Investment_Analysis.sql) | Data quality, rental yields, capital commitments | Wrote queries to examine missing rents and exit values, compare cost-weighted residential yields, and analyse institutional acquisition and development scenarios. Included saved result snapshots alongside the queries. |
| [ScoutSync SQL Analysis](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact/blob/main/sql/scoutsync_nba_player_plus_minus_2025_26.sql) | Player rankings, consistency, correlations, window functions | Created 20 queries covering total and per-36 plus-minus, positive-game rates, home/away splits, streaks, cumulative margins and team leaders. Added duplicate protection and appearance thresholds. |

**Tools:** SQL Server / T-SQL · Azure SQL · Aggregations · Joins · CTEs · Window functions

---

## Python

| Project / Code | Area of Analysis | Project Description | Libraries / Tools |
| --- | --- | --- | --- |
| [Mirath ETL](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/etl-python/etl-python) · [Dagster Assets](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/dagster_home/src/dagster_tutorial/defs) | Data preparation and pipeline development | Standardised workbook columns, filtered country and year coverage, converted data types and exported analytical tables. Added duplicate-key checks, missing-value profiles and separate Dagster assets for data ingestion. | pandas, Dagster, requests |
| [Edge Realty Notebook](https://github.com/Donlee000/edge-realty-investment-strategy/blob/main/jupyter_notebooks/UAE_Jupyter_Investment_Analysis.ipynb) | Exploratory analysis and portfolio optimisation | Audited workbook arithmetic, compared rental yields and used constrained optimisation to select candidates within AED 250 million. Compared single-location and unrestricted allocations, while retaining unspent cash and source-data limitations. | pandas, NumPy, SciPy, Matplotlib, Jupyter |
| [ScoutSync Notebook](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact/blob/main/jupyter_notebooks/nba_scoutsync.ipynb) · [Collection Script](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact/blob/main/browser_data_extract/scoutsync_sources.py) | Game-log analysis and data validation | Analysed regular-season appearances, player totals, consistency and statistical relationships. Built a collection script with CSV validation, duplicate checks and file hashes to track source inputs. | csv, collections, statistics, Selenium, Jupyter |

---

## Power BI

| Project | Dashboard Description | Dashboard Link |
| --- | --- | --- |
| [Mirath — Corporate Expansion Intelligence](https://github.com/Donlee000/mirath_east-africa_intel/blob/main/Power-BI_dasboard.md) | Explores country and industry indicators, company expansion, investment, infrastructure, trade and potential real estate opportunities across East Africa and the UAE. | [View dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTk0OGIyOTItNjU0My00NGQ2LThlMDItY2RkNTMxNWVjNTBhIiwidCI6IjJmYzk3ZGFiLWI2OGYtNDVjNi1iODI4LTJjM2RiYTI5N2I1YSJ9) |
| [Edge Realty — UAE Investment Strategy](https://github.com/Donlee000/edge-realty-investment-strategy/blob/main/Edge-Power-BI_dasboard.md) | Two pages compare residential opportunities and institutional strategies, including rental income, portfolio allocations, capital commitments and cash remaining. | [View dashboard](https://app.powerbi.com/view?r=eyJrIjoiMTM2ZWNkYmEtYzA1ZS00NDE3LWE1MTAtMGZjOTBhYjdmZDYxIiwidCI6IjJmYzk3ZGFiLWI2OGYtNDVjNi1iODI4LTJjM2RiYTI5N2I1YSJ9) |
| [ScoutSync — NBA Player Impact](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact) | Four pages explore cumulative plus-minus, relationships with box-score statistics, game-by-game consistency and franchise leaders for the 2025–26 regular season. | [View dashboard](https://app.powerbi.com/view?r=eyJrIjoiZGJlZDkwMDUtODZiOC00MTAwLWFkNTYtNzRjMzA1NjVlOTgwIiwidCI6IjJmYzk3ZGFiLWI2OGYtNDVjNi1iODI4LTJjM2RiYTI5N2I1YSJ9) |

**Reporting tools:** Power BI · DAX · Power Query · Deneb

---

## Datasets and Supporting Work

| Project | Data | Additional Work |
| --- | --- | --- |
| Mirath | [Source workbooks](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/etl-python/etl-python/data/raw) · [Processed tables](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/etl-python/etl-python/data/processed) | [Research reports](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/Reports) · [Pipeline tests](https://github.com/Donlee000/mirath_east-africa_intel/tree/main/etl-python/etl-python/tests) |
| Edge Realty | [Source workbooks](https://github.com/Donlee000/edge-realty-investment-strategy/tree/main/data/raw) · [Exported analysis](https://github.com/Donlee000/edge-realty-investment-strategy/tree/main/outputs/analysis) | [R analysis](https://github.com/Donlee000/edge-realty-investment-strategy/blob/main/r/UAE_R-Programming_Investment_Analysis.R) · [Property extraction starter](https://github.com/Donlee000/edge-realty-investment-strategy/blob/main/src/edge_extractor.py) |
| ScoutSync | [Four NBA CSV datasets](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact/tree/main/data) | [Data collection and appearance audit](https://github.com/Donlee000/ScoutSync_NBA_Player_Impact/blob/main/browser_data_extract/scoutsync_sources.py) |

## Analytical Context

- **Mirath:** Opportunity rankings organise economic and commercial signals; they do not establish that future property demand will materialise.
- **Edge Realty:** An independent portfolio case study, not commissioned by or affiliated with Edge Realty. The workbooks contain synthetic scenarios and illustrative assumptions. Residential gross rent and institutional net income use different bases; a directly comparable mixed-portfolio net-return conclusion is not established.
- **ScoutSync:** Plus-minus measures the team's scoring margin during a player's minutes. Teammates, opponents and lineups also affect it, so it is not a standalone measure of individual causal impact. Qualification thresholds are documented in the analysis.

---

[Explore my GitHub profile](https://github.com/Donlee000)
