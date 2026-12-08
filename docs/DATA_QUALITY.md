# Data quality, methodology & outstanding verification

## Provenance and scope

The workbook's original `Raw_Sales` worksheet is preserved. The `Sales_Clean` worksheet retains 59 of the 60 original rows after excluding **one exact duplicate** (Sale_ID `S0010`). Raw and cleaned CSV exports in `/data` are provided for transparent review.

The workbook contains synthetic training data. Findings are descriptive of this particular dataset, not of a real company's performance.

## Reconciliation (SAR)

| Reconciliation item | Amount |
|---|---:|
| Numeric-only sum in the raw export | 9,430.66 |
| Three amounts originally stored as text, included after conversion | +1,443.65 |
| One exact duplicate row removed (`S0010`) | -195.58 |
| **Reconciled cleaned amount** | **10,678.73** |

There are **59 retained records**, **58 numeric nonblank amounts**, and a resulting average of **SAR 184.12**. These are counts of rows and numeric amounts, not counts of distinct Sale_IDs.

## Categories after cleaning

| Report category | Amount (SAR) |
|---|---:|
| Bills | 1,754.81 |
| Dining | 1,600.48 |
| Health | 1,540.77 |
| Groceries | 1,507.35 |
| Shopping | 1,441.06 |
| Transport | 1,383.11 |
| Coffee | 1,227.15 |
| **Unclassified (source Category blank)** | **224.00** |
| **All retained records** | **10,678.73** |

`S0036` (SAR 98.00) and `S0052` (SAR 126.00) **remain blank in `Sales_Clean.Category`**. They are grouped as `Unclassified` **only in `Dashboard_Calc`** for completeness; no inferred category has been written to the underlying source data.

## Confirmed changes

- Removed one exact duplicate `S0010`, retaining the first record.
- Kept both `S0041` records because their other original fields differ.
- Standardized noncanonical category, payment, and city values when source/reference evidence supported the correction.
- Converted three numeric amounts stored as text.
- Left source-ambiguous or missing values unresolved and documented.

## Pending source verification

`Cleaning_Log` records **11 distinct Sale_IDs** marked `Pending Review`, covering **12 retained rows**:

- **Missing category:** `S0036`, `S0052` — no category imputation was applied.
- **Missing amount:** `S0047`.
- **Missing payment method:** `S0048`.
- **Date verification:** `S0031` (ambiguous raw date), `S0043` (invalid raw date).
- **Category/description inconsistency:** `S0021`, `S0006`, `S0012`.
- **Repeated identifier:** `S0041` — two different records under one Sale_ID; both retained.
- **Negative amount:** `S0054` — potentially a refund, retained as recorded pending source confirmation.

The 11 IDs above correspond to 12 rows because `S0041` appears twice. No known unresolved value was silently replaced.

## Validation checks

The `Quality_Checks` sheet contains before/after record counts, missing-field counts, repeat diagnostics, canonical-label checks, date issue checks, amount conversion checks, and reconciled numeric totals.

The `Duplicate_Check` and `Sales_Clean` occurrence formulas handle missing fields when counting exact row repetitions. The date-issue check is deliberately a check of the **two source-identified date strings**, not a comprehensive date parser.

The dashboard's formula-based reporting table includes an **Unclassified** category, and separates (a) retained record count, (b) recorded amount, and (c) numeric-value count used for the average. The `Pivot_Data` PivotTable summaries have been refreshed to include the blank-category amounts.

## Dashboard filter logic

- `All` means no filter is applied in that dimension.
- `(blank)` means a **genuinely missing payment-method cell**, not a newly assigned category.
- Zero matching records yield a zero count/amount, and `—` for average.
- `Riyadh` + `(blank)` -> 0 records / `—` average.
- `All` + `(blank)` -> 1 record / SAR 119.00.
- `All` + `All` -> 59 records / SAR 10,678.73 total / SAR 184.12 average.

**Next action:** Verify all Pending Review records against original source documentation before treating the dataset as production-ready.
