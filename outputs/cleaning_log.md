# Data Cleaning Log — Part 1 Business Data Cleaning

**Project:** Retail Order Data Cleaning & Validation  
**Analyst:** Chetan Anil Bhadage (BITSOM BA 2511484)  
**Dataset:** raw_orders.xlsx (932 rows × 21 columns)  
**Cleaned Output:** cleaned_orders.xlsx (912 rows × 29 columns)

---

## 1. Issues Found in Raw Data

### 1.1 Text Field Issues
- **Segment:** 16 unique variants found (e.g., `Small  Business`, `SMALL BUSINESS`, `  Consumer `, `consumer`)
- **Region:** 16 variants including `  North `, `NORTH`, `north`, `West `, `EAST`
- **Category:** 13 variants including `OFFICE SUPPLIES`, `Office  Supplies`, `  Furniture `
- **Sub-Category:** 23 variants including `machines`, `COPIERS`, `  Accessories `
- **Ship Mode:** 12 variants including `STANDARD CLASS`, `Standard  Class`, `  First Class `
- **Payment Status:** 8 variants including `Paid `, `PENDING`, `  Pending `, `failed`
- **Order Status:** 10 variants including `Completed `, `  Cancelled `, `COMPLETED`, `cancelled`

### 1.2 Missing Values
| Column       | Missing Count | Action |
|-------------|--------------|--------|
| region      | 26           | Filled with `Unknown` |
| ship_mode   | 22           | Filled with `Unknown` |
| discount    | 18           | Treated as `0` (all other sales fields valid) |

### 1.3 Date Format Issues
- **Mixed date formats detected across both `order_date` and `ship_date`:**
  - `21 Jul 2024` (DD Mon YYYY)
  - `08/31/2024` (MM/DD/YYYY)
  - `28-11-2024` (DD-MM-YYYY)
  - `2024-05-24` (YYYY-MM-DD)
  - `05 Sep 2024` (DD Mon YYYY)
  - `28-05-2024` (DD-MM-YYYY)
- Ship dates earlier than order dates were found (negative `shipping_delay_days`)

### 1.4 Duplicate Records
- **Exact duplicate rows:** 20 rows (all columns identical)
- **Duplicate order_id with differing data:** 63 rows involving the same `order_id` but different field values

### 1.5 Discount Issues
- **Negative discount values:** Multiple rows (e.g., -0.19, -0.23) — logically invalid
- **Discount > 100%:** Values formatted as `70%`, `85%` which convert to 0.70 and 0.85 (valid); however some decimal values exceeded 1.0
- **Percentage-formatted strings:** Found `70%`, `85%` — converted to decimal

---

## 2. Cleaning Actions Performed

### 2.1 Text Field Standardisation
- Applied `strip()` to remove leading/trailing whitespace from all text fields
- Collapsed multiple internal spaces to single space using regex `\s+`
- Normalised `segment`, `region`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` via uppercase mapping to a canonical value set
- Applied title-case cleaning to `customer_name`, `state`, `city`, `product_name`

### 2.2 Date Standardisation
- Implemented a flexible multi-format date parser supporting 7+ date formats
- All dates normalised to `YYYY-MM-DD` string format for consistency
- `shipping_delay_days` column created as: `ship_date − order_date` (in days)
- Records with negative delay flagged as `Invalid`

### 2.3 Duplicate Handling
- **Exact duplicates:** 20 rows removed; kept first occurrence
- **Conflicting order_id duplicates:** Retained all rows, added `duplicate_order_id` marker in `data_quality_flag`

### 2.4 Discount Cleaning
- `cleaned_discount` column created
- Percentage strings (e.g. `70%`) converted to decimal (0.70)
- Missing discounts filled with `0` after validating all other sales columns are non-null
- Negative discount values and values > 1.0 retained but flagged as `Invalid`

### 2.5 Calculated Columns Added
| Column | Formula |
|--------|---------|
| `cleaned_discount` | Discount standardised to decimal |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` |
| `shipping_delay_days` | `ship_date − order_date` in days |
| `order_month` | Month number from `order_date` |
| `order_year` | Year from `order_date` |
| `data_quality_flag` | Clean / Warning / Invalid |

---

## 3. Business Rules Applied

| Rule | Action |
|------|--------|
| Missing `region` | Filled with `Unknown`, flagged as Warning |
| Missing `ship_mode` | Filled with `Unknown`, flagged as Warning |
| Missing `discount` | Treated as `0` if all other sales fields valid |
| Negative discount | Flagged as Invalid |
| Discount > 1.0 (100%) | Flagged as Invalid |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Separately summarised in pivot (Problem Orders sheet) |
| Ship date before order date | Flagged as Invalid |
| Duplicate order_id (conflicting) | Retained, flagged as Warning |
| Exact duplicate rows | Removed |

---

## 4. Data Quality Flag Summary (Post-Cleaning)

| Flag | Count | Meaning |
|------|-------|---------|
| Clean | 812 | No issues detected |
| Warning | 64 | Non-critical issues (missing region, ship mode, or duplicate order_id) |
| Invalid | 36 | Critical issues (negative discount, ship before order, missing date) |

---

## 5. Records Removed
- **20 exact duplicate rows removed**
- All other records retained (including flagged ones) for auditability

## 6. Records Flagged
- **Warning (64):** Missing region or ship_mode filled with Unknown; duplicate order_ids
- **Invalid (36):** Negative discounts, ship date before order date, date parse failures

---

## 7. Assumptions Made
1. When `discount` is missing and all other numeric fields are populated, it is assumed to be `0`
2. Percentage-formatted discounts like `70%` were converted to `0.70` — treated as valid
3. For records with duplicate `order_id` but different field values, no record was deleted; all were retained and flagged to allow human review
4. Sales and profit figures in the raw data are treated as reference; `calculated_sales` and `calculated_profit` are the audit-derived versions
5. `order_date` ambiguity (e.g., `06/08/2024` could be June 8 or August 6 in DD/MM format) — resolved using format-specific parsers in priority order; `MM/DD/YYYY` was tried before `DD/MM/YYYY` to match the majority pattern

---

## 8. Limitations
- A small number of dates may have been parsed incorrectly due to ambiguous formats (e.g., `05/08/2024` is ambiguous between May 8 and August 5)
- The `calculated_sales` column may differ from the raw `sales` column due to original system rounding
- Conflicting duplicate order_ids were not resolved automatically — a domain expert should review them
- No product-level price validation was performed against a product master list

---

*End of Cleaning Log*
