# EDA Case Studies

Five Exploratory Data Analysis (EDA) case studies built with Python, Pandas, Matplotlib and Seaborn.

## Case Studies Overview
| # | Case Study | Domain | Raw Shape | Cleaned Shape* | Outlier Column |
|---|-----------|--------|-----------|---------------|----------------|
| 1 | [Student Performance Analysis](case_study_1_student_performance/) | Education | 820 x 8 | 790 x 8 | `study_hours_per_week` |
| 2 | [Employee Salary Analysis](case_study_2_employee_salary/) | Human Resources | 855 x 10 | 820 x 10 | `salary` |
| 3 | [House Price Analysis](case_study_3_house_prices/) | Real Estate | 890 x 12 | 845 x 13 | `price_lakhs` |
| 4 | [Retail Sales Analysis](case_study_4_retail_sales/) | Retail | 935 x 9 | 900 x 10 | `sales_amount` |
| 5 | [Telecom Customer Churn Analysis](case_study_5_telecom_churn/) | Telecom | 908 x 11 | 871 x 12 | `monthly_charges` |

*Cleaned shape includes any new columns created during analysis (e.g. `price_per_sqft`, `month`, `churn_flag`).

## Methods and Analysis at a Glance
| # | Cleaning Methods Used | Analysis Performed |
|---|----------------------|--------------------|
| 1 | Mean fill; Mode fill; drop_duplicates(); IQR rule, remove rows | Pass/Fail counts, crosstab (gender vs result), group average by parental education, scatter plot, correlation heatmap |
| 2 | drop_duplicates(keep='last'); Median fill; Mean fill; Fill with 'Unknown'; Z-score (abs z above 3), remove rows | group averages, min/max/mean aggregation, pivot table, top 10 earners, boxplot by department, regression plot, correlation heatmap |
| 3 | drop_duplicates(subset=['house_id']); Mean fill; Median fill; Mode fill; dropna(subset=...); IQR rule, cap with clip() | price per sqft feature, group averages (city, property type, parking), bedroom counts, scatter plot with hue, boxplot by furnishing, correlation heatmap |
| 4 | Median fill; Fill with 0; Mode fill; drop_duplicates(); IQR rule, replace with median | date conversion, monthly trend line chart, category totals, regional pie chart, payment mode counts, crosstab, average discount, top 5 orders |
| 5 | Rule-based limit (> 1500), remove rows; Mean fill; Mode fill; Fill with 'Unknown'; drop_duplicates() | churn flag (1/0), churn percentage, churn rate by contract, normalised crosstab, count plot, boxplot and histogram split by churn, correlation heatmap |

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
│   ├── EDA_employee_salary.ipynb
│   ├── dataset.csv
│   ├── EDA_Documentation_employee_salary.pdf
│   └── README.md
├── case_study_3_house_prices/
│   ├── EDA_house_prices.ipynb
│   ├── dataset.csv
│   ├── EDA_Documentation_house_prices.pdf
│   └── README.md
├── case_study_4_retail_sales/
│   ├── EDA_retail_sales.ipynb
│   ├── dataset.csv
│   ├── EDA_Documentation_retail_sales.pdf
│   └── README.md
├── case_study_5_telecom_churn/
│   ├── EDA_telecom_churn.ipynb
│   ├── dataset.csv
│   ├── EDA_Documentation_telecom_churn.pdf
│   └── README.md
```

## Case Study Details
### 1. Student Performance Analysis
- **Goal:** Understand how study habits and attendance affect students' math scores.
- **Shape:** 820 rows x 8 columns (cleaned: 790 x 8)
- **Null values:** `attendance_pct` (45), `parental_education` (39)
- **Duplicates:** 20 rows
- **Outliers:** 10 in `study_hours_per_week`
- **Methods:** Null values (numeric) - Mean fill; Null values (text) - Mode fill; Duplicates - drop_duplicates(); Outliers - IQR rule, remove rows
- **Analysis:** Pass/Fail counts, crosstab (gender vs result), group average by parental education, scatter plot, correlation heatmap

### 2. Employee Salary Analysis
- **Goal:** Study how experience, department and job level relate to employee salary.
- **Shape:** 855 rows x 10 columns (cleaned: 820 x 10)
- **Null values:** `performance_rating` (42), `training_hours` (29), `department` (36)
- **Duplicates:** 25 rows
- **Outliers:** 10 in `salary`
- **Methods:** Duplicates - drop_duplicates(keep='last'); Null values (rating) - Median fill; Null values (training hours) - Mean fill; Null values (department) - Fill with 'Unknown'; Outliers - Z-score (abs z above 3), remove rows
- **Analysis:** group averages, min/max/mean aggregation, pivot table, top 10 earners, boxplot by department, regression plot, correlation heatmap

### 3. House Price Analysis
- **Goal:** Find which factors (area, city, property type, furnishing) drive house prices.
- **Shape:** 890 rows x 12 columns (cleaned: 845 x 13)
- **Null values:** `area_sqft` (42), `distance_to_city_km` (29), `bathrooms` (16), `furnishing` (33)
- **Duplicates:** 30 rows
- **Outliers:** 10 in `price_lakhs`
- **Methods:** Duplicates - drop_duplicates(subset=['house_id']); Null values (area) - Mean fill; Null values (distance) - Median fill; Null values (furnishing) - Mode fill; Null values (bathrooms) - dropna(subset=...); Outliers - IQR rule, cap with clip()
- **Analysis:** price per sqft feature, group averages (city, property type, parking), bedroom counts, scatter plot with hue, boxplot by furnishing, correlation heatmap

### 4. Retail Sales Analysis
- **Goal:** Understand sales performance over time and across product categories and regions.
- **Shape:** 935 rows x 9 columns (cleaned: 900 x 10)
- **Null values:** `quantity` (33), `discount_pct` (42), `region` (26)
- **Duplicates:** 35 rows
- **Outliers:** 15 in `sales_amount`
- **Methods:** Null values (quantity) - Median fill; Null values (discount) - Fill with 0; Null values (region) - Mode fill; Duplicates - drop_duplicates(); Outliers - IQR rule, replace with median
- **Analysis:** date conversion, monthly trend line chart, category totals, regional pie chart, payment mode counts, crosstab, average discount, top 5 orders

### 5. Telecom Customer Churn Analysis
- **Goal:** Explore which customer characteristics are linked to churn and high bills.
- **Shape:** 908 rows x 11 columns (cleaned: 871 x 12)
- **Null values:** `tenure_months` (31), `contract_type` (22), `payment_method` (36)
- **Duplicates:** 28 rows
- **Outliers:** 9 in `monthly_charges`
- **Methods:** Outliers - Rule-based limit (> 1500), remove rows; Null values (tenure) - Mean fill; Null values (contract) - Mode fill; Null values (payment) - Fill with 'Unknown'; Duplicates - drop_duplicates()
- **Analysis:** churn flag (1/0), churn percentage, churn rate by contract, normalised crosstab, count plot, boxplot and histogram split by churn, correlation heatmap

## How to Run
```bash
git clone https://github.com/AdityaGavali1405/EDA-CaseStudy.git
cd EDA-CaseStudy
pip install -r requirements.txt
jupyter notebook
```
Open any case study folder, open its `.ipynb` file and run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Tech Stack
Python 3, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook


## Author
**Your Name** - [AdityaGavali1402](https://github.com/AdityaGavali1402)
