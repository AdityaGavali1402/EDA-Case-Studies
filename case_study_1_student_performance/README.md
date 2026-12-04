# Student Performance Analysis

**Domain:** Education

**Goal:** Understand how study habits and attendance affect students' math scores.

## Dataset Shape
- **Raw data:** 820 rows x 8 columns
- **After cleaning:** 790 rows x 8 columns (columns include any new feature columns created during analysis)

## Data Issues Included
| Issue | Where | Count |
|-------|-------|-------|
| Null values | `attendance_pct` | 45 |
| Null values | `parental_education` | 39 |
| Duplicate rows | whole rows | 20 |
| Outliers | `study_hours_per_week` | 10 |

## Methods Used in This Case Study
| Task | Method | Reason |
|------|--------|--------|
| Null values (numeric) | Mean fill | attendance_pct is evenly spread |
| Null values (text) | Mode fill | most common education level |
| Duplicates | drop_duplicates() | removes exact repeated rows |
| Outliers | IQR rule, remove rows | study hours of 95-120 per week are impossible |

## Analysis Performed
Pass/fail counts, crosstab (gender vs result), group average by parental education, scatter plot, correlation heatmap.

## Files
| File | Description |
|------|-------------|
| `EDA_student_performance.ipynb` | Jupyter notebook (37 steps, one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_student_performance.pdf` | PDF documentation with steps, methods and findings |
| `README.md` | This file |

## Columns
| Column | Description |
|--------|-------------|
| `student_id` | Unique student ID |
| `gender` | Male / Female |
| `age` | Age in years |
| `parental_education` | Parents' education level |
| `attendance_pct` | Attendance percentage |
| `study_hours_per_week` | Weekly study hours |
| `math_score` | Math score (0-100) |
| `result` | Pass / Fail |

## How to Run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_student_performance.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Key Findings
- Average math score by parental education: Graduate: 62.6, High School: 62.9, Post Graduate: 61.8.
- Pass rate after cleaning: 89.2%.
- Correlation between study hours and math score: 0.62 (strong positive).

