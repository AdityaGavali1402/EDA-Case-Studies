# Student Performance Analysis

**Domain:** Education

**Goal:** Understand how study habits and attendance affect students' math scores.

## What this case study covers
- Loading and inspecting the data (`head`, `tail`, `shape`, `info`, `describe`)
- **Null values:** detect and fill (median for numeric, mode for categorical)
- **Duplicates:** detect, view and remove
- **Outliers:** detect in `study_hours_per_week` using the IQR method and remove
- Basic charts: boxplot, histogram, bar chart, scatter plot, correlation heatmap

## Files
| File | Description |
|------|-------------|
| `EDA_student_performance.ipynb` | Jupyter notebook (one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_student_performance.pdf` | PDF documentation with steps and findings |
| `README.md` | This file |

## Dataset (208 rows x 8 columns)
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

**Data issues deliberately included:**
- Null values in `attendance_pct` and `parental_education`
- 8 duplicate rows
- 5 outliers in `study_hours_per_week`

## How to run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_student_performance.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Results summary
| Step | Result |
|------|--------|
| Rows in raw data | 208 |
| Duplicates removed | 8 |
| Outliers removed from `study_hours_per_week` | 5 |
| Rows in cleaned data | 195 |

