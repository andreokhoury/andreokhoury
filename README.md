# Andre Khoury | Data analyst

I help product and operations teams decide what to release, restock or investigate. In hospitality, I built Tableau dashboards covering over 90% of annual hotel market revenue across a catalog of 150+ products. In university IT, I used SQL to analyze a phone system database with over 800,000 records.

**[Portfolio website](https://andreokhoury.github.io/andreokhoury/) · [Printable résumé](https://andreokhoury.github.io/andreokhoury/#resume)**

[Explore seven Tableau case studies](https://public.tableau.com/app/profile/andre.khoury/vizzes) · [View the SQL and Python behind them](https://github.com/andreokhoury/analytics-portfolio) · [Data dictionaries](#tableau-data-sources)

## Technical skills

- **SQL and Python** · Data validation, window functions, cohort analysis and automated reporting with SQLite and DuckDB
- **Tableau, Power BI and Excel** · Sales, inventory and operational dashboards
- **Product analytics** · A/B testing, retention analysis and paired chatbot evaluations

## Five interactive projects

Open a dashboard to explore the results in your browser, or follow the code link to see the methods, tests and limitations.

| Dashboard | What to investigate | Code |
| --- | --- | --- |
| [AI prompt evaluation](https://andreokhoury.github.io/ai-evaluation-platform/demo/) | **Should the team ship?** Across 600 simulated cases, pass rates rose 4 percentage points overall but fell 6 points for policy lookup. Filter to that intent to inspect 15 regressions. | [Python](https://github.com/andreokhoury/ai-evaluation-platform) |
| [Product A/B test](https://andreokhoury.github.io/product-experiment/) | **Did delaying a game feature improve retention?** Among 90,189 players, day-seven retention was 0.82 percentage points lower in the later-gate group. Check the group sizes before drawing a causal conclusion. | [SQL & Python](https://github.com/andreokhoury/product-experiment) |
| [Automated BI pipeline](https://andreokhoury.github.io/business-intelligence-pipeline/output/) | **Can a manager trust the sales totals?** Trace 86,137 simulated sales rows through the import audit, then switch to gross profit to compare products. | [Python & SQLite](https://github.com/andreokhoury/business-intelligence-pipeline) |
| [Hospital readmissions](https://andreokhoury.github.io/readmission-analytics/) | **What does a limited review miss?** At 20% capacity, logistic regression flagged 448 of 1,159 recorded returns. Compare the random forest and inspect recall by age. Historical research only. | [scikit-learn](https://github.com/andreokhoury/readmission-analytics) |
| [NYC taxi warehouse](https://andreokhoury.github.io/cloud-warehouse/) | **When do pickups peak?** In January 2024, the busiest hour shifted from 6 pm on weekdays to 4 pm on weekends. Select Queens to see where that pattern changes. | [DuckDB & GitHub Actions](https://github.com/andreokhoury/cloud-warehouse) |

## Release decision | AI prompt evaluation

**Recommendation — hold the rollout.** The new prompt passed 322 of 600 simulated cases versus 298 for the baseline. That net gain of 24 hides 27 cases that went from passing to failing. Policy lookup accounts for 15 of those regressions.

I’d review the 15 policy failures first, revise the instructions and rerun all 600 pairs. Before release, I’d check that the fixes preserve the 51 improvements and measure the additional response time and cost.

[Explore the results](https://andreokhoury.github.io/ai-evaluation-platform/demo/) · [Inspect the SQL](https://github.com/andreokhoury/analytics-portfolio/blob/main/01_prompt.sql) · [Review the scoring rules](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Prompt.md)

## Tableau data sources

[Explore all three sources on Tableau Public](https://public.tableau.com/app/profile/andre.khoury/datasources). Each data dictionary includes field definitions, source notes and three Tableau calculations.

| Data dictionary | Coverage | What to investigate |
| --- | --- | --- |
| [AI prompt evaluation](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Prompt.md) | 600 simulated case pairs | Which responses went from passing to failing despite the overall gain in pass rate? |
| [Hotel sales and inventory](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Hotel.md) | 160 products tracked daily in a 2025 simulation | Which high-margin products most often ended the day out of stock? |
| [NYC yellow taxi operations](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Taxi.md) | 2.86 million trips from NYC TLC public records, January 2024 | How do pickup volume and average base fare vary by hour and zone? |

These independent projects were developed with AI assistance. The A/B test, hospital study and taxi warehouse use public data cited in their repositories. The prompt and sales demos use synthetic records.
