# Practical 2 – Excel Data Cleaning and Quality Checks

Student ID: 2026CS006

Name: Prajakta Patil

Dataset: Superstore Sales Dataset



# Problem Statement
To clean and check the quality of data in Excel by identifying duplicates, blank values, and incorrect data types, and then create a cleaned dataset.



# Procedure
Open dataset_raw.csv in Excel.
Save it as p2_excel_cleaning.xlsx.
Convert the data into an Excel Table.
Check and remove duplicate rows.
Check blank cells in each column.
Format date columns as Date and numeric columns as Number/Currency.
Create a Quality_Audit sheet with data quality details.
Export the cleaned data as excel_cleaned.csv.


# Outputs Created
02_excel/p2_excel_cleaning.xlsx
01_data/interim/excel_cleaned.csv
Quality_Audit sheet
quality_audit_screenshot.png
report_p2.md

# observations

### 1. Which column had the highest data quality risk?

The **Postal Code** column had the highest data quality risk because it contains **11 blank (missing) values**, while all other columns have no missing values. Missing postal codes can affect location-based analysis and reporting.

### 2. What cleaning decision did you take and why?

I checked the dataset for duplicate rows and missing values. There were **no duplicate rows** found. I identified **11 blank values in the Postal Code column** and ensured the remaining data was clean. I also formatted the date columns as dates and the Sales column as a numeric value so that the data could be analyzed correctly.

### 3. Why should raw data and cleaned data be kept separately?

Raw data should be kept unchanged as the original source of information. Cleaned data is used for analysis after fixing errors and formatting issues. Keeping them separate allows us to return to the original data if needed and ensures transparency and reproducibility of the data cleaning process.

# Conclusion
Excel data cleaning helps improve data accuracy and reliability. Keeping raw and cleaned data separately ensures that the original data remains unchanged and can be used for future reference.