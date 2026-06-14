# Unit III: Introduction to SQL

## 3. Introduction to SQL (Structured Query Language)

SQL (Structured Query Language) is a standard language used to communicate with relational database management systems (RDBMS).

SQL is used for:
- Creating databases
- Creating tables
- Inserting data
- Updating data
- Retrieving data
- Deleting data
- Controlling access

Examples of RDBMS using SQL:
- MySQL
- Oracle Database
- PostgreSQL
- Microsoft SQL Server


---

# 3.1 Overview of SQL Query Language

SQL provides commands to interact with relational databases.

SQL commands are divided into different categories:


## 1. Data Definition Language (DDL)

DDL is used to define database structures.

Commands:

### CREATE

Creates a new database object.

Example:

```sql
CREATE TABLE Student(
Student_ID INT,
Name VARCHAR(50),
Course VARCHAR(50)
);
```


### ALTER

Used to modify an existing table.

Example:

```sql
ALTER TABLE Student
ADD Age INT;
```


### DROP

Deletes a database object.

Example:

```sql
DROP TABLE Student;
```


---

## 2. Data Manipulation Language (DML)

DML is used to manipulate data.

Commands:

- INSERT
- UPDATE
- DELETE


Example:

```sql
INSERT INTO Student
VALUES(101,'Sonam','CS');
```


---

## 3. Data Query Language (DQL)

Used to retrieve information.

Command:

SELECT


Example:

```sql
SELECT *
FROM Student;
```


---

## 4. Data Control Language (DCL)

Controls database permissions.

Commands:

GRANT
REVOKE


Example:

```sql
GRANT SELECT
ON Student
TO User1;
```


---

## 5. Transaction Control Language (TCL)

Controls transactions.

Commands:

- COMMIT
- ROLLBACK


Example:

```sql
COMMIT;
```


---

# 3.2 SQL Data Definition

Data Definition Language defines the structure of a database.


## Creating Database

Example:

```sql
CREATE DATABASE University;
```


## Creating Table

Example:

```sql
CREATE TABLE Student(
ID INT PRIMARY KEY,
Name VARCHAR(30),
Department VARCHAR(20)
);
```


## Constraints

Constraints maintain data accuracy.


## PRIMARY KEY

Uniquely identifies records.

Example:

```sql
ID INT PRIMARY KEY
```


## FOREIGN KEY

Creates relationship between tables.

Example:

```sql
FOREIGN KEY(Dept_ID)
REFERENCES Department(Dept_ID)
```


## NOT NULL

Prevents empty values.

Example:

```sql
Name VARCHAR(20) NOT NULL
```


## UNIQUE

Ensures unique values.

Example:

```sql
Email VARCHAR(50) UNIQUE
```


## CHECK

Restricts values.

Example:

```sql
Age INT CHECK(Age>=18)
```


## DEFAULT

Provides default value.

Example:

```sql
Country VARCHAR(20)
DEFAULT 'Bhutan'
```


---

# 3.3 Basic Structure of SQL Queries

The basic SQL query structure is:

```sql
SELECT column_name
FROM table_name
WHERE condition;
```


Example:

```sql
SELECT Name
FROM Student
WHERE Department='CS';
```


## SELECT Clause

Specifies columns to display.

Example:

```sql
SELECT Name, Age
FROM Student;
```


## FROM Clause

Specifies the table.

Example:

```sql
FROM Student
```


## WHERE Clause

Filters records.

Example:

```sql
SELECT *
FROM Student
WHERE Age>20;
```


## DISTINCT Keyword

Removes duplicate values.

Example:

```sql
SELECT DISTINCT Department
FROM Student;
```


## ORDER BY

Sorts the result.

Ascending:

```sql
SELECT *
FROM Student
ORDER BY Name ASC;
```


Descending:

```sql
SELECT *
FROM Student
ORDER BY Name DESC;
```


---

# 3.4 Additional Basic Operations


## Rename Operation (AS)

Used to give temporary names.

Example:

```sql
SELECT Name AS Student_Name
FROM Student;
```


## String Operations

Searching text values.

Example:

```sql
SELECT *
FROM Student
WHERE Name LIKE 'S%';
```


Meaning:

Find names starting with S.


## Comparison Operators

Operators:

- =
- >
- <
- >=
- <=
- <>


Example:

```sql
SELECT *
FROM Student
WHERE Age>=18;
```


## Logical Operators

AND:

Both conditions must be true.

Example:

```sql
WHERE Age>18 AND Department='CS'
```


OR:

Any condition true.

Example:

```sql
WHERE Department='CS'
OR Department='IT'
```


NOT:

Reverses condition.

Example:

```sql
WHERE NOT Department='CS'
```


---

# 3.5 Set Operations

Set operations combine results of multiple queries.

## UNION

Combines two results and removes duplicates.


Example:

```sql
SELECT Name
FROM Student1

UNION

SELECT Name
FROM Student2;
```


## UNION ALL

Combines results including duplicates.


## INTERSECT

Returns common records.

Example:

```sql
SELECT Name
FROM Student1

INTERSECT

SELECT Name
FROM Student2;
```


## EXCEPT

Returns records from first query but not second.


Example:

```sql
SELECT Name
FROM Student1

EXCEPT

SELECT Name
FROM Student2;
```


Requirements:

- Same number of columns
- Same compatible data types


---

# 3.6 Null Values

NULL represents missing or unknown data.

NULL is different from:

- Zero
- Empty string


Example:

Student table:

| ID | Name | Phone |
|----|------|-------|
|101|John|NULL|


## Checking NULL Values


Correct:

```sql
SELECT *
FROM Student
WHERE Phone IS NULL;
```


Not correct:

```sql
WHERE Phone=NULL;
```


## IS NOT NULL

Finds available values.

Example:

```sql
SELECT *
FROM Student
WHERE Phone IS NOT NULL;
```


---

# 3.7 Aggregate Functions

Aggregate functions perform calculations on groups of records.


## COUNT()

Counts records.

Example:

```sql
SELECT COUNT(*)
FROM Student;
```


## SUM()

Calculates total.

Example:

```sql
SELECT SUM(Salary)
FROM Employee;
```


## AVG()

Calculates average.

Example:

```sql
SELECT AVG(Marks)
FROM Student;
```


## MAX()

Finds maximum value.

Example:

```sql
SELECT MAX(Marks)
FROM Student;
```


## MIN()

Finds minimum value.

Example:

```sql
SELECT MIN(Marks)
FROM Student;
```


---

# GROUP BY

Groups rows with same values.


Example:

```sql
SELECT Department, COUNT(*)
FROM Student
GROUP BY Department;
```


---

# HAVING

Filters groups.


Example:

```sql
SELECT Department, COUNT(*)
FROM Student
GROUP BY Department
HAVING COUNT(*)>5;
```


Difference:

WHERE:
- Filters rows

HAVING:
- Filters groups


---

# 3.8 Nested Subqueries

A subquery is a query inside another query.

The inner query executes first.


Example:

Find students having maximum marks.


```sql
SELECT Name
FROM Student
WHERE Marks =
(
SELECT MAX(Marks)
FROM Student
);
```


## Types of Subqueries


## Single Row Subquery

Returns one value.


Example:

```sql
WHERE Salary =
(SELECT MAX(Salary)
FROM Employee)
```


## Multiple Row Subquery

Returns multiple values.


Example:

```sql
WHERE Dept_ID IN
(
SELECT Dept_ID
FROM Department
);
```


## Correlated Subquery

Inner query depends on outer query.


Example:

```sql
SELECT Name
FROM Employee E
WHERE Salary >
(
SELECT AVG(Salary)
FROM Employee
WHERE Department=E.Department
);
```


---

# 3.9 Modification of the Database

Database modification means changing stored data.


## INSERT

Adds new records.


Example:

```sql
INSERT INTO Student
VALUES(101,'Sonam','CS');
```


## UPDATE

Changes existing records.


Example:

```sql
UPDATE Student
SET Department='IT'
WHERE ID=101;
```


## DELETE

Removes records.


Example:

```sql
DELETE FROM Student
WHERE ID=101;
```


## TRUNCATE

Removes all records but keeps table structure.


Example:

```sql
TRUNCATE TABLE Student;
```


## DROP

Deletes complete table.


Example:

```sql
DROP TABLE Student;
```


---

# SQL Query Execution Order

SQL logically executes in the following order:

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. ORDER BY


Example:

```sql
SELECT Department, COUNT(*)
FROM Student
WHERE Age>18
GROUP BY Department
HAVING COUNT(*)>2
ORDER BY Department;
```


---

# Unit III Summary

SQL is the standard language used for managing relational databases. It provides commands for defining database structures, retrieving information, modifying data, controlling access, and managing transactions. SQL supports advanced operations like joins, aggregation, subqueries, and set operations, making it powerful for database management.