# Data analyst | Product, AI & operations

I use SQL and Python to investigate how people use products and where operations can improve. I’ve evaluated chatbot features, analyzed hotel market sales across 150+ products, and queried a university phone system with over 800,000 records. I build dashboards in Tableau and Power BI to help teams act on the results.

**[Explore seven Tableau case studies](https://public.tableau.com/app/profile/andre.khoury/vizzes)** · [View the SQL and Python behind them](https://github.com/andreokhoury/analytics-portfolio) · [Data dictionaries](#tableau-data-sources)

## Five interactive projects

Open a dashboard to explore the results in your browser, or follow the code link to see the methods, tests and limitations.

| Dashboard | What to investigate | Code |
| --- | --- | --- |
| [AI prompt evaluation](https://andreokhoury.github.io/ai-evaluation-platform/demo/) | **Should the team ship?** Across 600 simulated cases, pass rates rose 4 percentage points overall but fell 6 points for policy lookup. Filter to that intent to inspect 15 regressions. | [Python](https://github.com/andreokhoury/ai-evaluation-platform) |
| [Product A/B test](https://andreokhoury.github.io/product-experiment/) | **Did delaying a game feature improve retention?** Among 90,189 players, day-seven retention was 0.82 percentage points lower in the later-gate group. Check the group sizes before drawing a causal conclusion. | [SQL & Python](https://github.com/andreokhoury/product-experiment) |
| [Automated BI pipeline](https://andreokhoury.github.io/business-intelligence-pipeline/output/) | **Can a manager trust the sales totals?** Trace 86,137 simulated sales rows through the import audit, then switch to gross profit to compare products. | [Python & SQLite](https://github.com/andreokhoury/business-intelligence-pipeline) |
| [Hospital readmissions](https://andreokhoury.github.io/readmission-analytics/) | **What does a limited review miss?** At 20% capacity, logistic regression flagged 448 of 1,159 recorded returns. Compare the random forest and inspect recall by age. Historical research only. | [scikit-learn](https://github.com/andreokhoury/readmission-analytics) |
| [NYC taxi warehouse](https://andreokhoury.github.io/cloud-warehouse/) | **When do pickups peak?** In January 2024, the busiest hour shifted from 6 pm on weekdays to 4 pm on weekends. Select Queens to see where that pattern changes. | [DuckDB & GitHub Actions](https://github.com/andreokhoury/cloud-warehouse) |

## Tableau data sources

[Explore all three sources on Tableau Public](https://public.tableau.com/app/profile/andre.khoury/datasources). Each data dictionary includes field definitions, source notes and three Tableau calculations.

| Data dictionary | Coverage | What to investigate |
| --- | --- | --- |
| [AI prompt evaluation](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Prompt.md) | 600 simulated case pairs | Which responses went from passing to failing despite the overall gain in pass rate? |
| [Hotel sales and inventory](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Hotel.md) | 160 products tracked daily in a 2025 simulation | Which high-margin products most often ended the day out of stock? |
| [NYC yellow taxi operations](https://github.com/andreokhoury/analytics-portfolio/blob/main/tableau-sources/Taxi.md) | 2.86 million trips from NYC TLC public records, January 2024 | How do pickup volume and average base fare vary by hour and zone? |

These independent projects were developed with AI assistance. The A/B test, hospital study and taxi warehouse use public data cited in their repositories. The prompt and sales demos use synthetic records.
