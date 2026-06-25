# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student Name:** Chetan Anil Bhadage  
**Student ID:** BITSOM_BA_2511484  
**Program:** Business Analytics with Generative & Agentic AI — BITS School of Management

---

## Problem Summary

A retail company exports order-level sales data from multiple internal systems. The raw dataset contains 932 rows and 21 columns representing individual orders across regions, categories, and customer segments. The data contains numerous quality issues including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, and calculation mismatches.

The objective is to produce a clean, validated, analysis-ready dataset alongside comprehensive summary reports for business review.

---

## Dataset Description

| Attribute | Detail |
|-----------|--------|
| File | `data/raw_orders.xlsx` |
| Rows | 932 |
| Columns | 21 |
| Coverage | Orders across North, South, East, West regions |
| Time Period | 2024–2025 |
| Key Fields | order_id, order/ship dates, customer info, product info, sales, cost, profit, discount, payment & order status |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Python 3 (pandas) | Data loading, analysis, transformation |
| Python 3 (openpyxl) | Excel file creation and formatting |
| Python 3 (matplotlib) | Screenshot generation |
| Excel (manually verified) | Report validation |

---

## Folder Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← Original dataset (unchanged)
│   └── cleaned_orders.xlsx      ← Cleaned and enriched dataset
├── outputs/
│   ├── data_quality_report.xlsx ← 7-sheet DQ report
│   ├── pivot_summary.xlsx       ← 6-sheet pivot analysis
│   └── cleaning_log.md          ← Detailed cleaning log
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

---

## Cleaning Steps Performed

### Step 1 — Text Field Standardisation
All text columns (`customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`) were cleaned by removing leading/trailing and extra internal spaces, then normalised to a consistent case using a canonical mapping dictionary. Examples: `SMALL BUSINESS` → `Small Business`, `  North ` → `North`, `TECHNOLOGY` → `Technology`.

### Step 2 — Date Parsing & Standardisation
Both `order_date` and `ship_date` contained at least 7 different date formats (e.g., `21 Jul 2024`, `08/31/2024`, `28-11-2024`, `2024-05-24`). A multi-format date parser was implemented and all dates were normalised to `YYYY-MM-DD`. A `shipping_delay_days` column was derived.

### Step 3 — Duplicate Handling
- **20 exact duplicate rows** were identified and removed.
- **63 rows with shared `order_id` but conflicting field values** were retained and flagged in `data_quality_flag` for human review.

### Step 4 — Missing Value Handling
- `region` (26 missing) → filled with `Unknown`
- `ship_mode` (22 missing) → filled with `Unknown`
- `discount` (18 missing) → treated as `0` (all other fields valid)

### Step 5 — Discount Cleaning
A `cleaned_discount` column was created. Percentage-string values (e.g., `70%`) were converted to decimals (`0.70`). Negative discount values and values above `1.0` were flagged as `Invalid`.

### Step 6 — Calculated Column Creation
Seven new columns were added: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, and `data_quality_flag`.

---

## Business Rules Applied

| Rule Area | Action |
|-----------|--------|
| Missing region | Filled as `Unknown`, flagged as Warning |
| Missing ship_mode | Filled as `Unknown`, flagged as Warning |
| Missing discount | Treated as `0` if all other fields are valid |
| Negative discount | Flagged as Invalid |
| Discount > 1.0 | Flagged as Invalid |
| Cancelled orders | Excluded from completed sales pivot summaries |
| Failed payments | Excluded from completed sales pivot summaries |
| Refunded orders | Separately summarised in Problem Orders sheet |
| Ship date before order date | Flagged as Invalid |
| Exact duplicate rows | Removed |
| Conflicting duplicate order_ids | Retained and flagged |

---

## Data Quality Issues Found

| Issue Type | Count | Resolution |
|-----------|-------|-----------|
| Exact duplicate rows | 20 | Removed |
| Order IDs with conflicting duplicates | 63 rows | Flagged (Warning) |
| Missing `region` | 26 | Filled Unknown |
| Missing `ship_mode` | 22 | Filled Unknown |
| Missing `discount` | 18 | Treated as 0 |
| Negative discount | Multiple | Flagged Invalid |
| Ship date before order date | Multiple | Flagged Invalid |
| Mixed date formats | Both columns | Normalised |
| Inconsistent text case/spacing | All text cols | Standardised |

**Final clean dataset:** 912 rows, 29 columns  
**Clean records:** 812 | **Warning records:** 64 | **Invalid records:** 36

---

## Pivot Summary Reports

Six pivot summaries were created in `outputs/pivot_summary.xlsx`:

1. **Sales by Region** — Total sales and profit by region, sorted by sales descending
2. **Sales by Category & Sub-Category** — Revenue breakdown across product hierarchy, sorted by sales
3. **Order Count by Ship Mode** — Volume distribution across all shipping methods
4. **Profit Margin by Customer Segment** — Average margin comparison (Corporate, Consumer, Small Business, Home Office)
5. **Problem Orders by Region** — Refunded, cancelled, and failed orders grouped by region
6. **Monthly Sales Trend** — Chronological monthly view of sales and profit for completed/paid orders

---

## Key Business Insights

- **North and South regions** drive the largest share of completed sales
- **Furniture and Technology** categories contribute the highest revenue; Office Supplies has the highest volume
- **Standard Class** is the most frequently used shipping method
- **Corporate and Consumer segments** yield the highest average profit margins
- A notable number of orders are flagged as Returned or Cancelled — primarily concentrated in specific regions, warranting deeper operational review
- Monthly sales show seasonal variance, with peak periods visible in mid-year and year-end months

---

## Assumptions and Limitations

1. Missing discount assumed to be `0` when all other sales fields are valid
2. For ambiguous date formats (e.g., `05/08/2024`), `MM/DD/YYYY` was prioritised over `DD/MM/YYYY`
3. Conflicting duplicate order_ids were not resolved automatically — human review required
4. `calculated_sales` is the derived audit figure; the raw `sales` column was kept for reference
5. No product master list was available for price-level validation

---

## Screenshots

| File | Contents |
|------|---------|
| `raw_data_preview.png` | First 8 rows of raw dataset showing mixed formats and quality issues |
| `cleaned_data_preview.png` | First 8 rows post-cleaning with new calculated columns and colour-coded flags |
| `pivot_summary_1.png` | Sales by Region (bar chart) and Sales by Category (pie chart) |
| `pivot_summary_2.png` | Monthly Sales Trend (line chart) and Order Count by Ship Mode (bar chart) |

