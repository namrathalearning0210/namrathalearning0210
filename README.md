# Namratha Pandilla

**Data quality · Analytics engineering · SAP Analytics Cloud**

I work on the steps between a raw export and a dashboard people can trust. In financial reporting, that means checking the data behind a variance before explaining the variance itself.

## What I maintain

### [dqcheck](https://github.com/namrathalearning0210/dqcheck) · Python

A small command-line tool for checking CSV and Excel files before a dashboard refresh. It reports missing keys, duplicate records and other data quality issues in Markdown. Its exit codes let a pipeline stop when a check fails.

For example, two different amounts against the same order ID can pass a full-row duplicate check. With `dqcheck orders.csv --key order_id`, the repeated identifier is what matters.

[Browse the code](https://github.com/namrathalearning0210/dqcheck/tree/main/src/dqcheck) · [Review test runs](https://github.com/namrathalearning0210/dqcheck/actions) · [Report a problem](https://github.com/namrathalearning0210/dqcheck/issues)

## My analytics work

- **SAP Analytics Cloud** — budget models, cost allocation, forecasting and stories that compare actuals with budgets.
- **SQL and Python** — data validation, transformations and repeatable reporting.
- **Power BI** — operational dashboards and KPI analysis.

If you use dqcheck, I’d like to hear which issue it caught or missed. A few synthetic rows and the result you expected are enough to start a discussion.
