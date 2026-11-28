# Experiment 9: Railway Booking Query Performance and Indexing

## Aim
To create a Railway Booking table containing at least 5,000 records, benchmark query performance before and after creating single and composite indexes, and compare the execution plans using EXPLAIN.

## Software Requirements
- MySQL 8.0.18+
- MySQL Workbench

## Dataset
A Railway Booking database containing 5,000 sample booking records.

## Concepts Covered
- Railway Booking Database
- Dataset Generation
- Database Indexing
- Single-Column Index
- Composite Index
- EXPLAIN
- EXPLAIN ANALYZE
- Query Execution Plans
- Performance Comparison

## Table Structure
The Railway_Booking table contains:
- Booking_ID
- PNR
- Passenger_Name
- Train_No
- Train_Name
- Journey_Date
- Source_Station
- Destination_Station
- Class_Type
- Fare
- Booking_Status

## Indexes Created
1. **idx_train_no:** Single-column index on Train_No.
2. **idx_train_date:** Composite index on Train_No and Journey_Date.

## Procedure
1. Create the Experiment9 database.
2. Create the Railway_Booking table.
3. Generate and insert 5,000 sample booking records using a recursive CTE.
4. Verify the total number of records.
5. Execute a query using Train_No before creating indexes.
6. Analyze its execution plan using EXPLAIN and EXPLAIN ANALYZE.
7. Create a single-column index named idx_train_no.
8. Execute the same query again and compare the execution plan.
9. Create a composite index named idx_train_date.
10. Execute queries using Train_No and Journey_Date together.
11. Compare single-column and composite index usage.
12. Verify the created indexes using SHOW INDEX.

## Expected Output
- Railway_Booking table containing 5,000 records.
- Successful retrieval of booking details for Train_No 12003.
- Execution plans displayed before and after indexing.
- Single-column index idx_train_no created successfully.
- Composite index idx_train_date created successfully.
- Index information displayed using SHOW INDEX.
- Performance comparison observations displayed.

## Result
The impact of single-column and composite indexing on railway booking query performance is analyzed using EXPLAIN and EXPLAIN ANALYZE.

## Conclusion
This experiment demonstrates how database indexes improve data retrieval and how query execution plans help analyze database performance.

## SQL Source File
- Experiment_09.sql — Contains the complete SQL implementation of railway booking query performance analysis and indexing.

## Note
Actual execution plans and query execution times may vary depending on MySQL version, hardware, database statistics and data distribution. EXPLAIN ANALYZE requires MySQL 8.0.18 or later.
