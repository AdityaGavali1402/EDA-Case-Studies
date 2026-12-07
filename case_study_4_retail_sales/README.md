# Retail Sales Analysis

**Domain:** Retail

**Goal:** Understand sales performance over time and across product categories and regions.

## Dataset Shape
- **Raw data:** 935 rows x 9 columns
- **After cleaning:** 900 rows x 10 columns (columns include any new feature columns created during analysis)

## Data Issues Included
| Issue | Where | Count |
|-------|-------|-------|
| Null values | `quantity` | 33 |
| Null values | `discount_pct` | 42 |
| Null values | `region` | 26 |
| Duplicate rows | whole rows | 35 |
| Outliers | `sales_amount` | 15 |

## Methods Used in This Case Study
| Task | Method | Reason |
|------|--------|--------|
| Null values (quantity) | Median fill | whole-number units |
| Null values (discount) | Fill with 0 | missing discount means no discount |
| Null values (region) | Mode fill | most common region |
| Duplicates | drop_duplicates() | view only repeated copies first |
| Outliers | IQR rule, replace with median | orders are real, so rows are kept |

## Analysis Performed
Date conversion, monthly trend line chart, category totals, regional pie chart, payment mode counts, crosstab, average discount, top 5 orders.

## Files
| File | Description |
|------|-------------|
| `EDA_retail_sales.ipynb` | Jupyter notebook (44 steps, one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_retail_sales.pdf` | PDF documentation with steps, methods and findings |
| `README.md` | This file |

## Columns
| Column | Description |
|--------|-------------|
| `order_id` | Unique order ID |
| `order_date` | Date of order |
| `category` | Product category |
| `region` | Sales region |
| `payment_mode` | Payment method |
| `quantity` | Units sold |
| `unit_price` | Price per unit |
| `discount_pct` | Discount percentage |
| `sales_amount` | Final sales amount |

## How to Run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_retail_sales.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Key Findings
- Best month by total sales: month 1 (238,331); weakest: month 12 (196,056).
- Total sales by category: Grocery: 682,891, Electronics: 661,187, Furniture: 627,185, Clothing: 610,406.
- Sales share by region: South: 28.9%, East: 25.9%, North: 23.6%, West: 21.6%.
- Most used payment mode: UPI.

