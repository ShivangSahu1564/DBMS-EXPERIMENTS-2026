# Experiment 8: Transactions and Concurrency Control

## Aim
To implement banking-style transactions using BEGIN, COMMIT, ROLLBACK and SAVEPOINT, simulate partial transaction failures, and demonstrate isolation levels and concurrency anomalies using two database sessions.

## Software Requirements
- MySQL 8.0+
- MySQL Workbench

## Concepts Covered
- Database Transactions
- START TRANSACTION
- COMMIT
- ROLLBACK
- SAVEPOINT
- Transaction Isolation Levels
- Dirty Read
- Non-Repeatable Read
- Phantom Read
- Concurrency Control

## Database Tables
1. **Bank_Account:** Stores account ID, account holder name and account balance.
2. **Transaction_Log:** Stores transaction ID, sender account, receiver account, amount and transaction time.

## Procedure
1. Create the Experiment8 database.
2. Create Bank_Account and Transaction_Log tables.
3. Insert three sample bank accounts with initial balances.
4. Perform a successful money transfer using START TRANSACTION and COMMIT.
5. Simulate a failed transfer and undo the changes using ROLLBACK.
6. Use SAVEPOINT to demonstrate partial rollback.
7. Demonstrate a Dirty Read using two database sessions.
8. Demonstrate a Non-Repeatable Read using two database sessions.
9. Demonstrate a Phantom Read using two database sessions.
10. Set and verify different transaction isolation levels.

## Expected Output
- Initial bank account balances are displayed.
- Successful money transfer is permanently saved using COMMIT.
- Failed transaction changes are reversed using ROLLBACK.
- SAVEPOINT allows partial rollback within a transaction.
- Dirty Read, Non-Repeatable Read and Phantom Read demonstrations show concurrency behavior.
- Transaction isolation levels are displayed successfully.

## Result
Database transaction operations are successfully demonstrated using COMMIT, ROLLBACK, SAVEPOINT and transaction isolation levels.

## Conclusion
This experiment demonstrates how database transactions maintain data consistency and reliability. It also explains how concurrency control and isolation levels manage simultaneous database operations.

## SQL Source File
- Experiment_08.sql — Contains the complete SQL implementation of transactions and concurrency control.

## Note
Concurrency anomaly demonstrations require two separate database sessions. Execute the Session 1 and Session 2 queries in the specified order.
