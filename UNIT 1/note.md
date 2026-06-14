# Unit I: Introduction to Database Systems

## 1. Introduction to Database Systems

A Database System is a collection of related data along with software that allows users to store, retrieve, update, and manage information efficiently. A Database Management System (DBMS) acts as an interface between users and the database.

A database system provides:
- Efficient data storage
- Fast data retrieval
- Data security
- Data consistency
- Data sharing
- Backup and recovery mechanisms

Examples of DBMS:
- MySQL
- Oracle Database
- PostgreSQL
- Microsoft SQL Server
- MongoDB


---

# 1.1 View of Data

A database system hides the complexity of data storage from users through **data abstraction**. Data abstraction allows users to interact with databases without knowing how data is physically stored.

## Levels of Data Abstraction

## 1. Physical Level (Internal Level)

The physical level describes how data is stored in the storage device.

It includes:
- File organization
- Storage structures
- Indexing methods
- Data compression techniques

Example:
How student records are stored in hard disk blocks.


## 2. Logical Level (Conceptual Level)

The logical level describes what data is stored and the relationships between data.

It includes:
- Tables
- Attributes
- Relationships
- Constraints

Example:

Student Table:

| Student_ID | Name | Course |
|------------|------|--------|
| 101 | Sonam | BCA |


## 3. View Level (External Level)

The view level describes only the part of database required by a specific user.

Different users can have different views.

Example:
- Student can view marks
- Teacher can view student records
- Accountant can view payment details


## Advantages of Data Abstraction

- Reduces complexity
- Improves security
- Provides data independence
- Makes database management easier


---

# 1.2 Purpose of Database Systems

The main purpose of a database system is to manage data efficiently and provide reliable access to information.

## Major Objectives:

## 1. Data Storage

DBMS provides a structured method to store large amounts of information.

Example:
Storing millions of customer records in a banking system.


## 2. Data Retrieval

Users can quickly search and retrieve required information.

Example:

Finding a customer's account details.


## 3. Data Manipulation

DBMS allows users to:
- Insert data
- Update data
- Delete data


## 4. Data Security

Database systems provide authorization and access control.

Example:
Only administrators can modify database structure.


## 5. Data Integrity

Maintains accuracy and consistency of data using constraints.

Example:
Student ID cannot have duplicate values.


## 6. Data Independence

Changes in database structure do not affect application programs.

Types:
- Physical data independence
- Logical data independence


## 7. Backup and Recovery

DBMS provides mechanisms to recover data after system failure.


---

# 1.3 History of Database Systems

Database systems evolved through several generations.

## 1. File Processing System

Early systems stored data in separate files.

Problems:
- Data redundancy
- Data inconsistency
- Difficult data sharing
- Poor security


## 2. Hierarchical Database Model

Data was organized in a tree structure.

Features:
- Parent-child relationship
- One-to-many relationship

Example:

University
|
Students
|
Courses


Limitations:
- Complex relationships were difficult


## 3. Network Database Model

Data was organized as a graph structure.

Features:
- Supports many-to-many relationships
- Uses links between records


## 4. Relational Database Model

Introduced by E.F. Codd.

Data is stored in tables consisting of:
- Rows (Tuples)
- Columns (Attributes)

Features:
- Simple structure
- Uses SQL
- Supports relationships

Examples:
- Oracle
- MySQL


## 5. Object-Oriented Database

Stores data as objects.

Features:
- Supports classes
- Encapsulation
- Inheritance


## 6. NoSQL Databases

Designed for large-scale and unstructured data.

Types:
- Document databases
- Key-value databases
- Graph databases

Example:
MongoDB


---

# 1.4 Database-System Applications

Database systems are used in many real-world applications.

## Banking Systems

Used for:
- Customer accounts
- Transactions
- Loans
- Online banking


## Education Systems

Used for:
- Student records
- Course registration
- Examination management


## Healthcare Systems

Used for:
- Patient information
- Medical history
- Hospital management


## E-Commerce Systems

Used for:
- Product information
- Customer orders
- Payments


## Airline Reservation Systems

Used for:
- Flight schedules
- Ticket booking
- Passenger records


## Social Media Applications

Used for:
- User profiles
- Posts
- Messages
- Connections


---

# 1.5 Database Languages

Database languages allow users to communicate with databases.

## 1. Data Definition Language (DDL)

DDL is used to define database structure.

Commands:

CREATE
- Creates database objects

ALTER
- Modifies database structure

DROP
- Removes database objects


Example:

```sql
CREATE TABLE Student(
ID INT,
Name VARCHAR(50)
);
```


## 2. Data Manipulation Language (DML)

Used to modify database records.

Commands:

INSERT
- Add new records

UPDATE
- Modify existing records

DELETE
- Remove records


Example:

```sql
INSERT INTO Student VALUES(1,'John');
```


## 3. Data Query Language (DQL)

Used to retrieve information.

Command:

SELECT


Example:

```sql
SELECT * FROM Student;
```


## 4. Data Control Language (DCL)

Controls user permissions.

Commands:

GRANT
REVOKE


## 5. Transaction Control Language (TCL)

Controls transactions.

Commands:

COMMIT
ROLLBACK


---

# 1.6 Database Design

Database design is the process of creating an efficient database structure.

## Stages of Database Design


## 1. Requirement Analysis

Collect information about:
- User needs
- Data requirements
- System objectives


## 2. Conceptual Design

Creates a high-level database model.

Tool:
Entity Relationship (ER) Diagram


## 3. Logical Design

Converts conceptual design into relational tables.

Includes:
- Tables
- Keys
- Relationships


## 4. Physical Design

Determines:
- Storage methods
- Indexes
- File organization


## Good Database Design Characteristics

- Minimal data redundancy
- Data consistency
- High performance
- Security
- Scalability


---

# 1.7 Database Engine

Database engine is the main component of DBMS responsible for processing database operations.

## Functions of Database Engine


## Storage Manager

Responsible for:
- Storing data
- Retrieving data
- Managing files


## Query Processor

Responsible for:
- Understanding SQL queries
- Optimizing queries
- Executing queries


## Transaction Manager

Ensures:
- Correct execution
- Data consistency
- Concurrency control


## Recovery Manager

Handles:
- System failures
- Data restoration


## Security Manager

Controls:
- User authentication
- Permissions


---

# 1.8 Database and Application Architecture

Database architecture defines how applications communicate with databases.


## 1-Tier Architecture

User directly interacts with database.

Example:

User → Database


Advantages:
- Simple
- Easy development

Disadvantage:
- Less security


---

## 2-Tier Architecture

Client application communicates directly with database server.


Structure:

Client Application

↓

Database Server


Example:
Desktop application connected to MySQL.


Advantages:
- Better than 1-tier
- Faster communication


---

## 3-Tier Architecture

Most common modern architecture.


Structure:

User Interface

↓

Application Server

↓

Database Server


Advantages:

- Better security
- Easy maintenance
- High scalability


Example:

Web applications.


---

# 1.9 Database Users and Administrators

Different users interact with database systems.


## 1. Database Administrator (DBA)

DBA manages the complete database system.

Responsibilities:

- Database security
- Backup and recovery
- Performance tuning
- User management
- Database maintenance


## 2. Database Designers

Responsible for designing database structure.

Tasks:

- Creating schemas
- Defining relationships
- Setting constraints


## 3. Application Programmers

Develop programs that access databases.

Examples:

- Web developers
- Software engineers


## 4. End Users

Users who interact with database applications.


Types:

### Casual Users

Access database occasionally.


### Naive Users

Use predefined applications.

Example:
Bank customers


### Specialized Users

Create advanced database applications.


---

# Unit Summary

A database system provides an organized way to store and manage data. DBMS provides abstraction, security, consistency, and efficient data access. Database technology evolved from file systems to relational and modern NoSQL databases. Database design, database engines, architecture, and database users work together to create reliable information systems.