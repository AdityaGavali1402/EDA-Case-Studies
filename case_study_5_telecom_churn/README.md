# Telecom Customer Churn Analysis

**Domain:** Telecom

**Goal:** Explore which customer characteristics are linked to churn and high bills.

## Dataset Shape
- **Raw data:** 908 rows x 11 columns
- **After cleaning:** 871 rows x 12 columns (columns include any new feature columns created during analysis)

## Data Issues Included
| Issue | Where | Count |
|-------|-------|-------|
| Null values | `tenure_months` | 31 |
| Null values | `contract_type` | 22 |
| Null values | `payment_method` | 36 |
| Duplicate rows | whole rows | 28 |
| Outliers | `monthly_charges` | 9 |

## Methods Used in This Case Study
| Task | Method | Reason |
|------|--------|--------|
| Outliers | Rule-based limit (> 1500), remove rows | plans above 1500 are billing errors |
| Null values (tenure) | Mean fill | evenly spread months |
| Null values (contract) | Mode fill | most common contract |
| Null values (payment) | Fill with 'Unknown' | avoids guessing |
| Duplicates | drop_duplicates() | removes exact repeated rows |

## Analysis Performed
Churn flag (1/0), churn percentage, churn rate by contract, normalised crosstab, count plot, boxplot and histogram split by churn, correlation heatmap.

## Files
| File | Description |
|------|-------------|
| `EDA_telecom_churn.ipynb` | Jupyter notebook (38 steps, one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_telecom_churn.pdf` | PDF documentation with steps, methods and findings |
| `README.md` | This file |

## Columns
| Column | Description |
|--------|-------------|
| `customer_id` | Unique customer ID |
| `gender` | Male / Female |
| `senior_citizen` | Senior citizen (Yes/No) |
| `contract_type` | Contract type |
| `payment_method` | Payment method |
| `internet_service` | DSL / Fiber / No Internet |
| `tenure_months` | Months with company |
| `support_calls` | Support calls made |
| `data_usage_gb` | Monthly data used (GB) |
| `monthly_charges` | Monthly bill (INR) |
| `churn` | Customer left? Yes / No |

## How to Run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_telecom_churn.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Key Findings
- Overall churn rate: 28.4%.
- Churn rate by contract: Month-to-Month: 44.1%, One Year: 11.6%, Two Year: 8.7%.
- Average support calls: churn No: 2.99, churn Yes: 4.76.
- Correlation between tenure and churn: -0.01.
