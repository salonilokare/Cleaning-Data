# Cleaning-Data
Data Cleaning is the process of fixing or removing incorrect, corrupted, duplicate, or incomplete data within a dataset. Messy data leads to unreliable outcomes. Cleaning data is an essential part of data analysis, and demonstrating your data cleaning skills is key to landing a job. Here are some projects to test out your data cleaning skills: 

1. Project Overview
This stage ensures that the dataset is accurate, consistent, and reliable before analysis. It involves handling missing data, removing duplicates, standardizing formats, and detecting outliers to improve overall data quality.

2. Objectives
Maintain high data integrity.
Handle missing values effectively.
Remove duplicate records.
Standardize data formatting for uniformity.
Detect and address outliers that could distort analysis.

3. Steps Performed
a. Data Integrity:
Verified that all values are correct, consistent, and relevant.Checked data against source files to avoid mismatches.

b. Missing Data Handling:
Identified missing values in critical fields.Imputed missing numerical data with mean/median where appropriate.

Filled missing categorical values with the most frequent category or “Unknown”.Removed records with excessive missing data when imputation wasn’t reliable.

c. Duplicate Removal:
Searched for duplicate rows based on unique identifiers.Removed exact duplicates to ensure each record is unique.

d. Standardization:
Ensured consistent date formats (e.g., YYYY-MM-DD).Unified measurement units (e.g., all currency values in INR).Standardized text capitalization and spelling for categorical variables.

e. Outlier Detection:
Used statistical methods (IQR, Z-score) to identify extreme values.Verified if outliers were valid or data entry errors.Adjusted or removed extreme values only when they were confirmed errors.

4. Tools & Technologies
Python (pandas, numpy, matplotlib, seaborn)
Jupyter Notebook for processing and documentation.

5. Outcomes
Clean, consistent, and reliable dataset ready for analysis.
Improved model accuracy and reduced bias caused by poor-quality data.

6. How to Run
Install Python 3.8+ and required libraries from requirements.txt.
Open Data_Cleaning.ipynb in Jupyter Notebook.
Run all cells to reproduce the cleaning process.
