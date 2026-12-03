# EDA Case Studies

A collection of **5 beginner-friendly Exploratory Data Analysis (EDA) case studies** built with Python, Pandas, Matplotlib and Seaborn.

Every dataset intentionally contains **null values**, **duplicate rows** and **outliers in one column**. Each notebook cleans them step by step, with **one operation per cell**, so it is easy to follow and learn from.

---

## Table of Contents
- [Case Studies Overview](#case-studies-overview)
- [Repository Structure](#repository-structure)
- [What You Will Learn](#what-you-will-learn)
- [Case Study Details](#case-study-details)
- [How to Run](#how-to-run)
- [Tech Stack](#tech-stack)
- [Note](#note)

---

## Case Studies Overview

| # | Case Study | Domain | Outlier Column | Notebook | Documentation |
|---|-----------|--------|----------------|----------|---------------|
| 1 | [Student Performance](case_study_1_student_performance/) | Education | `study_hours_per_week` | [Notebook](case_study_1_student_performance/EDA_student_performance.ipynb) | [PDF](case_study_1_student_performance/EDA_Documentation_student_performance.pdf) |
| 2 | [Employee Salary](case_study_2_employee_salary/) | Human Resources | `salary` | [Notebook](case_study_2_employee_salary/EDA_employee_salary.ipynb) | [PDF](case_study_2_employee_salary/EDA_Documentation_employee_salary.pdf) |
| 3 | [House Prices](case_study_3_house_prices/) | Real Estate | `price_lakhs` | [Notebook](case_study_3_house_prices/EDA_house_prices.ipynb) | [PDF](case_study_3_house_prices/EDA_Documentation_house_prices.pdf) |
| 4 | [Retail Sales](case_study_4_retail_sales/) | Retail | `sales_amount` | [Notebook](case_study_4_retail_sales/EDA_retail_sales.ipynb) | [PDF](case_study_4_retail_sales/EDA_Documentation_retail_sales.pdf) |
| 5 | [Telecom Churn](case_study_5_telecom_churn/) | Telecom | `monthly_charges` | [Notebook](case_study_5_telecom_churn/EDA_telecom_churn.ipynb) | [PDF](case_study_5_telecom_churn/EDA_Documentation_telecom_churn.pdf) |

---

## Repository Structure

```
EDA-CaseStudy/
├── README.md
├── requirements.txt
├── .gitignore
├── case_study_1_student_performance/
│   ├── EDA_student_performance.ipynb
│   ├── dataset.csv
│   ├── EDA_Documentation_student_performance.pdf
│   └── README.md
├── case_study_2_employee_salary/
├── case_study_3_house_prices/
├── case_study_4_retail_sales/
└── case_study_5_telecom_churn/
```

Every case study folder contains the same four files: a notebook, a dataset, a PDF documentation and its own README.

---

## What You Will Learn

Every notebook follows the same workflow:

1. **Load and inspect data**: `head()`, `tail()`, `shape`, `columns`, `info()`, `describe()`
2. **Handle null values**: detect them, fill numeric columns with the **median** and categorical columns with the **mode**
3. **Handle duplicates**: count, view and remove duplicate rows
4. **Handle outliers**: detect them with a boxplot and the **IQR method**, then remove them
5. **Basic analysis**: histogram, bar chart, group averages, scatter plot, correlation matrix and heatmap
6. **Save** the cleaned dataset

---

## Case Study Details

### 1. Student Performance Analysis
- **Goal:** Understand how study habits and attendance affect students' math scores.
- **Dataset:** 208 rows x 8 columns
- **Null values:** `attendance_pct` (13), `parental_education` (11)
- **Duplicates:** 8 rows
- **Outliers:** 5 in `study_hours_per_week` (IQR limits: 4.2 to 25.8)
- **Rows after cleaning:** 195

### 2. Employee Salary Analysis
- **Goal:** Study how experience, department and rating relate to employee salary.
- **Dataset:** 208 rows x 7 columns
- **Null values:** `performance_rating` (12), `department` (11)
- **Duplicates:** 8 rows
- **Outliers:** 5 in `salary` (IQR limits: 4,627.5 to 109,661.5)
- **Rows after cleaning:** 195

### 3. House Price Analysis
- **Goal:** Find which factors (area, bedrooms, age, city) drive house prices.
- **Dataset:** 208 rows x 6 columns
- **Null values:** `area_sqft` (12), `city` (10)
- **Duplicates:** 8 rows
- **Outliers:** 5 in `price_lakhs` (IQR limits: -23.2 to 143.1)
- **Rows after cleaning:** 195

### 4. Retail Sales Analysis
- **Goal:** Understand sales performance across product categories and regions.
- **Dataset:** 208 rows x 7 columns
- **Null values:** `quantity` (12), `region` (10)
- **Duplicates:** 8 rows
- **Outliers:** 7 in `sales_amount` (IQR limits: -2,612.1 to 7,886.9)
- **Rows after cleaning:** 193

### 5. Telecom Customer Churn Analysis
- **Goal:** Explore which customer characteristics are linked to churn and high bills.
- **Dataset:** 208 rows x 7 columns
- **Null values:** `tenure_months` (12), `contract_type` (10)
- **Duplicates:** 8 rows
- **Outliers:** 5 in `monthly_charges` (IQR limits: 299.4 to 620.4)
- **Rows after cleaning:** 195

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/EDA-CaseStudy.git
   cd EDA-CaseStudy
   ```

2. **Install the required libraries**
   ```bash
   pip install -r requirements.txt
   ```

3. **Open Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Open any case study folder**, open its `.ipynb` file and run the cells from top to bottom.

> Keep `dataset.csv` in the same folder as the notebook, otherwise the file will not load.

---

## Tech Stack

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Note

All datasets are **synthetic** and created for learning purposes only. They do not represent real people, companies or transactions.

---

## Author

**Your Name**
GitHub: [AdityaGavali1402](https://github.com/AdityaGavali1402)
