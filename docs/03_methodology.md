# Methodology

## Indian Fashion Retail Customer Intelligence Dashboard

This document records the data preparation methodology applied to the source dataset, providing a
transparent, auditable account of every transformation performed prior to analysis and dashboard
development. It is intended to demonstrate a reproducible, professional data-cleaning workflow
suitable for corporate/production data analytics standards.

---

## 1. Data Quality Audit (Phase 2)

Before any transformation was performed, the raw dataset (`data/raw/customer_shopping_behavior.csv`,
10,000 rows × 26 columns, covering transactions from **January 1, 2023 to December 31, 2024**) was
profiled column-by-column in Excel to establish a factual baseline. The audit covered:

- Data type per column
- Missing-value count and percentage
- Distinct-value count
- Minimum/maximum values for numeric and date fields
- Structural anomaly checks (duplicate transaction identifiers, out-of-range values)

**Key findings from the audit:**

| Column | Missing Count | Root Cause |
|---|---|---|
| `Online Store` | 2,249 | Blank for all **offline/in-store** transactions — no online platform applies |
| `Delivery Speed` | 2,249 | Blank for all **offline/in-store** transactions — no delivery leg applies |
| `Size` | 1,035 | Blank exclusively for the **Accessories** category (bags, jewelry, etc. do not use clothing/footwear sizing) |
| `Festival/Sale` | 6,788 | Blank represents a **standard (non-promotional) day**, not missing information |
| All other columns | 0 | No missing values detected |

**Anomaly checks (all passed with zero exceptions):**
- Duplicate `Transaction ID` values: **0**
- Records with `Purchase Amount (₹) ≤ 0`: **0**
- Records with `Age` outside a plausible 10–90 range: **0**
- Records with `Purchase Date` outside the Jan 2023–Dec 2024 window: **0**

**Conclusion:** the dataset contains no true data-quality defects. Every "missing" value observed
is a structural artifact of business logic (e.g., an in-store purchase legitimately has no online
platform or delivery time), not an error requiring imputation or removal. This distinction directly
shaped the cleaning strategy in Phase 3: rather than deleting rows or applying statistical
imputation, each blank was replaced with an explicit, semantically correct label.

---

## 2. Data Cleaning (Phase 3)

Cleaning was performed entirely in **Power Query** (Excel), which preserves a step-by-step,
reversible transformation log — providing full auditability. The complete Applied Steps sequence,
in execution order, is documented below.

### 2.1 Data Type Enforcement

Explicit data types were assigned to every column to remove ambiguity and ensure correct downstream
aggregation and sorting behavior:

| Field Group | Columns | Assigned Type |
|---|---|---|
| Date | `Purchase Date` | Date |
| Numeric (count/measure) | `Age`, `Quantity`, `Purchase Amount (₹)`, `Discount (%)`, `Shipping Charge (₹)`, `Delivery Time (Days)`, `Review Rating`, `Previous Purchases` | Whole Number / Decimal Number |
| Categorical/Identifier | Remaining 17 columns | Text |

### 2.2 Structural Null Handling

Four columns contained blanks that were determined, via the Phase 2 audit, to represent a valid
business state rather than missing data. Each was resolved with an explicit label rather than
deletion or statistical imputation, preserving all 10,000 records:

| Column | Rows Affected | Replacement Value | Justification |
|---|---|---|---|
| `Online Store` | 2,249 | `In-Store` | Purchase made offline; no e-commerce platform applies |
| `Delivery Speed` | 2,249 | `In-Store` | Purchase made offline; no shipping/delivery leg applies |
| `Size` | 1,035 | `Not Applicable` | Item is an accessory; clothing/footwear sizing does not apply |
| `Festival/Sale` | 6,788 | `Standard Day` | No promotional event was active on this transaction date |

### 2.3 Text Normalization

All categorical/text columns were passed through `Trim` (removes leading/trailing whitespace) and
`Clean` (removes non-printable characters) as a standard defensive measure. No visible changes
resulted, confirming the source data was already consistently formatted — this step is retained in
the pipeline as a safeguard against future data refreshes that may not be as clean.

### 2.4 Integrity Checks (Re-verification)

Two checks already established in Phase 2 were re-applied at the Power Query layer as a
belt-and-braces control:

| Check | Result | Rows Removed |
|---|---|---|
| Duplicate `Transaction ID` removal | 0 duplicates found | 0 |
| Filter to valid range (Jan 1, 2023 – Dec 31, 2024) | All records already in range | 0 |

**Row count reconciliation:** 10,000 rows in → 10,000 rows out. No data loss occurred at any stage
of the cleaning pipeline.

### 2.5 Categorical Value Verification

The following fields were confirmed (not modified) to contain only clean, correctly spelled,
consistently cased category values, with no free-text errors:

`Gender`, `Online/Offline`, `Subscription Status`, `Return Status`, `Payment Method`, `Category`,
and the two newly-labeled fields `Online Store` and `Delivery Speed` (post Section 2.2).

### 2.6 Output

The cleaned dataset was loaded into a new Excel table, `tbl_CleanData` (sheet: `Clean_Data`), and
exported to `data/processed/clean_customer_shopping_data.csv` for use in subsequent phases
(feature engineering, exploratory analysis, and Power BI modeling).

---

## 3. Reproducibility

- All transformation logic exists as visible, named steps inside the Power Query **Applied Steps**
  pane within `excel/customer_shopping_trends_EDA.xlsx` (query: `Clean_Data_Query`).
- A screenshot of the full Applied Steps sequence is retained at
  `images/power_query_applied_steps.png` as visual evidence of the transformation order.
- No transformation in this phase is destructive to the source file — `data/raw/` remains the
  untouched original at all times.

---

## 4. Summary

| Metric | Value |
|---|---|
| Rows before cleaning | 10,000 |
| Rows after cleaning | 10,000 |
| Rows removed | 0 |
| Columns with structural nulls resolved | 4 |
| Data quality defects found requiring correction | 0 |
| Cleaning approach | Non-destructive, explicit-label imputation (no statistical imputation, no row deletion) |

*Next phase: Feature Engineering (RFM scoring, Age Brackets, Delivery Buckets, Festival flags) —
documented in `docs/03_methodology.md` §5 upon completion.*