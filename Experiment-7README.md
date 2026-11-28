# Experiment 7: Database Normalization

## Aim
To identify functional dependencies in a denormalized Sales table and normalize the relation step-by-step from UNF to 1NF, 2NF, 3NF and BCNF, and to verify lossless join and dependency preservation using SQL queries.

## Software Requirements
- MySQL 8.0+
- MySQL Workbench

## Concepts Covered
- Unnormalized Form (UNF)
- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)
- Boyce-Codd Normal Form (BCNF)
- Functional Dependencies
- Candidate Key
- Lossless Join
- Dependency Preservation

## Functional Dependencies

- Sale_ID → Sale_Date, Customer_ID, Salesperson_ID, Payment_Mode
- Customer_ID → Customer_Name, Customer_City
- Salesperson_ID → Salesperson_Name
- Product_ID → Product_Name, Product_Category, Unit_Price
- (Sale_ID, Product_ID) → Quantity

**Candidate Key in 1NF:** (Sale_ID, Product_ID)

## Procedure
1. Create the unnormalized Sales table.
2. Insert sample sales records.
3. Identify functional dependencies.
4. Convert UNF into 1NF by storing one product per row.
5. Convert 1NF into 2NF by separating sale-level and product-level details.
6. Convert 2NF into 3NF by creating Customer, Salesperson, Product, Sale and Sale_Item tables.
7. Verify BCNF using functional dependencies.
8. Verify lossless join using SQL queries.
9. Verify dependency preservation.

## Expected Output
- Sales_UNF table containing repeating product attributes.
- Sales_1NF table containing one product per row.
- Sale_2NF and Sale_Item_2NF tables.
- Normalized Customer, Salesperson, Product, Sale and Sale_Item tables.
- Successful verification of functional dependencies.
- Lossless join verification showing original and reconstructed row counts.
- Dependency violation checks.

## Result
The denormalized Sales table is normalized from UNF to 1NF, 2NF, 3NF and BCNF, and verification queries are executed successfully.

## Conclusion
This experiment demonstrates database normalization using functional dependencies. It helps reduce data redundancy, improve data consistency and maintain proper relationships between database tables.

## SQL Source File
- Experiment_07.sql — Contains the complete SQL implementation of database normalization.
