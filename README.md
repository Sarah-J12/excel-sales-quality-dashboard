# Retail Sales Quality Audit & Interactive Excel Dashboard

![Dashboard preview](images/dashboard.png)

## Project overview

An end-to-end **Excel data analyst portfolio project** covering raw-data auditing, cleaning, validation, PivotTables, and an interactive management dashboard. The workbook presents *net recorded transaction amounts* in SAR (including a negative refund) from a **synthetic training dataset**.

**Business question:** How can a team turn an imperfect sales export into a reliable, reviewable report without guessing missing source information?

## Key results

| Metric | Result |
|---|---:|
| Records in the original export | 60 |
| Retained records after removing 1 exact duplicate | **59** |
| Total recorded amount after cleaning | **SAR 10,678.73** |
| Average recorded amount (58 nonblank numeric amounts) | **SAR 184.12** |
| Unclassified transactions | **2 records / SAR 224.00** |
| IDs requiring source verification | **11 distinct Sale_IDs / 12 retained rows** |

### Insights

1. **Bills is the largest confirmed category** at **SAR 1,754.81**, followed by **Dining** at **SAR 1,600.48**. The two transactions without a verified category are displayed separately, not assigned to either category.
2. **Cleaning changed the *calculated* total, not actual business activity**: converting three text amounts to numeric values added SAR 1,443.65 to the calculation, while removal of one exact duplicate subtracted SAR 195.58, resulting in a **net increase of SAR 1,248.07** over the raw numeric-only sum of SAR 9,430.66.
3. **Open quality issues remain material**: 11 distinct IDs (12 retained rows) still need source verification. The dashboard reports these limitations rather than silently imputing values.

## How to explore the dashboard

1. Open [`Sales_Dashboard_Project.xlsx`](Sales_Dashboard_Project.xlsx) in Microsoft Excel.
2. Select the **Dashboard** worksheet.
3. Change **City** using the dropdown in **N10**, and **Payment Method** using the dropdown in **Q10**.
4. Choose `All` in both dropdowns to restore the complete dataset.
5. The KPI cards and chart update to match the selected records. `(blank)` in the payment dropdown means the source payment method is missing.

**Edge-case check:** City `Riyadh` + Payment Method `(blank)` should show **0 records** and `—` for the average. `All` + `(blank)` should show **1 record / SAR 119.00**.

The report chart includes **Unclassified** (SAR 224.00) so every retained record contributes to the appropriate overall KPI. The underlying two source Category cells remain **blank**.

## Workbook structure

| Sheet | Purpose |
|---|---|
| `Dashboard` | KPI cards, category chart, interactive dropdown filters |
| `Raw_Sales` | Preserved original training export |
| `Sales_Clean` | Retained and standardized source records |
| `Cleaning_Log` | Traceable changes, evidence, and pending items |
| `Quality_Checks` | Before/after checks and analyst conclusions |
| `Reference` | Approved categories, payment methods, and cities |
| `Duplicate_Check` | Audit checks for repeated records and inconsistencies |
| `Pivot_Data` | Refreshed PivotTable summaries |
| `Dashboard_Calc` | Formula-based reporting model that includes missing categories |
| `Start_Here` | Original exercise brief and quality rules |

Helper sheets (`Reference`, `Duplicate_Check`, `Pivot_Data`, `Dashboard_Calc`, `Start_Here`) may be hidden for a cleaner presentation, but **should not be deleted** because they document methodology or support calculations.

## Techniques used

- Excel data cleaning and validation: `TRIM`, `PROPER`, `EXACT`, `COUNTIF(S)`, `COUNTBLANK`, `ISNUMBER`, and text-to-number conversion
- Duplicate diagnosis and careful removal; non-identical repeated IDs are retained pending verification
- Formula-driven report: `SUMIFS`, `COUNTIFS`, `SUMPRODUCT`, `IF`, `AND`, and `OR`
- PivotTables, category chart, dropdown-driven interactive reporting
- Reconciliation, documented assumptions, and reviewable quality controls

## Files

```text
Sales_Dashboard_Project.xlsx    Excel workbook with full audit history and dashboard
README.md                       Portfolio overview and reproducible instructions
images/dashboard.png            Dashboard preview
data/raw_sales.csv              Readable source-data export
data/sales_clean.csv            Readable cleaned-data export
docs/DATA_QUALITY.md            Methodology, exceptions, and reconciliation
```

## Important data caveats

- The dataset is **synthetic** and does not represent a real organization's sales.
- `S0036` and `S0052` remain without Category. `Unclassified` is a **report label only**.
- `S0047` has a missing amount, so the average excludes one of the 59 rows.
- One exact `S0010` duplicate was removed; **both** distinct `S0041` records remain.
- Ambiguous dates, a missing payment method, mismatched descriptions/categories, and a negative refund remain documented for review.
- The category chart shows recorded **net** amounts, with the negative refund preserved.

See [`docs/DATA_QUALITY.md`](docs/DATA_QUALITY.md) and the workbook's `Cleaning_Log` / `Quality_Checks` sheets for details.

---

*Built as a practical entry-level Data Analyst portfolio project using Excel.*
