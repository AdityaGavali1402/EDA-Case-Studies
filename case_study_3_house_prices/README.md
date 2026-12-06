# House Price Analysis

**Domain:** Real Estate

**Goal:** Find which factors (area, city, property type, furnishing) drive house prices.

## Dataset Shape
- **Raw data:** 890 rows x 12 columns
- **After cleaning:** 845 rows x 13 columns (columns include any new feature columns created during analysis)

## Data Issues Included
| Issue | Where | Count |
|-------|-------|-------|
| Null values | `area_sqft` | 42 |
| Null values | `distance_to_city_km` | 29 |
| Null values | `bathrooms` | 16 |
| Null values | `furnishing` | 33 |
| Duplicate rows | whole rows | 30 |
| Outliers | `price_lakhs` | 10 |

## Methods Used in This Case Study
| Task | Method | Reason |
|------|--------|--------|
| Duplicates | drop_duplicates(subset=['house_id']) | house_id is unique, so a repeated ID is a duplicate |
| Null values (area) | Mean fill | area is spread evenly |
| Null values (distance) | Median fill | not affected by extreme distances |
| Null values (furnishing) | Mode fill | most common furnishing type |
| Null values (bathrooms) | dropna(subset=...) | very few missing, so rows are dropped |
| Outliers | IQR rule, cap with clip() | keeps every row, limits extreme prices |

## Analysis Performed
Price per sqft feature, group averages (city, property type, parking), bedroom counts, scatter plot with hue, boxplot by furnishing, correlation heatmap.

## Files
| File | Description |
|------|-------------|
| `EDA_house_prices.ipynb` | Jupyter notebook (42 steps, one operation per cell) |
| `dataset.csv` | Raw dataset with nulls, duplicates and outliers |
| `EDA_Documentation_house_prices.pdf` | PDF documentation with steps, methods and findings |
| `README.md` | This file |

## Columns
| Column | Description |
|--------|-------------|
| `house_id` | Unique house ID |
| `city` | City |
| `locality_type` | Urban / Suburban / Rural |
| `property_type` | Apartment / Villa / Row House |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `area_sqft` | Area in square feet |
| `age_years` | Age of house in years |
| `parking` | Parking available (Yes/No) |
| `furnishing` | Furnishing status |
| `distance_to_city_km` | Distance from city centre (km) |
| `price_lakhs` | Price in lakhs (INR) |

## How to Run
```bash
pip install -r ../requirements.txt
jupyter notebook EDA_house_prices.ipynb
```
Run the cells from top to bottom. Keep `dataset.csv` in the same folder as the notebook.

## Key Findings
- Average price (lakhs) by city: Mumbai: 113.0, Pune: 101.2, Nashik: 86.6, Nagpur: 85.5.
- Average price (lakhs) by property type: Villa: 111.9, Row House: 98.9, Apartment: 90.8.
- Average price per sqft: Rs 6,049.
- Correlation between area and price: 0.81.

