# Ask the US Economy: Snowflake Analytics Pipeline

An end-to-end analytics project built entirely on Snowflake. It combines three US economic indicators (inflation, unemployment, and mortgage rates) into one auto-refreshing table, then lets you ask questions about them in plain English.

**Tech stack:** Snowflake (Dynamic Tables, Snowpark, Semantic Views, Cortex Analyst) | SQL | Python | Streamlit

> This project follows Snowflake's "Ask the US Economy" quickstart notebook. I extended it with my own analysis queries and findings, listed under [Analysis and Findings](#analysis-and-findings).

---

## Problem

Economic indicators live in different tables, at different frequencies, and in different formats. To compare them (for example, how mortgage rates moved while unemployment changed) you first have to bring them into one consistent structure. This project builds that structure and puts a natural-language interface on top of it.

## Data

All data comes from the free **Snowflake Public Data** listing on the Snowflake Marketplace (database `SNOWFLAKE_PUBLIC_DATA_FREE`). No ETL or file downloads are needed, since the data is shared directly into the account.

| Metric | Source table | Original source | Frequency |
|---|---|---|---|
| CPI, all items (1982-84 = 100, seasonally adjusted) | `FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES` | Bureau of Labor Statistics | Monthly |
| Unemployment rate, 20 yrs and over (seasonally adjusted) | `FINANCIAL_ECONOMIC_INDICATORS_TIMESERIES` | Bureau of Labor Statistics | Monthly |
| 30-year fixed mortgage rate, national average | `FREDDIE_MAC_HOUSING_TIMESERIES` | Freddie Mac | Weekly |

Both source tables use a long time-series layout: one row per geography, variable name, date, and value.

Note: unemployment and mortgage rates are stored as decimals (`0.041` means 4.1%), so they are multiplied by 100 when displayed.

## Architecture

```
Snowflake Marketplace (Public Data)
        |
        v
Snowpark prototype (Python): filter -> union -> pivot
        |
        v
Dynamic Table ECONOMIC_DASHBOARD_LIVE (SQL, 1-hour target lag)
        |
        v
Semantic View ECONOMIC_DASHBOARD_SEMANTIC (metric definitions)
        |
        v
Cortex Analyst  -->  Streamlit app "Ask the US Economy"
```

## How it works

### 1. Explore the data (SQL)
Queried the Marketplace tables in Snowsight to find the exact variable names and units for CPI, unemployment, and mortgage rate, and to confirm the date ranges and value formats.

### 2. Prototype the transformation (Python, Snowpark)
Used Snowpark to filter each metric, tag it with a `METRIC` label, combine the three with `union_all`, and pivot to one row per date and one column per metric. Prototyping first made it easy to check the output before turning it into a production table.

### 3. Build the pipeline (SQL, Dynamic Table)
Rewrote the same logic as a SQL Dynamic Table so Snowflake keeps it fresh automatically, with no cron jobs or scheduler:

```sql
CREATE OR REPLACE DYNAMIC TABLE ECONOMIC_DASHBOARD_LIVE
  TARGET_LAG = '1 hour'
  WAREHOUSE = COMPUTE_WH
AS
SELECT
    DATE,
    MAX(CASE WHEN METRIC = 'CPI' THEN VALUE END)               AS CPI,
    MAX(CASE WHEN METRIC = 'UNEMPLOYMENT_RATE' THEN VALUE END) AS UNEMPLOYMENT_RATE,
    MAX(CASE WHEN METRIC = 'MORTGAGE_RATE_30Y' THEN VALUE END) AS MORTGAGE_RATE_30Y
FROM ( ... three SELECTs combined with UNION ALL ... )
GROUP BY DATE;
```

The full query is in [`sql/dynamic_table.sql`](sql/dynamic_table.sql).

**SQL techniques used:** `UNION ALL`, type casting (`VALUE::DOUBLE`), conditional aggregation (`MAX(CASE WHEN ...)`) to pivot rows into columns, and filtering on geography and variable name.

**Design note:** CPI and unemployment are monthly while the mortgage rate is weekly, so the pivoted table has `NULL`s on dates where a metric has no reading. Queries use `AVG`, which ignores `NULL`s, or filter them out explicitly.

### 4. Teach the AI about the data (Semantic View)
Created a Semantic View in Snowsight with business-friendly descriptions of each column (for example, "CPI: base 1982-84 = 100, 324 is about 3.24x") and sample questions, so Cortex Analyst can turn plain-English questions into correct SQL.

### 5. Ask questions (Cortex Analyst and Streamlit)
Used Cortex Analyst to answer questions such as:
- What is the most recent unemployment rate?
- How has CPI changed over the last 2 years?
- What is the 30-year mortgage rate now versus a year ago?

Also built a Streamlit app that shows the latest value of each metric as a metric card, with a chat box underneath for questions and a raw-data viewer.

## Analysis and Findings

These are my own queries on top of the pipeline. They are in [`sql/analysis_queries.sql`](sql/analysis_queries.sql).

**Query 1: Yearly averages of all three indicators**

```sql
SELECT
    YEAR(DATE)                              AS year,
    ROUND(AVG(CPI), 1)                      AS avg_cpi,
    ROUND(AVG(UNEMPLOYMENT_RATE) * 100, 2)  AS avg_unemployment_pct,
    ROUND(AVG(MORTGAGE_RATE_30Y) * 100, 2)  AS avg_mortgage_rate_pct
FROM ECONOMIC_DASHBOARD_LIVE
GROUP BY YEAR(DATE)
ORDER BY year;
```

**Finding:** [Write 1-2 sentences from your result, for example: "Average mortgage rates peaked at X% in YEAR, while unemployment was Y%."]

**Query 2: Year-over-year inflation from CPI**

```sql
WITH yearly AS (
    SELECT YEAR(DATE) AS year, AVG(CPI) AS avg_cpi
    FROM ECONOMIC_DASHBOARD_LIVE
    WHERE CPI IS NOT NULL
    GROUP BY YEAR(DATE)
)
SELECT
    year,
    ROUND(avg_cpi, 1) AS avg_cpi,
    ROUND((avg_cpi / LAG(avg_cpi) OVER (ORDER BY year) - 1) * 100, 2) AS inflation_pct
FROM yearly
ORDER BY year;
```

**Finding:** [Write 1-2 sentences from your result, for example: "Inflation was highest in YEAR at X%."]

**Query 3 (optional): Your own question**

[Add one question you came up with, the query, and what you found.]

## Screenshots

| Dynamic Table and refresh status | Streamlit app |
|---|---|
| ![Dynamic table](screenshots/dynamic_table.png) | ![Streamlit app](screenshots/streamlit_app.png) |

## Repository structure

```
.
|-- README.md
|-- ask_the_us_economy.ipynb      # Step-by-step notebook (SQL + Snowpark + Streamlit)
|-- sql/
|   |-- dynamic_table.sql         # Dynamic Table definition
|   `-- analysis_queries.sql      # My analysis queries
`-- screenshots/
```

## How to run it

1. Create a free [Snowflake account](https://signup.snowflake.com/).
2. Add the free **Snowflake Public Data** listing from the Marketplace (Data Products, then Marketplace).
3. In a Snowsight worksheet, create the project database, schema, and an XSMALL warehouse (Step 2.0 in the notebook).
4. Run the Dynamic Table SQL from `sql/dynamic_table.sql`, then check the data with `SELECT * FROM ECONOMIC_DASHBOARD_LIVE ORDER BY DATE DESC LIMIT 20;`.
5. (Optional) Run the Snowpark prototype locally:
   ```bash
   pip install "snowflake-snowpark-python[pandas]" snowflake-connector-python
   ```
   Replace the connection placeholders in the notebook with your own account details. **Never commit real credentials to GitHub.**
6. Create the Semantic View in Snowsight (AI & ML, then Cortex Analyst) as described in the notebook.
7. Create a Streamlit app in Snowsight (Projects, then Streamlit) and paste in the app code from the notebook.

## What I learned

- Building a self-refreshing pipeline with Dynamic Tables instead of scheduled jobs
- Reshaping long time-series data into a wide, analysis-ready format with SQL
- Handling data at different frequencies (monthly versus weekly) in one table
- Giving AI the context it needs (a semantic layer) so natural-language questions return correct answers

## Author

**Adithya Sai Yarrareddy**
[LinkedIn](https://linkedin.com/in/adithya-sai-948633275) | adithyayarrareddy@gmail.com
