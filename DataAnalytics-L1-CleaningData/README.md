# Cafe Sales Data Cleaning

## Project Overview
This project focuses on cleaning and improving the quality of a dirty Cafe Sales dataset using Python and Pandas. The objective is to identify data quality issues, handle invalid values, correct data types, investigate missing values, and prepare a clean dataset for further analysis.

## Dataset Information
- **Dataset:** Dirty Cafe Sales
- **Original Records:** 10,000
- **Columns:** 8
- **Original File:** `dirty_cafe_sales.csv`
- **Cleaned File:** `cleaned_cafe_sales.csv`

## Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook


## Data Quality Issues Identified
The initial inspection identified the following issues:

- Missing values in seven columns.
- Invalid entries such as `ERROR` and `UNKNOWN`.
- Numeric values stored as string data types.
- Transaction dates stored as strings.
- Missing information in categorical and numerical columns.

## Data Cleaning Steps

### 1. Handling Invalid Values
- Replaced `ERROR` and `UNKNOWN` entries with `NaN`.
- Applied this treatment to numerical and categorical columns.

### 2. Data Type Correction
- Converted `Quantity`, `Price Per Unit`, and `Total Spent` into numeric data types.
- Converted `Transaction Date` into datetime format.
- Retained appropriate string data types for categorical columns and Transaction ID.

### 3. Handling Missing Values
- Recovered 462 missing `Total Spent` values using Quantity × Price Per Unit.
- Recovered 441 missing `Quantity` values using Total Spent ÷ Price Per Unit.
- Recovered 495 missing `Price Per Unit` values using Total Spent ÷ Quantity.
- Validated calculated values before filling missing entries.
- Retained unrecoverable missing values to avoid introducing inaccurate information.
- Retained missing categorical information rather than using arbitrary replacements.

### 4. Duplicate Removal
- Checked for duplicate records.
- No duplicate rows were found.
- No rows were removed.

### 5. Outlier Detection
- Applied the Interquartile Range (IQR) method to numerical columns.
- No outliers were detected in Quantity or Price Per Unit.
- Identified 268 potential outliers in Total Spent.
- Inspected the flagged records and verified that the values were mathematically correct.
- Retained these valid transactions without capping or removing them.

## Before and After Summary


## Before and After Summary

The missing value counts changed after cleaning due to the conversion of invalid entries (`ERROR` and `UNKNOWN`) into missing values.

**Missing Values Before and After Cleaning:**

- **Transaction ID:** 0 → 0
- **Item:** 333 → 969
- **Quantity:** 138 → 38
- **Price Per Unit:** 179 → 38
- **Total Spent:** 173 → 40
- **Payment Method:** 2,579 → 3,178
- **Location:** 3,265 → 3,961
- **Transaction Date:** 159 → 460

**Other Quality Metrics:**
- Original Records: 10,000
- Cleaned Records: 10,000
- Original Duplicate Rows: 0
- Cleaned Duplicate Rows: 0
- Rows Removed: 0


Note: Missing values increased in some columns because invalid `ERROR` and `UNKNOWN` entries were converted into `NaN`.

## Project Structure

```text
DataAnalytics-L1-CleaningData/
│
├── data/
│   ├── dirty_cafe_sales.csv
│   └── cleaned_cafe_sales.csv
│
├── notebooks/
│   └── Data_Cleaning.ipynb
│
└── README.md
```

## Final Outcome
The dataset was cleaned and validated while preserving all 10,000 original records. Invalid text entries were handled, data types were corrected, recoverable missing values were restored, and statistically flagged but valid transactions were retained.

The cleaned dataset is saved as `cleaned_cafe_sales.csv` and is ready for further analysis.