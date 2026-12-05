# Employee Salary Analysis

**Domain:** Human Resources

**Goal:** Study how experience, department and job level relate to employee salary.

## Dataset Shape
- **Raw data:** 855 rows x 10 columns
- **After cleaning:** 820 rows x 10 columns (columns include any new feature columns created during analysis)

## Data Issues Included
| Issue | Where | Count |
|-------|-------|-------|
| Null values | `performance_rating` | 42 |
| Null values | `training_hours` | 29 |
| Null values | `department` | 36 |
| Duplicate rows | whole rows | 25 |
| Outliers | `salary` | 10 |

## Methods Used in This Case Study
| Task | Method | Reason |
|------|--------|--------|
| Duplicates | drop_duplicates(keep='last') | keeps the last copy of repeated rows |
| Null values (rating) | Median fill | ratings are whole numbers 1-5 |
| Null values (training hours) | Mean fill | fairly even spread |
| Null values (department) | Fill with 'Unknown' | avoids guessing a department |
| Outliers | Z-score (abs z above 3), remove rows | salaries of 4-6 lakh are far above the normal range |

## Analysis Performed
Group averages, min/max/mean aggregation, pivot table, top 10 earners, boxplot by department, regression plot, correlation heatmap.

## Files
| File | Description |
|------|-------------|
| `EDA_employee_salary.ipynb` | Jupyter notebook (40 steps, one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_employee_salary.pdf` | PDF documentation with steps, methods and findings |
| `README.md` | This file |

## Columns
| Column | Description |
|--------|-------------|
| `emp_id` | Unique employee ID |
| `gender` | Male / Female |
| `department` | Department name |
| `job_level` | Junior / Mid / Senior |
| `city` | City |
| `age` | Age in years |
| `experience_years` | Years of experience |
| `performance_rating` | Rating (1-5) |
| `training_hours` | Training hours completed |
| `salary` | Annual salary (INR) |

## How to Run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_employee_salary.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Key Findings
- Average salary by department: IT: 70,630, Finance: 66,458, Sales: 64,952, Unknown: 64,081, Operations: 63,535, HR: 60,245.
- Average salary by job level: Senior: 80,664, Mid: 53,357, Junior: 36,344.
- Correlation between experience and salary: 0.97 (very strong positive).

