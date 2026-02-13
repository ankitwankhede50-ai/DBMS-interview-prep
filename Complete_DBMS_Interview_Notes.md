# Complete DBMS Interview Preparation Notes

## 1. What is DBMS?

A Database Management System (DBMS) is software that manages databases.\
It handles storing, retrieving, organizing data while ensuring:

-   Security
-   Consistency
-   Concurrency control
-   Backup & recovery

Examples: - MySQL - PostgreSQL - Oracle - SQL Server

DBMS acts as a middle layer between applications and raw data files.

------------------------------------------------------------------------

## 2. Database vs DBMS

  Database                  DBMS
  ------------------------- --------------------------------------
  Collection of data        Software that manages data
  Stores tables & records   Provides tools to interact with data
  Like a library            Like the librarian system

------------------------------------------------------------------------

## 3. ACID Properties

ACID ensures reliable transactions.

### Atomicity

All operations succeed or fail together.

### Consistency

Database remains valid after transaction.

### Isolation

Concurrent transactions don't interfere.

### Durability

Committed changes survive crashes.

Example: Bank money transfer.

------------------------------------------------------------------------

## 4. Types of Keys

-   Primary Key
-   Foreign Key
-   Candidate Key
-   Composite Key
-   Unique Key

------------------------------------------------------------------------

## 5. Normalization

### 1NF

Atomic values only.

### 2NF

No partial dependency.

### 3NF

No transitive dependency.

Purpose: - Reduce redundancy - Prevent anomalies

------------------------------------------------------------------------

## 6. DELETE vs TRUNCATE vs DROP

DELETE → Removes specific rows\
TRUNCATE → Removes all rows (fast)\
DROP → Removes entire table

------------------------------------------------------------------------

## 7. INNER JOIN vs OUTER JOIN

INNER JOIN → Only matching rows\
LEFT JOIN → All left + matching right\
RIGHT JOIN → All right + matching left\
FULL JOIN → All rows from both

------------------------------------------------------------------------

## 8. Index

Improves search performance.

Pros: - Faster SELECT

Cons: - Slower INSERT/UPDATE/DELETE

Types: - Clustered - Non-clustered - Composite - Unique - Partial

------------------------------------------------------------------------

## 9. View

Virtual table created from query.\
Does not store data physically.

------------------------------------------------------------------------

## 10. Stored Procedure

Precompiled SQL stored in DB.

Advantages: - Faster execution - Reduced network traffic - Security

------------------------------------------------------------------------

# Intermediate Topics

## 11. Transactions & Isolation Levels

-   READ UNCOMMITTED
-   READ COMMITTED
-   REPEATABLE READ
-   SERIALIZABLE

------------------------------------------------------------------------

## 12. Partitioning

Types: - Horizontal - Vertical - Range - Hash

Benefits: - Faster queries - Better maintenance

------------------------------------------------------------------------

## 13. UNION vs UNION ALL

UNION → Removes duplicates\
UNION ALL → Keeps duplicates (faster)

------------------------------------------------------------------------

## 14. Deadlocks

Occurs when transactions wait for each other.

Prevention: - Access tables in same order - Keep transactions short -
Retry logic

------------------------------------------------------------------------

## 15. Constraints

-   PRIMARY KEY
-   FOREIGN KEY
-   UNIQUE
-   NOT NULL
-   CHECK

------------------------------------------------------------------------

## 16. Replication

Types: - Master-Slave - Master-Master - Synchronous - Asynchronous

------------------------------------------------------------------------

## 17. Triggers

Auto-execute on: - INSERT - UPDATE - DELETE

Use carefully.

------------------------------------------------------------------------

# Advanced Topics

## 18. Sharding

Splitting database horizontally across servers.

Pros: - Scalability - Fault isolation

Cons: - Complex logic - No cross-shard transactions

------------------------------------------------------------------------

## 19. CAP Theorem

You can guarantee only two:

-   Consistency
-   Availability
-   Partition Tolerance

------------------------------------------------------------------------

## 20. MVCC

Multi-Version Concurrency Control.

-   Readers don't block writers
-   Writers don't block readers

------------------------------------------------------------------------

## 21. Materialized View

Physically stores query result.

Good for: - Reporting - Dashboards

------------------------------------------------------------------------

## 22. Optimistic vs Pessimistic Locking

Pessimistic → Lock first\
Optimistic → Check version before commit

------------------------------------------------------------------------

## 23. Denormalization

Adding redundancy for performance.

Use when: - Read-heavy systems - Avoid expensive joins

------------------------------------------------------------------------

## 24. High Availability & Disaster Recovery

-   Replication
-   Backups
-   Failover testing
-   Monitoring

------------------------------------------------------------------------

## 25. Connection Pooling

Reuses database connections.

Benefits: - Faster response - Reduced DB load

------------------------------------------------------------------------

# Behavioral & Scenario Questions

-   Query optimization approach
-   Explaining DB concepts to non-technical stakeholders
-   Handling production outages
-   Designing e-commerce schema
-   Data migration challenges
-   Conflict resolution in DB design
-   Handling tight deadlines
-   Troubleshooting intermittent issues
-   Secure DB access management
-   Investigating data inconsistency

------------------------------------------------------------------------

# Preparation Tips

-   Practice SQL on real datasets
-   Use EXPLAIN / EXPLAIN ANALYZE
-   Set up local DB (MySQL/PostgreSQL)
-   Solve real performance problems
-   Understand execution plans deeply

------------------------------------------------------------------------

END OF DBMS NOTES
