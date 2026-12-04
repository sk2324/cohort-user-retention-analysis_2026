# User Retention Analysis: Cohort Analysis (SQL + Google Sheets)

Cohort analysis of user retention (Retention Rate) comparing the behavior and long-term engagement of promo-acquired users versus organic users over a 6-month observation window.

**Tools:** PostgreSQL (DBeaver), Google Sheets

---

## Goal
Evaluate how user retention changes during the first months after signup and compare the behavior of users acquired through promotional campaigns (`promo_signup_flag = 1`) and organically (`promo_signup_flag = 0`).

## Tools
- **DBeaver (PostgreSQL):** data cleaning, regex-based date parsing, anomaly filtering, and cohort aggregation
- **Google Sheets:** pivot cohort tables, retention rate formulas, gradient conditional formatting, and interactive slicers

## Data

Two raw tables from a PostgreSQL database:

| Table | Description |
|---|---|
| `cohort_users_raw` | Users: signup date (text in mixed formats), acquisition source, device, `promo_signup_flag` |
| `cohort_events_raw` | User events: event date (text in mixed formats), event type, revenue |

Data quality issues resolved during preparation: dates stored as strings in multiple formats (`YYYY-MM-DD`, `DD-MM-YYYY`, `DD.MM.YYYY`, `DD-MM-YY`), missing values (`NULL`), test events (`test_event`), events recorded prior to a user's signup date, and records outside the observation period.

## Part 1. SQL: Preparing the Cohort Data

The query (see [`cohort_analysis.sql`](https://github.com/sk2324/cohort-user-retention-analysis_2026/blob/main/Sql_cohort_analys.txt)) is structured using four CTEs:

1. **`users_parsed` CTE** — cleaned `signup_datetime`: trimmed whitespace, stripped timestamps, standardized separators with `REGEXP_REPLACE()`, validated date patterns (`YYYY-MM-DD`, `DD-MM-YYYY`, `DD-MM-YY`), and converted values to `TIMESTAMP` via `TO_DATE()`.
2. **`events_parsed` CTE** — applied the same regex normalization and date parsing pipeline to `event_datetime`.
3. **`user_activity` CTE** — joined users and events on `user_id`, filtered out `NULL` dates/event types, excluded `test_event` records, removed events occurring earlier than `signup_ts`, truncated dates to calendar months (`DATE_TRUNC('month', ...)`), and calculated `month_offset` (months elapsed since registration).
4. **Final Aggregation** — counted unique active users (`COUNT(DISTINCT user_id)`) grouped by `promo_signup_flag`, `cohort_month`, and `month_offset` within the January–June 2025 observation window (`2025-01-01` to `2025-06-01`).

**Output fields:** `promo_signup_flag`, `cohort_month`, `month_offset`, `users_total`

## Part 2. Google Sheets: Cohort Tables

The aggregated query output was imported into Google Sheets (tabs: `Data`, `Cohort_tables`, `Conclusions`, `SQL`):

- **Cohort Table (Active Users Count)** — pivot table with `cohort_month` in rows, `month_offset` (`0` to `5`) in columns, and `users_total` as values, styled with a color gradient.
- **Retention Rate Table (%)** — mirrors the cohort matrix structure, calculating each period's active users as a percentage of Month 0 (`Month 0 = 100%`), keeping future/unobserved periods blank.
- **Interactive Slicer (`promo_signup_flag`)** — filters both cohort matrices dynamically between promo users (`1`), organic users (`0`), and total combined traffic (600 starting users across 6 cohorts).

![Cohort tables, promo users](https://raw.githubusercontent.com/sk2324/cohort-user-retention-analysis_2026/main/cohort_promo.PNG)

*Cohort tables filtered by promo users (`promo_signup_flag = 1`): active user counts and Retention Rate by month*

![Cohort tables, organic users](https://raw.githubusercontent.com/sk2324/cohort-user-retention-analysis_2026/main/cohort_organic.PNG)
*Cohort tables filtered by organic users (`promo_signup_flag = 0`): active user counts and Retention Rate by month*

## Key Findings & Conclusion

- **Organic users (`promo_signup_flag = 0`) demonstrate strong long-term retention:** 73–87% of organic users remain active in Month 1, and ~55% stay retained by Month 5.
- **Promo users (`promo_signup_flag = 1`) experience steep early churn:** retention drops to 53–61% in Month 1 and falls to ~8% by Month 5.
- **Conclusion:** While promotional campaigns effectively drive initial signups, they attract lower-intent users with significantly higher churn. Marketing efforts should focus on improving early onboarding for promo cohorts and optimizing acquisition spend toward higher-LTV organic channels.

## What I Practiced

- Cohort analysis and Retention Rate modeling across acquisition channels
- **SQL (PostgreSQL):** regex date cleaning (`REGEXP_REPLACE`, `CASE`, `TO_DATE`), multi-step CTEs, `INNER JOIN`, data quality filtering, and month-offset calculations
- **Google Sheets:** pivot tables, relative retention formulas, gradient conditional formatting (heatmaps), and interactive slicers
- Translating cohort metrics into actionable product and marketing recommendations

## What I Did
1. Standardized inconsistent text-formatted dates and cleaned anomalies in raw user and event tables
2. Joined user and event logs and filtered out test activity and pre-signup timestamps
3. Defined monthly registration cohorts and calculated user lifetime (`month_offset`)
4. Built interactive user-count and Retention Rate cohort heatmaps in Google Sheets
5. Compared promo vs. organic retention curves and summarized acquisition quality insights

## Result & Author

- **Google Sheets Project:** [Cohort Retention Analysis Workbook](https://docs.google.com/spreadsheets/d/1LG14Hr0Hd1o1lHTkWHercBb82AdNsqW-QBJqWqWCyOA/edit?gid=38491521#gid=38491521)
- **Author:** Oleksandr Kosenko — [GitHub](https://github.com/sk2324)
