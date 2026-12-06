# Pandas Retail Analytics and Data Quality Lab

A practical Pandas learning project built around retail sales data and supporting synthetic operational datasets. The project develops the skills needed to inspect data, identify quality issues, build an analytical dataset, aggregate measures, reshape DataFrames, and validate reporting outputs.

The project is deliberately **practice-first**. Each topic should be learned through a short explanation, a small guided example, and an assignment using the existing data. The objective is to understand and validate the transformations, not to build a large software platform.

---

## 1. Project objectives

By the end of the project, the working notebooks should demonstrate that you can:

- Inspect unfamiliar datasets and profile their structure, data types, nulls, duplicates, distributions, and memory usage.
- Define and execute practical data-quality checks: keys, nullability, referential integrity, domain constraints, and temporal consistency.
- Reason about table relationships, join cardinality, and the grain of a resulting dataset.
- Build a denormalized analytical dataset with Pandas joins.
- Engineer date and numeric features.
- Aggregate data with `groupby()` and reshape results with `pivot()` and `pivot_table()`.
- Work with MultiIndex objects and reshape between long and wide formats.
- Produce business-oriented tables and validate their totals, denominators, and assumptions.

### Project boundary

This is a **Pandas, data-quality, and analytical reporting exercise**. It is not intended to become a full data platform project.

Out of scope for this project:

- Airflow, Spark, Databricks, dbt, or other orchestration/platform infrastructure.
- Machine learning or forecasting.
- A new general-purpose data-quality framework.
- A dashboard or visualization platform.
- Artificial relationships between tables that do not exist in the data model.

The existing datasets are sufficient for the remaining work. Do not add more tables or joins unless a specific business question requires them.

---

## 2. Dataset overview

The project contains 15 tables: eight source/Olist-style tables and seven synthetic operational tables.

### Sales and customer domain

| Table | Rows | Role |
|---|---:|---|
| `customers` | 99,441 | Customer attributes |
| `orders` | 99,441 | Order-level facts and timestamps |
| `order_items` | 112,650 | Purchased items within orders |
| `products` | 32,951 | Product attributes and original category |
| `sellers` | 3,095 | Seller attributes |
| `payments` | 103,886 | Payment records |
| `reviews` | 99,224 | Customer review records |
| `category_translation` | 71 | Portuguese-to-English category mapping |

### Synthetic operational domain

| Table | Rows | Role |
|---|---:|---|
| `stores` | 80 | Store reference data |
| `employees` | 750 | Employee records |
| `inventory` | 2,636,080 | Store/product inventory records |
| `returns` | 4,823 | Return records |
| `deliveries` | 97,658 | Delivery records |
| `promotions` | 50 | Promotion records |
| `monthly_targets` | 2,880 | Store/month targets |

The inventory dataset is large (approximately 452.51 MB in the original profiling). Avoid committing large raw or generated CSV files to Git unless there is a deliberate reason. Prefer keeping data-generation scripts and instructions in the repository, and storing the data outside Git or using an appropriate large-file/data-storage mechanism.

### Important data-model boundaries

The sales domain and operations domain are separate in the current schema.

**Sales path:**

`customers → orders → order_items → products`

The product category is enriched through `category_translation`. Sellers are associated with order items through `seller_id`.

**Operations path:**

`stores → inventory` and `stores → employees` / `monthly_targets`.

There is no `store_id` relationship in `orders` or `order_items`. Do not invent a store-to-order relationship or join sales to stores/inventory without a real key.

### Environment and execution

The project is notebook-based and requires Python, Pandas, NumPy, and Jupyter. Create a virtual environment in the repository so project dependencies remain separate from other work.

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas numpy jupyterlab ipykernel
jupyter lab
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install pandas numpy jupyterlab ipykernel
jupyter lab
```

Use the virtual environment as the notebook kernel. Run the notebooks in their intended order and confirm that input data paths match the local repository layout. The README does not assume that the raw datasets are stored in Git. Once the working environment is stable, record the tested package versions in a `requirements.txt` file.

---

## 3. Analytical dataset and grain

The main analytical dataset is `sales_df`.

It is built from these five tables:

1. `orders`
2. `order_items`
3. `products`
4. `category_translation`
5. `customers`

The intended grain is:

> **One row in `sales_df` represents one product/order item purchased in an order.**

The natural key is `(order_id, order_item_id)`.

Expected shape: **112,650 rows**.

The main join sequence is:

1. Join `orders` to `order_items` on `order_id`.
2. Enrich with `products` on `product_id`.
3. Enrich with `category_translation` on the original Portuguese category.
4. Enrich with `customers` on `customer_id`.

Validate row counts and join cardinality after each merge. The item-level row count should remain 112,650 after the product, category, and customer enrichments.

### Revenue definition

The project currently uses:

`revenue = price + freight_value`

This is an **analytical order-item value including freight**. It should not automatically be interpreted as recognized accounting revenue.

---

## 4. Current project status

This tracker reflects the actual project checkpoint as of **6 December 2026**. Update the checkboxes as work is completed.

### Completed

- [x] **Stage 1 — Load and inspect the datasets.** Profiled all 15 tables: shapes, sample rows, schema, semantic data types, date fields, missingness, duplicates, memory, descriptive statistics, and categorical distributions.
- [x] **Stage 2 — Data Quality checks.** Practised key uniqueness, nullability, foreign-key checks, domain rules, and selected temporal/derived-field validations.
- [x] **Stage 2 — Correct synthetic generator defects.** Fixed `generate_returns.py` so returned products belong to the relevant order, and `generate_inventory.py` so stock does not exceed maximum capacity. Regenerated the affected files and reran the checks.
- [x] **Stage 2 — Preserve source anomalies.** The 23 delivery chronology anomalies were retained as source-data anomalies rather than silently edited.
- [x] **Stage 3 — Build `sales_df`.** Joined orders, items, products, category translation, and customers. Confirmed the item-level grain and 112,650-row result.
- [x] **Stage 4 — Feature engineering.** Created purchase date, year, month, month name, quarter, and `revenue`.
- [x] **Stage 5 — Monthly GroupBy.** Aggregated revenue by year and month and reconciled the aggregate total to the transaction-level total.
- [x] **Stage 6 — Monthly pivot.** Reshaped monthly revenue with years as rows and months as columns; practised chronological month ordering.
- [x] **Stage 7 — Category/year aggregation and pivot.** Created category/year revenue and a category-by-year pivot.
- [x] **Stage 8 — Missing category diagnosis.** Distinguished missing original categories from unavailable English translations and calculated revenue by category status.

### Current checkpoint — Stage 9: Revenue normalization

- [x] Create `category_revenue` by grouping revenue by English product category and purchase year.
- [x] Create `category_revenue_pivot` with categories as rows and years as columns.
- [x] Start `category_revenue_pivot_norm`, normalizing each year independently.
- [x] Check the difference between classified-category revenue and total sales revenue.
- [x] Create/inspect `category_status` and aggregate revenue by status.
- [x] Validate the classified-category percentage report for every year.
- [x] Create a reporting category that labels missing English categories as `Unclassified` without overwriting the original category fields.
- [x] Build the all-revenue category/year pivot, including `Unclassified`.
- [ ] Normalize that pivot against **total yearly revenue**, not classified-category revenue.
- [ ] Reconcile the `Unclassified` row with the missing-English-category revenue.
- [ ] Complete Stage 9 and record the key findings.

### Future stages

- [ ] **Stage 10 — Pivot Table practice lab.** Understand `groupby()`, `pivot()`, and `pivot_table()`; dimensions; aggregation functions; multiple values; missing combinations; `fill_value`; and totals with `margins`.
- [ ] **Stage 11 — MultiIndex and reshaping.** Practise MultiIndex selection, `reset_index()`, `set_index()`, `stack()`, `unstack()`, and `melt()`; convert long data to wide and back.
- [ ] **Stage 12 — Advanced GroupBy.** Practise `.agg()`, named aggregation, `size()`, `count()`, `nunique()`, `transform()`, `filter()`, sorting, and ranking.
- [ ] **Stage 13 — Retail analysis.** Answer a small set of business questions with the existing `sales_df` and supporting tables only where necessary.
- [ ] **Stage 14 — Analytical validation.** Reconcile details and aggregates, test percentages and denominators, check missingness and grain, and add reproducible assertions.
- [ ] **Stage 15 — Project completion.** Finalize notebooks, README, assumptions, and selected analytical outputs.

---

## 5. Current findings and known caveats

### Revenue reconciliation

The total order-item value, using `price + freight_value`, is:

**15,843,553.24**

Because the calculations use floating-point numbers, tiny differences such as `15,843,553.240000002` versus `15,843,553.24` can occur. Use `numpy.isclose()` or `numpy.allclose()` for numerical reconciliation rather than relying on exact `==` comparisons for floating-point totals.

### Missing English product categories

The current diagnostic found 1,627 order-item rows without an English category:

| Original Portuguese category | Rows | Interpretation |
|---|---:|---|
| Missing (`NaN`) | 1,603 | Original product category is missing |
| `portateis_cozinha_e_preparadores_de_alimentos` | 15 | Original category exists, but English translation is unavailable |
| `pc_gamer` | 9 | Original category exists, but English translation is unavailable |
| **Total** | **1,627** | **English category unavailable** |

The revenue aggregation by `category_status` is:

| Category status | Revenue | Share of total revenue |
|---|---:|---:|
| `Classified` | 15,629,890.34 | 98.6514% |
| `Source category missing` | 207,705.09 | 1.3110% |
| `Translation unavailable` | 5,957.81 | 0.0376% |
| **Total** | **15,843,553.24** | **100.0000%** |

These values reconcile to the complete sales total. The row counts above are order-item rows, not distinct products.

**Important reporting distinction:**

- A report normalized over classified categories answers: “What is each category's share of classified revenue?”
- A report normalized over all sales answers: “What is each category's share of total sales value?”

Both are valid questions, but they have different denominators. The all-sales report must retain an explicit `Unclassified` row so its yearly percentages account for 100% of total sales.

`category_status` should retain the reason for missing classification. The reporting label `Unclassified` is a presentation convenience and must not overwrite the original Portuguese or English category columns.

### Data Quality notes

- Complete duplicate rows were not found in the initial profiling.
- Natural/business-key checks for `orders.order_id`, `(order_id, order_item_id)` in `order_items`, and `(store_id, month)` in `monthly_targets` passed after correcting the validation method.
- The initial synthetic inventory generator could produce `stock_quantity > max_capacity`; the generator was corrected and the data regenerated.
- The initial returns generator could assign a product that was not part of the returned order; the generator was corrected and the data regenerated.
- The 23 delivery chronology anomalies were intentionally retained as source anomalies.
- Do not treat a proposed business policy as a data-quality rule unless that policy is explicitly defined.

---

## 6. Standard Operating Procedure (SOP)

Use this workflow for every new exercise and notebook section.

### A. Before starting

1. Confirm the current stage in the progress tracker.
2. Run the notebook from the top, or confirm that the required DataFrames are loaded and current.
3. Check the relevant DataFrame shape and column names before writing transformations.
4. Read only the short concept explanation needed for the current task. Do not turn each stage into a large reading assignment.

### B. While implementing

1. Work on one transformation at a time.
2. Prefer intermediate DataFrames with meaningful names over one long chained expression while learning.
3. Do not overwrite source columns merely to make a report look cleaner. Create separate presentation or derived columns.
4. Before each merge, identify the join keys and expected cardinality. Record row counts before and after the merge.
5. Be explicit about the grain: one row per order, order item, product, store/month, or other entity.
6. For aggregations, state the grouping dimensions, measure, aggregation function, and intended denominator.
7. Do not fill missing values with zero automatically. Decide whether the missing value means “no observations,” “unknown,” or “not classified.”

### C. After each transformation

Run the relevant checks:

- Shape and expected row count.
- Expected grain and duplicate business keys.
- Null counts in important output columns.
- Minimum/maximum or descriptive statistics where meaningful.
- Reconciliation of totals before and after aggregation.
- Percentage totals and denominator checks for normalized reports.
- Inspection of a few rows from the beginning and end of the result.

Use `numpy.isclose()` / `numpy.allclose()` for floating-point comparisons.

### D. Record and save progress

For each completed milestone, record:

- What question the exercise answers.
- The input DataFrames and their grain.
- The operation used (`merge`, `groupby`, `pivot_table`, etc.).
- The expected and actual output shape.
- The validation performed and its result.
- Any data caveat or assumption.

Then:

1. Save the notebook.
2. Update the corresponding checkbox in this README.
3. Save or export only outputs that are useful and reproducible.
4. Commit the completed milestone to Git with a descriptive commit message.

Do not mark an item complete merely because the code ran. Mark it complete after the result has been inspected and the acceptance checks have passed.

---

## 7. Detailed next assignment: finish Stage 9

The next work starts from the existing `sales_df`, `category_revenue`, `category_revenue_pivot`, and `category_status` objects. Do not rebuild the earlier stages unless validation reveals a problem.

### Part A — Validate the classified-category report

The existing `category_revenue_pivot` contains revenue for categories with an English translation. The normalized version should divide each yearly category value by the total classified-category revenue for that year.

Acceptance checks:

- Each year/column totals approximately 100%.
- No category/year values have been silently lost beyond the known missing-category issue.
- The denominator is clearly described as classified-category revenue.

**Implementation caution:** normalize the original revenue pivot, not the normalized DataFrame itself. The intended structure is conceptually:

`normalized classified revenue = category revenue / classified revenue total for that year × 100`.

### Part B — Create the all-sales reporting category

Create a new column, such as `reporting_category`, using the English category where available and the label `Unclassified` where it is missing.

Keep these columns intact:

- `product_category_name` — original category.
- `product_category_name_english` — translated category.
- `category_status` — reason for classification status.
- `reporting_category` — presentation label used for the all-sales report.

### Part C — Build and normalize the all-sales pivot

Build a category-by-year revenue table that includes `Unclassified`.

For each year, divide category revenue by the total yearly revenue calculated directly from `sales_df`. Do not use the classified-category totals as the denominator for this report.

Acceptance checks:

- `Unclassified` appears as a row.
- The `Unclassified` revenue for each year matches the revenue from rows with a missing English category for that year.
- Column totals in the normalized all-sales pivot are approximately 100%.
- The raw pivot's yearly sums reconcile to yearly totals from `sales_df` using a floating-point tolerance.
- The original category fields remain unchanged.

### Part D — Compare and explain both reports

Be able to explain, in your own words:

1. Why the classified-only report totals to 100% even though some revenue is unclassified.
2. Why the all-sales report needs an `Unclassified` row.
3. Why the two reports have different percentages for the same category.
4. Why an unavailable translation and a missing original category should be tracked separately, even if both appear as `Unclassified` in the presentation table.

Once these checks pass, mark Stage 9 complete and move to Stage 10.

---

## 8. Remaining practical curriculum

The remaining topics should be taught with short explanations and exercises, not long reading blocks.

### Stage 10 — Pivot Table practice lab

Practise one change at a time using small examples first, then `sales_df`.

- Compare `groupby()` + aggregation, `pivot()`, and `pivot_table()`.
- Identify the roles of `index`, `columns`, `values`, and `aggfunc`.
- Change aggregation functions: `sum`, `mean`, `count`, `size`, `min`, `max`, and `median`.
- Group by more than one dimension.
- Aggregate multiple measures.
- Observe what happens when combinations are absent or values are missing.
- Practise `fill_value` and `margins`; understand what the totals represent.
- Control category ordering.

**Completion criterion:** given a business question and a DataFrame grain, choose the correct dimensions and aggregation, create the pivot, and explain the result.

### Stage 11 — MultiIndex and reshaping

Practise:

- Recognizing row and column MultiIndexes.
- Selecting a particular year, category, or metric from a MultiIndex result.
- `reset_index()` and `set_index()`.
- `stack()` and `unstack()`.
- `melt()` to convert wide data to long form.
- Moving between long and wide shapes without losing values.

**Completion criterion:** reshape an aggregated report in both directions and validate that its values are preserved.

### Stage 12 — Advanced GroupBy

Practise:

- Multiple aggregations with `.agg()`.
- Named aggregation.
- `size()` versus `count()` versus `nunique()`.
- `transform()` and how its output differs from `agg()`.
- Group filtering.
- Ranking and sorting within groups.

**Completion criterion:** build a category/year report containing more than one meaningful metric and explain the grain of the result.

### Stage 13 — Retail analysis

Use the existing dataset to answer a limited set of questions:

1. How does item revenue change month by month?
2. Which product categories contribute most to sales value?
3. How does the category mix change by year?
4. Which categories have the highest average item value?
5. How many orders and order items are associated with each category?

Use only joins that are supported by the actual schema. Remember that 2016 and 2018 cover partial calendar years in the orders dataset; raw annual totals are not directly comparable as full-year performance measures.

**Completion criterion:** produce a small, documented set of analytical tables, each with a clear business question and metric definition.

### Stage 14 — Final analytical validation

- Reconcile detailed and aggregated revenue.
- Validate group totals and percentage denominators.
- Check missing-category treatment.
- Validate output grain and business keys.
- Add simple repeatable assertions for critical expectations.
- Ensure the notebooks can be rerun in order.

### Stage 15 — Project completion

Prepare:

- A concise profiling notebook.
- A Data Quality notebook.
- The sales analytical dataset notebook.
- A Pandas aggregation/pivot practice notebook or section.
- A retail reporting notebook.
- This README updated with final results and assumptions.

CSV/Parquet exports are optional. The project is complete when the transformations are reproducible, the key totals reconcile, the reports have clear definitions, and the notebooks are documented.

---

## 9. Suggested repository structure

Adapt this to the repository's existing layout; do not rename or move working files solely to match this example.

```text
.
├── README.md
├── data/
│   ├── raw/                 # source data; normally excluded from Git
│   └── generated/           # synthetic outputs; normally excluded from Git
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_quality.ipynb
│   ├── 03_sales_analytical_dataset.ipynb
│   └── 04_retail_analytics.ipynb
├── scripts/
│   └── generators/
│       ├── generate_returns.py
│       └── generate_inventory.py
└── reports/                 # selected reproducible outputs, if needed
```

Keep raw input data unchanged. Fix generator logic or transformation logic rather than manually patching generated CSV files. Where synthetic data is regenerated, record the generator version and random seed if the generator supports one.

---

## 10. Working rules for future study sessions

- Continue from the latest checked item in this README; do not repeat completed stages.
- Keep reading to a minimum. Explain the concept briefly, then move to practice.
- Give one assignment at a time. Wait for the implementation/results before introducing the next assignment.
- Do not provide a complete solution or copy-paste code unless explicitly requested. Hints should come before full solutions.
- Explain why a transformation is appropriate, not just which syntax to use.
- Pay special attention to grain, join cardinality, missing values, aggregation semantics, and numerical validation.
- Do not add infrastructure or extra project scope without a clear learning or business reason.

### Resume prompt for a new assistant/session

> Continue the Pandas Retail Analytics and Data Quality Lab using this README as the project source of truth. Do not repeat completed work. The current checkpoint is Stage 9, revenue normalization. The missing-category diagnosis is complete: 1,603 order-item rows have no original category, 15 rows have `portateis_cozinha_e_preparadores_de_alimentos` without an English translation, and 9 rows have `pc_gamer` without an English translation. Revenue by status is: Classified = 15,629,890.34; Source category missing = 207,705.09; Translation unavailable = 5,957.81. Total item value is 15,843,553.24. The next task is to finish the classified-only percentage validation and build the second category/year report including an `Unclassified` row, normalized against total yearly sales revenue. Keep reading minimal, teach through practical exercises, give one assignment at a time, and do not give the full solution unless requested.

---

## 11. Definition of done

The project is complete when:

- [ ] The progress tracker has no outstanding required stages.
- [ ] The sales analytical dataset has a documented and validated grain.
- [ ] The main Data Quality findings and generator corrections are documented.
- [ ] The classified and all-sales category reports have explicit denominators.
- [ ] The all-sales report accounts for unclassified revenue.
- [ ] Pivot, MultiIndex, reshaping, and advanced GroupBy exercises have been completed and understood.
- [ ] The key revenue totals reconcile within a numerical tolerance.
- [ ] The notebooks run in order without relying on hidden/stale kernel state.
- [ ] The README explains how to reproduce the work and what assumptions were made.

