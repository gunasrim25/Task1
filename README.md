# Task 1: Data Cleaning and Preprocessing  

## Objective
Clean and preprocess the Medical Appointment No Show dataset by handling missing values, duplicates, inconsistent formatting, and preparing the dataset for analysis.

## Dataset Used
- Name: Medical Appointment No Show (Sample of 20 rows)
- Files:  
  - task1_raw_data.xlsx → Original dataset  
  - task1_cleaned_data.xlsx → Final cleaned dataset  

## Steps Performed
1. Removed Duplicates  
   - Duplicate AppointmentID records were dropped.  

2. Handled Missing Values  
   - Gender and Neighbourhood nulls were replaced with "Unknown".  
   - Negative Age values replaced with median age.  

3. Standardized Text Values  
   - Gender: "M/F" → "Male/Female"  
   - No-show: "Yes/No" → 1/0  

4. Converted Date Formats  
   - Both ScheduledDay and AppointmentDay converted to dd-mm-yyyy.  

5. Renamed Columns  
   - All column names converted to lowercase and underscores (e.g., No-show → no_show).  

6. Fixed Data Types 
   - Age → integer  
   - Dates → datetime (stored in Excel as dd-mm-yyyy)    

## Author
Gunasri M  
Data Analyst Internship - Task 1
