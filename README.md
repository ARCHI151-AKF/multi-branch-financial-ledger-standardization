# 🏦 Multi-Branch Financial Ledger Standardization Pipeline

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

An automated **Python & Pandas** data engineering and financial auditing pipeline designed to transform messy, multi-branch transactional ledgers into clean, audit-ready financial reports normalized to a single base currency (**INR**).

---

## 📌 Business Problem

When enterprises consolidate financial transaction data from distributed regional offices (e.g., Delhi, Mumbai, Jaipur), raw ledgers typically suffer from inconsistencies that distort financial statements:

- **⚠️ Double-Counting Revenue:** Duplicate invoice records artificially inflate top-line sales.
- **🔤 Inconsistent Bookkeeping:** Text casing discrepancies (e.g., `"delhi"` vs. `"Delhi"`, `"JAIPUR"` vs. `"Jaipur"`) fragment regional performance tracking.
- **🌍 Mixed Currencies:** Cross-border transactions recorded in `USD` alongside domestic `INR` entries prevent direct aggregation without FX adjustments.
- **🚫 Broken Mathematical Records:** Embedded currency symbols (e.g., `₹4500`) force numeric columns into string/object formats, blocking automated calculations, while missing cash values create null-value errors.

---

## 🎯 Project Objective

To build a reproducible, step-by-step automated pipeline that:
1. **Audits** raw transactional data while preserving the original audit trail.
2. **Eliminates** duplicate records to prevent revenue overstatement.
3. **Standardizes** regional naming conventions and strips non-numeric formatting.
4. **Resolves** missing values conservatively (`0.0`) to avoid artificial revenue inflation.
5. **Converts** foreign currency (`USD`) transactions into base reporting currency (`INR`) for unified financial reporting.

---

## 🗂️ Dataset Schema (Business Ledger)

| Column | Accounting Equivalent | Description |
| :--- | :--- | :--- |
| `Transaction_ID` | Invoice Number | Unique audit reference ID used to trace entries and detect duplicates |
| `Date` | Posting Date | Calendar date when the transaction was recorded |
| `Branch` | Profit / Cost Center | Regional office (`Delhi`, `Mumbai`, `Jaipur`) |
| `Type` | Transaction Category | `Sale` (Credit/Revenue) or `Refund` (Debit/Contra-Revenue) |
| `Amount` | Monetary Value | Raw transaction value (may contain symbols or nulls) |
| `Currency` | Denomination | Currency unit (`INR` or `USD`) |
| `Status` | Settlement Phase | `Settled` (Cleared Cash), `Pending` (Accounts Receivable), or `Cancelled` (Void) |

---

## ⚙️ ETL Pipeline Workflow

### 1️⃣ Ingestion & Quality Audit
- Loaded the raw ledger (`12 rows × 7 columns`) into a Pandas DataFrame.
- Inspected data types (`df.info()`) and identified intentional data integrity defects (`T002` duplicate, `T003`/`T008` casing, `T004` null amount, `T007` USD entry, `T008` `₹` symbol, and `Pending`/`Cancelled` statuses).

### 2️⃣ Data Cleaning & Standardization
- **Audit Trail Protection:** Created a working copy (`df_clean`) to leave raw data untouched.
- **Deduplication:** Removed **1** exact duplicate invoice (`T002`), reducing the dataset to **11** unique transactions.
- **Text Normalization:** Applied `.str.strip().str.title()` to standardize branches into `['Delhi', 'Mumbai', 'Jaipur']`.
- **Numeric Type Casting:** Stripped `₹` symbols and coerced `Amount` to `float64`.
- **Conservative Null Handling:** Imputed missing `Amount` (`T004`) with `0.0` per conservative accounting principles.
- **FX Normalization:** Applied an exchange rate of `1 USD = 83.0 INR` to convert `T007` (`$1,000` → `₹83,000.0`) into the new `Amount_INR` column.

---

## 📊 Before vs. After Snapshot

| Metric | Raw Ledger | Standardized Ledger |
| :--- | :---: | :---: |
| **Total Records** | 12 | **11** (1 duplicate removed) |
| **Unique Branch Labels** | 5 (`Delhi`, `delhi`, `Mumbai`, `Jaipur`, `JAIPUR`) | **3** (`Delhi`, `Mumbai`, `Jaipur`) |
| **Missing Values (`Amount`)** | 1 (`T004`) | **0** |
| **`Amount` Data Type** | `object` (text) | **`float64`** (numeric) |
| **Reporting Currency** | Mixed (`INR` & `USD`) | **Unified (`Amount_INR`)** |

---

## 🧭 Strategic Roadmap (Management Action)

With the ledger cleaned and standardized, the pipeline enables four core corporate finance analyses:

- **📈 Regional Revenue Contribution:** Group `Amount_INR` by `Branch` to allocate marketing budgets and diagnose underperforming centers.
- **🔄 Leakage & Refund Analysis:** Compare `Sales` vs. `Refunds` (Net vs. Gross Revenue) to flag quality or operational issues.
- **⚖️ Cash Flow & Liquidity Audit:** Segment `Settled`, `Pending` (Accounts Receivable), and `Cancelled` entries so treasury plans budgets strictly on cleared cash.
- **🌍 FX Risk Exposure:** Isolate `USD`-denominated transactions to assess international revenue dependency and evaluate hedging strategies.

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/multi-branch-financial-ledger-standardization.git
