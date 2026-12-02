# E-commerce-Customer-Churn-MySQL-Analysis
MySQL-based E-Commerce Customer Churn Analysis project covering data cleaning, missing value imputation, data transformation, SQL queries, customer behaviour analysis, and return-data joins.

## Project Overview

This project was completed as part of the **Module End MySQL Assignment** in the *Program in AI-Driven Data Analytics*.

The project focuses on analysing e-commerce customer churn using MySQL. The objective was to clean and transform the customer dataset, handle missing values and inconsistencies, and perform SQL-based data exploration to identify customer behaviour and churn-related insights.

## Project Workflow

1. **Database Setup:** Imported the provided SQL dataset into MySQL Workbench and selected the `ecomm` database.
2. **Data Cleaning:** Handled missing values using mean and mode imputation, removed specified outliers, and standardized inconsistent categorical values.
3. **Data Transformation:** Renamed columns, created `ComplaintReceived` and `ChurnStatus` using conditional logic, and dropped the original binary columns after verification.
4. **Data Analysis:** Answered the assignment questions using filtering, grouping, aggregation, sorting, and subqueries.
5. **Table Creation and Joins:** Created the `customer_returns` table, inserted the provided return records, and joined return data with customer details to identify churned customers who had complained.

## SQL Functions and Concepts Used

The project uses the following MySQL functions and concepts:

- `AVG()` – Calculates the average value.
- `ROUND()` – Rounds numeric values to the required precision.
- `COALESCE()` – Replaces NULL values with calculated values.
- `COUNT()` – Counts records.
- `SUM()` – Calculates totals.
- `MAX()` – Finds the maximum value.
- `CASE` – Applies conditional logic and creates derived categories.
- `GROUP BY` and `HAVING` – Group records and filter aggregated results.
- `WHERE` – Filters records based on specified conditions.
- `ORDER BY` and `LIMIT` – Sorts results and retrieves top records.
- `DISTINCT` – Retrieves unique values.
- Subqueries – Performs nested calculations and comparisons.
- `INNER JOIN` – Combines matching records from related tables.
- `UPDATE`, `DELETE`, `ALTER TABLE`, and `INSERT INTO` – Performs data cleaning and table transformations.

## Key Learning Outcomes

- Practical experience in data cleaning and transformation using MySQL.
- Understanding of aggregate functions and conditional queries.
- Ability to analyze customer behaviour and churn-related data.
- Experience creating tables, inserting records, and joining datasets.
- Improved understanding of SQL query writing and data analysis workflow.

## Tools Used

- MySQL
- MySQL Workbench
- SQL

## Repository Contents

- `E-Commerce_Customer_Churn_Completed_Assignment.sql` – SQL queries used to clean, transform, and analyse the dataset.
- `E-Commerce_Customer_Churn_MySQL_Assignment_Documentation.docx` – Detailed documentation of the workflow, queries, and explanations.
- `E-Commerce Customer churn db.sql` – Original source dataset and database script.

## Conclusion

This project demonstrates the use of MySQL for preparing and analysing customer churn data. Through data cleaning, transformation, aggregation, and joins, the assignment provides practical experience in using SQL to solve real-world data analysis problems.
