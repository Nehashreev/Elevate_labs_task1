# Elevate_labs_task1
Elevate labs internships first task
# Netflix Dataset – Data Cleaning using Python (Pandas)

## Project Overview
This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset using Python and Pandas. The objective was to improve data quality by identifying missing values, checking duplicates, standardizing text, converting data types, and preparing the dataset for further analysis.

## Dataset Information
- **Dataset:** Netflix Movies and TV Shows
- **Original records:** 8,807
- **Original columns:** 12
- **Final columns:** 16
- **File format:** CSV

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Data Cleaning Process

### 1. Identifying and Handling Missing Values
- Used `isnull().sum()` to identify missing values across columns.
- Replaced missing values in `director`, `country`, and `cast` with `"Unknown"`.
- Replaced missing `rating` values with `"Unknown"`.
- Replaced missing `duration` values with `"Unknown"`.
- Retained missing `date_added` values as `NaT` because the actual dates were unavailable.
- Preserved missing values in derived date columns and numerical duration values where appropriate.

### 2. Removing Duplicate Records
- Used `duplicated().sum()` to check for duplicate rows.
- Checked duplicates in the `show_id` column.
- No duplicate records were found, so no rows were removed.

### 3. Standardizing Text Data
- Inspected text columns for inconsistent formatting and unwanted spaces.
- Used `.str.strip()` to remove leading and trailing whitespace.
- Standardized the `duration_unit` column by replacing `"Season"` with `"Seasons"`.
- Preserved the original capitalization of titles, names, and descriptions.

### 4. Converting Date Columns
- Converted `date_added` into a datetime data type using `pd.to_datetime()` with `errors="coerce"`.
- Created two additional columns:
  - `year_added`: Extracted the year from `date_added`.
  - `month_added`: Extracted the month from `date_added`.

### 5. Renaming and Verifying Column Headers
- Inspected column names for consistency.
- Verified that the existing column names were already in lowercase and used underscores where applicable.
- No additional renaming was necessary.

### 6. Correcting Data Types
- Verified data types using `df_clean.dtypes`.
- Converted `year_added` and `month_added` into Pandas nullable integer (`Int64`) types.
- Extracted numerical duration values into a separate column.
- Kept the original `duration` column as text because it contains both minutes and seasons.

### 7. Duration Column Transformation
The original `duration` column contained mixed formats, such as `"90 min"` and `"2 Seasons"`.

To make the data easier to analyse, two additional columns were created:

- `duration_value`: Stores the numerical duration.
- `duration_unit`: Stores the corresponding unit (`min` or `Seasons`).

This allows movies and TV shows to be analysed separately without mixing different measurement units.

## Final Dataset Structure
The cleaned dataset contains 16 columns:

**Original columns:**
`show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

**Newly created columns:**
- `year_added`
- `month_added`
- `duration_value`
- `duration_unit`

## Final Output
- **Original dataset:** 8,807 rows and 12 columns.
- **Cleaned dataset:** 8,807 rows and 16 columns.
- All duplicate checks were completed.
- Missing values were handled appropriately without unnecessarily deleting records.
- The cleaned dataset was exported as:

`netflix_titles_cleaned.csv`

## Project Folder Structure

```text
Elevate_Labs_Task1_Learning/
│
├── dataset/
│   └── netflix_titles.csv
│
├── notebooks/
│   └── data_cleaning.ipynb
│
└── output/
    └── netflix_titles_cleaned.csv
```


## Conclusion
The cleaned dataset is now structured and ready for further exploratory data analysis (EDA) and visualization.
