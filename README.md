# Foot Locker: metric view examples

Worked examples of Unity Catalog metric views for Foot Locker's multi-fact reporting (sales, inventory and traffic across shared store, product and calendar dimensions). Each folder holds one self-contained Databricks notebook that builds its own sample data, so you can run it in any workspace.

## Folders

### `multi-fact/` — Metric views, relationships and query-time joins (December 2026)

**Notebook:** `FootLocker_MetricViews_Relationships_QueryTimeJoins.ipynb`

Shows how to answer questions that need more than one fact table, such as **sell-through = sales / (sales + end-of-period inventory)**, conversion rate, sales per traffic, inventory turn, average unit retail and average transaction value. It uses two features released in Beta in December 2026:

- **Query-time joins:** join metric views in ordinary SQL. `MEASURE()` keeps every measure correct even when the join repeats rows.
- **Relationships:** declare once in Unity Catalog how fact and dimension metric views relate, so Genie and BI tools can pick the right joins.

What's inside:

- Sample Foot Locker-style data: 5 stores (including footlocker.com), 6 products, a 4-5-4 retail calendar, receipt-level sales, daily inventory snapshots and store traffic.
- One metric view per shared dimension and one per fact, with field descriptions written for Genie. Each fact view joins the dimension views, so it carries their columns without a join in your query.
- Governed views that define the cross-fact KPIs once: a sell-through view and a store conversion view.
- Relationships between them, including two store roles (selling store and fulfilling store).
- At the end, the documented limitations of Publish to Power BI.
- 75 tests. Answers are checked against hand-written SQL (`pass` column). Common mistakes are shown next to the right way. The notebook is saved with the output of a full run. Nine cells are expected errors (known limits) that run and fail on purpose, so you can see each error.
- A "How to find a test" key at the top explains the test IDs (V, K, E, M, L, D, S, P, A).

**Requirements:** Databricks Runtime 19 or later, or a SQL warehouse (query-time joins and relationships are in Beta). Permission to create a schema in the catalog you choose.

**How to run it:** import the `.ipynb` file into your workspace (or open it from a Git folder), attach a SQL warehouse (or a cluster on Runtime 19 or later), fill in the `catalog` and `schema` widgets (use a new schema name: **the notebook starts by dropping the chosen schema with `DROP SCHEMA IF EXISTS ... CASCADE`, so anything already in it is deleted**), then click **Run all**. **Run all stops at the first expected error (V12):** continue each time with **Run all below** from the next cell. A full run takes about 6 to 8 minutes on a SQL warehouse. **The notebook starts with `DROP SCHEMA IF EXISTS ... CASCADE` on the schema you choose, so anything already in that schema is deleted.** Each run rebuilds it from scratch; to clean up, drop the schema.

**Docs:** [Query-time joins](https://docs.databricks.com/aws/en/uc-semantics/metric-views/user-joins) · [Relationships](https://docs.databricks.com/aws/en/uc-semantics/metric-views/relationships) · [Window and semi-additive measures](https://docs.databricks.com/aws/en/uc-semantics/metric-views/advanced-techniques) · [Blog: Beyond the semantic model](https://www.databricks.com/blog/beyond-semantic-model-composable-metrics-ai-agents)

### `conformed-dimension/` — Conformed dimensions across facts (August 2026)

**Notebook:** `conformed_dimensions_example.ipynb`

The earlier example, built on `samples.tpch`. It shows how to define shared (conformed) dimensions once and combine facts inside a single metric view using the YAML `one_to_many` joins available at the time. It predates query-time joins and relationships; for new work, start with the `multi-fact/` notebook.

**How to run it:** this is a Python notebook with `%sql` cells, so attach serverless compute or a cluster (not a SQL warehouse), Databricks Runtime 18.1 or later. Set the `catalog` and `schema` widgets (defaults: `main` and `fl_conformed_dimensions`); the notebook creates the schema if it doesn't exist and uses only those widget values. A full run takes about 1.5 minutes.
