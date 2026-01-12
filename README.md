# 🧮 San Francisco Salaries Data Analysis

This project analyzes public employee salary data from the city of San Francisco. Using Python and pandas, we explore compensation trends, job title distributions, and individual employee records to uncover insights about public sector pay.

## 🎯 Objective

- Understand salary distributions across years and job titles
- Identify top earners and most common job roles
- Clean and preprocess the dataset for analysis
- Perform exploratory data analysis using pandas

## 📁 Dataset

- **Source**: [SF OpenData Portal](https://data.sfgov.org)
- **File**: `Salaries.csv`
- **Size**: ~148,000 records
- **Fields**: EmployeeName, JobTitle, BasePay, OvertimePay, OtherPay, Benefits, TotalPay, TotalPayBenefits, Year, etc.

## 🧠 Technologies Used

- Python 3
- Jupyter Notebook
- pandas
- numpy

## 📊 Key Insights

- The average base pay for an **Accountant** is \$46,643.
- The most common job title is **Transit Operator** with over 7,000 employees.
- **Gregory P Suhr** had the highest base pay in the dataset.
- There are **2,159** unique job titles.
- **Kevin Lee** is the most frequently appearing employee name.

## 🧹 Data Cleaning Steps

- Converted `BasePay` to numeric using `pd.to_numeric()`
- Replaced `'Not provided'` with `NaN` in `EmployeeName`
- Dropped columns with excessive null values: `Id`, `Notes`, `Agency`, `Status`
