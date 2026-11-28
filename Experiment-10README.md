# Experiment 10: Customer Order Query Optimization and Indexing

## Aim
To generate a dataset containing at least 10,000 rows, identify five slow SQL queries using EXPLAIN and EXPLAIN ANALYZE, optimize them using indexing and query rewriting, and compare execution performance before and after optimization.

## Software Requirements
- MySQL 8.0.18+
- MySQL Workbench

## Dataset
A Customer_Order database containing 10,000 sample customer order records.

## Concepts Covered
- Dataset Generation
- SQL Query Optimization
- Database Indexing
- Single-Column Index
- Composite Index
- Covering Index
- Query Rewriting
- EXPLAIN
- EXPLAIN ANALYZE
- Query Performance Comparison

## Table Structure
The Customer_Order table contains:
- Order_ID
- Customer_ID
- Customer_Name
- City
- Product_Category
- Product_Name
- Quantity
- Unit_Price
- Order_Date
- Payment_Mode
- Order_Status
- Total_Amount

## Five Query Optimization Tasks

**1. City Filter**
- Original query filters records using City = 'Lucknow'.
- Optimization: Create index `idx_city`.

**2. Customer and Date Filter**
- Original query filters using Customer_ID and Order_Date.
- Optimization: Create composite index `idx_customer_date`.

**3. Function on Date Column**
- Original query uses YEAR(Order_Date) = 2026.
- Optimization: Rewrite the condition using a date range.

**4. Category and Status Filter**
- Original query filters Product_Category and Order_Status.
- Optimization: Create composite index `idx_category_status`.

**5. City-wise Sales Aggregation**
- Original query groups records by City and calculates total sales.
- Optimization: Create index `idx_city_total` on City and Total_Amount.

## Indexes Created
1. `idx_city` — Index on City.
2. `idx_customer_date` — Composite index on Customer_ID and Order_Date.
3. `idx_category_status` — Composite index on Product_Category and Order_Status.
4. `idx_city_total` — Index on City and Total_Amount.

## Procedure
1. Create the Experiment10 database.
2. Create the Customer_Order table.
3. Generate and insert 10,000 sample records using a recursive CTE.
4. Verify the total row count and order date range.
5. Execute five SQL queries and analyze their execution plans using EXPLAIN ANALYZE.
6. Create the required single-column and composite indexes.
7. Rewrite the YEAR(Order_Date) condition into a date range.
8. Execute the optimized queries again.
9. Verify all indexes using SHOW INDEX.
10. Display the before-and-after optimization comparison.

## Expected Output
- Customer_Order table containing 10,000 records.
- Total row count and date range displayed.
- Five query execution plans analyzed.
- Four indexes created successfully.
- Optimized queries executed successfully.
- Index information displayed using SHOW INDEX.
- Before-and-after optimization comparison displayed.

## Result
Five SQL query patterns are analyzed and optimized using database indexing and query rewriting.

## Conclusion
This experiment demonstrates how database indexing and query rewriting improve SQL query performance. EXPLAIN ANALYZE helps understand query execution plans and evaluate optimization techniques.

## SQL Source File
- Experiment_10.sql — Contains the complete SQL implementation of customer order query optimization and indexing.

## Note
Actual query execution plans and execution times may vary depending on MySQL version, hardware, database statistics and data distribution. EXPLAIN ANALYZE requires MySQL 8.0.18 or later.
