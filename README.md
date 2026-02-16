Superstore SQL Data Analysis

Task 3 – SQL for Data Analysis

Project Overview

This project demonstrates the use of SQL for analyzing business data using the Superstore dataset. The database used is superstore_db, and the main table analyzed is superstore.

The purpose of this task is to understand how SQL can be used to explore raw transactional data, generate insights, combine tables, and improve performance using indexing.

This project covers basic to advanced SQL operations similar to real-world data analysis tasks.

Dataset

Database: superstore_db
Main Table: superstore

The dataset includes:

Order information

Customer details

Product categories

Regional data

Sales values

Analysis Performed
1. Data Exploration
SELECT * FROM superstore
LIMIT 10;


Used to preview the dataset and understand available columns and structure.

2. Filtering Using WHERE
SELECT * 
FROM superstore 
WHERE region = 'West';


Filters data for a specific region to analyze regional performance.

3. Sorting Using ORDER BY
SELECT * 
FROM superstore 
ORDER BY sales DESC 
LIMIT 5;


Displays the highest sales transactions.

4. Total Sales by Region
SELECT region, SUM(sales) AS total_sales
FROM superstore
GROUP BY region;


Helps identify which region generates the most revenue.

5. Average Sales by Category
SELECT category, AVG(sales) AS avg_sales
FROM superstore
GROUP BY category;


Compares performance of product categories.

Working with Multiple Tables
6. Creating Customers Table
CREATE TABLE customers AS
SELECT DISTINCT customer_id, customer_name, segment, region
FROM superstore;


Separates customer information into another table to simulate real database design.

Joins
7. INNER JOIN

Combines matching records from both tables.

8. LEFT JOIN

Returns all records from superstore and matching records from customers.

9. RIGHT JOIN

Returns all customers even if they have no orders.

Subquery
10. Sales Above Average
SELECT *
FROM superstore
WHERE sales > (
    SELECT AVG(sales) FROM superstore
);


Identifies high-value transactions.

View Creation
11. Regional Sales Summary View
CREATE OR REPLACE VIEW region_sales_summary AS
SELECT region, SUM(sales) AS total_sales
FROM superstore
GROUP BY region;


Creates a reusable summary for reporting purposes.

Indexing for Optimization
12. Creating Indexes
CREATE INDEX idx_region ON superstore(region);
CREATE INDEX idx_customer_id ON superstore(customer_id);


Improves query performance for filtering and joins.

Tools Used

MySQL

SQL

Conclusion

This project demonstrates how SQL can be used to explore, analyze, and optimize business data. It covers data exploration, filtering, aggregation, joins, subqueries, views, and indexing, which are essential skills for data analysts.



Submitted by: Aswin S
