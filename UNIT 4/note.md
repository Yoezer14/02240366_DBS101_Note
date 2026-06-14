# Unit IV: Intermediate and Advanced SQL

## 4. Introduction to Intermediate and Advanced SQL

Intermediate and Advanced SQL provides powerful features for managing complex databases.

It includes:
- Combining multiple tables
- Creating virtual tables
- Managing transactions
- Enforcing data integrity
- Controlling user access
- Creating reusable database programs
- Automating database actions


---

# 4.1 Join Expressions

A JOIN combines data from two or more tables based on a related column.

Joins are used when data is distributed across multiple tables.


Example Tables:

Student

| Student_ID | Name | Dept_ID |
|------------|------|---------|
|101|Sonam|1|


Department

| Dept_ID | Dept_Name |
|---------|-----------|
|1|Computer Science|


---

# 1. Inner Join

Returns only matching records from both tables.


Syntax:

```sql
SELECT columns
FROM Table1
INNER JOIN Table2
ON Table1.column = Table2.column;
```


Example:

```sql
SELECT Student.Name, Department.Dept_Name
FROM Student
INNER JOIN Department
ON Student.Dept_ID = Department.Dept_ID;
```


---

# 2. Left Outer Join

Returns all records from the left table and matching records from the right table.


Example:

```sql
SELECT *
FROM Student
LEFT JOIN Department
ON Student.Dept_ID=Department.Dept_ID;
```


---

# 3. Right Outer Join

Returns all records from the right table and matching records from the left table.


Example:

```sql
SELECT *
FROM Student
RIGHT JOIN Department
ON Student.Dept_ID=Department.Dept_ID;
```


---

# 4. Full Outer Join

Returns all records from both tables.


Example:

```sql
SELECT *
FROM Student
FULL OUTER JOIN Department
ON Student.Dept_ID=Department.Dept_ID;
```


---

# 5. Natural Join

Automatically joins tables using columns with same names.


Example:

```sql
SELECT *
FROM Student
NATURAL JOIN Department;
```


---

# 4.2 Views

A view is a virtual table created from an SQL query.

A view does not store data physically; it stores the query definition.


## Creating a View


Syntax:

```sql
CREATE VIEW view_name AS
SELECT column
FROM table;
```


Example:

```sql
CREATE VIEW Student_View AS
SELECT Name, Department
FROM Student;
```


## Advantages of Views

- Improves security
- Simplifies complex queries
- Provides data abstraction
- Allows customized user views


## Using a View

```sql
SELECT *
FROM Student_View;
```


## Deleting a View

```sql
DROP VIEW Student_View;
```


---

# 4.3 Transactions

A transaction is a collection of database operations that are treated as one logical unit.


Example:

Bank transfer:

1. Deduct money from account A
2. Add money to account B


Both operations must complete successfully.


---

# Transaction States

## Active

Transaction is executing.


## Partially Committed

Final operation completed.


## Committed

Changes are permanently stored.


## Failed

Transaction cannot continue.


## Rolled Back

Changes are cancelled.


---

# Transaction Control Commands


## COMMIT

Permanently saves changes.


Example:

```sql
COMMIT;
```


## ROLLBACK

Undo changes.


Example:

```sql
ROLLBACK;
```


## SAVEPOINT

Creates a temporary checkpoint.


Example:

```sql
SAVEPOINT point1;
```


---

# ACID Properties

## Atomicity

Transaction executes completely or not at all.


## Consistency

Database remains valid before and after transaction.


## Isolation

Transactions do not interfere with each other.


## Durability

Committed changes remain permanently.


---

# 4.4 Integrity Constraints

Integrity constraints maintain accuracy and consistency of data.


## 1. Domain Constraint

Ensures attribute values belong to a valid domain.


Example:

Age must be an integer.


---

## 2. NOT NULL Constraint

Prevents empty values.


Example:

```sql
Name VARCHAR(20) NOT NULL
```


---

## 3. UNIQUE Constraint

Ensures values are different.


Example:

```sql
Email VARCHAR(50) UNIQUE
```


---

## 4. PRIMARY KEY Constraint

Uniquely identifies each record.


Example:

```sql
ID INT PRIMARY KEY
```


---

## 5. FOREIGN KEY Constraint

Maintains relationship between tables.


Example:

```sql
FOREIGN KEY(Dept_ID)
REFERENCES Department(Dept_ID)
```


---

## 6. CHECK Constraint

Restricts values.


Example:

```sql
Age INT CHECK(Age>=18)
```


---

# 4.5 SQL Data Types and Schemas

Data types define the type of values stored in columns.


## Numeric Data Types

### INTEGER

Stores whole numbers.

Example:

```sql
Age INT;
```


### DECIMAL

Stores exact decimal values.

Example:

```sql
Salary DECIMAL(10,2);
```


---

## Character Data Types


### CHAR

Fixed length string.


Example:

```sql
Gender CHAR(1);
```


### VARCHAR

Variable length string.


Example:

```sql
Name VARCHAR(50);
```


---

## Date and Time Types


DATE

Stores date values.


Example:

```sql
DOB DATE;
```


TIME

Stores time.


---

## Boolean Type

Stores TRUE or FALSE values.


---

# Schema

A schema is the logical structure of a database.


A schema contains:

- Tables
- Views
- Constraints
- Relationships


Example:

```sql
CREATE SCHEMA University;
```


---

# 4.6 Index Definition in SQL

An index is a database object used to improve query performance.

It allows faster searching of records.


## Creating Index


Syntax:

```sql
CREATE INDEX index_name
ON table(column);
```


Example:

```sql
CREATE INDEX Student_Index
ON Student(Student_ID);
```


---

# Types of Indexes


## Single Column Index

Created on one column.


## Composite Index

Created on multiple columns.


Example:

```sql
CREATE INDEX Index1
ON Student(Name,Age);
```


## Unique Index

Prevents duplicate values.


---

# Advantages of Index

- Faster searching
- Improved query performance


Disadvantages:

- Requires storage
- Slows insert/update operations


---

# 4.7 Authorization

Authorization controls what users are allowed to do in a database.


Types of privileges:

- SELECT
- INSERT
- UPDATE
- DELETE


---

# GRANT Command

Provides permission.


Example:

```sql
GRANT SELECT
ON Student
TO User1;
```


---

# REVOKE Command

Removes permission.


Example:

```sql
REVOKE SELECT
ON Student
FROM User1;
```


---

# Roles

A role is a collection of privileges.


Example:

```sql
CREATE ROLE Manager;
```


---

# 4.8 Accessing SQL from a Programming Language

Applications communicate with databases using programming interfaces.


Common methods:

- Embedded SQL
- JDBC
- ODBC
- APIs


---

# Embedded SQL

SQL statements are written inside programming languages.


Example:

```c
EXEC SQL
SELECT Name
FROM Student;
```


---

# JDBC (Java Database Connectivity)

Allows Java programs to connect with databases.


Steps:

1. Load driver
2. Create connection
3. Execute SQL
4. Process result
5. Close connection


---

# ODBC (Open Database Connectivity)

Standard interface for connecting applications with databases.


---

# 4.9 Functions and Stored Procedures

## Functions

A function performs a task and returns a value.


Example:

```sql
CREATE FUNCTION Total()
RETURNS INT
BEGIN
RETURN 100;
END;
```


Advantages:

- Reusable code
- Reduces repetition


---

# Stored Procedures

A stored procedure is a collection of SQL statements stored in the database.


Example:

```sql
CREATE PROCEDURE GetStudents()
BEGIN
SELECT *
FROM Student;
END;
```


Advantages:

- Faster execution
- Better security
- Easy maintenance


---

# Difference Between Function and Procedure


Function:
- Returns value
- Can be used inside queries


Procedure:
- May not return value
- Called separately


---

# 4.10 Triggers

A trigger is automatically executed when a specified event occurs.


Events:

- INSERT
- UPDATE
- DELETE


Example:

```sql
CREATE TRIGGER Update_Log
AFTER INSERT
ON Student
FOR EACH ROW
BEGIN
INSERT INTO Log VALUES('New Student Added');
END;
```


---

# Types of Triggers


## BEFORE Trigger

Executes before operation.


## AFTER Trigger

Executes after operation.


---

# Uses of Triggers

- Maintaining logs
- Automatic updates
- Security checks
- Enforcing rules


---

# 4.11 Recursive Queries

Recursive queries are queries that refer to themselves.

They are useful for hierarchical data.


Examples:

- Employee-manager relationships
- Organization structures
- File systems


SQL uses:

WITH RECURSIVE


Example:

```sql
WITH RECURSIVE EmployeeTree AS
(
SELECT Employee_ID
FROM Employee
WHERE Manager_ID IS NULL

UNION ALL

SELECT Employee_ID
FROM EmployeeTree
JOIN Employee
ON EmployeeTree.Employee_ID =
Employee.Manager_ID
)
SELECT *
FROM EmployeeTree;
```


---

# 4.12 Advanced Aggregation Features


Advanced aggregation provides complex data analysis.


## GROUP BY

Groups similar records.


Example:

```sql
SELECT Department, COUNT(*)
FROM Student
GROUP BY Department;
```


---

# ROLLUP

Creates subtotals and grand totals.


Example:

```sql
SELECT Department, SUM(Salary)
FROM Employee
GROUP BY ROLLUP(Department);
```


---

# CUBE

Creates summaries for all possible combinations.


Example:

```sql
SELECT Department, Job,
SUM(Salary)
FROM Employee
GROUP BY CUBE(Department,Job);
```


---

# GROUPING SETS

Allows multiple grouping operations.


Example:

```sql
SELECT Department, SUM(Salary)
FROM Employee
GROUP BY GROUPING SETS
(Department,());
```


---

# Unit IV Summary

Intermediate and Advanced SQL provides powerful database management features. Joins combine multiple tables, views provide abstraction, transactions maintain reliability through ACID properties, and constraints ensure data integrity. Advanced features such as procedures, triggers, recursive queries, and aggregation improve database performance and automation.