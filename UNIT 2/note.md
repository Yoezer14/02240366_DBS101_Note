# Unit II: Database Design

## 2. Introduction to Database Design

Database design is the process of creating a logical and efficient structure for storing, organizing, and managing data in a database system.

A good database design ensures:
- Data consistency
- Data integrity
- Minimum redundancy
- Easy data access
- Better performance
- Security

Database design mainly focuses on identifying:
- Data requirements
- Entities
- Relationships
- Attributes
- Constraints


---

# 2.1 Overview of the Design Process

Database design follows several steps to convert real-world requirements into a database system.

## 1. Requirement Collection and Analysis

The first step is understanding user requirements.

Activities:
- Collect information from users
- Identify data needs
- Understand system requirements

Example:

University system requirements:
- Student details
- Course information
- Exam records


## 2. Conceptual Design

Creates a high-level model of the database.

Main tool:

Entity Relationship (ER) Model

It identifies:
- Entities
- Attributes
- Relationships


## 3. Logical Design

Converts conceptual design into database tables.

Includes:
- Relations
- Primary keys
- Foreign keys


## 4. Schema Refinement

Improves database structure by removing:
- Redundant data
- Data anomalies


## 5. Physical Design

Defines how data will be stored.

Includes:
- File organization
- Indexing
- Storage methods


## 6. Implementation

The database is created using DBMS software.


---

# 2.2 Relational Modeling

Relational modeling represents data using tables called relations.

A relational database consists of:

- Tables
- Rows
- Columns


## Relation

A relation is a table containing data.

Example:

Student Table:

| Student_ID | Name | Course |
|------------|------|--------|
| 101 | Sonam | CS |


## Tuple

A row in a relation is called a tuple.

Example:

(101, Sonam, CS)


## Attribute

A column in a relation is called an attribute.

Example:

Student_ID, Name, Course


## Domain

The set of possible values for an attribute.

Example:

Age domain:
0 to 100


## Relational Model Properties

- Each table has a unique name
- Each cell contains a single value
- No duplicate rows
- Order of rows does not matter


---

# 2.3 The Entity-Relationship (ER) Model

The Entity Relationship Model is a conceptual database model used to represent real-world objects and relationships.

It uses:

- Entities
- Attributes
- Relationships


## Entity

An entity is a real-world object that can be uniquely identified.

Examples:

- Student
- Teacher
- Course


## Entity Set

A collection of similar entities.

Example:

All students in a university.


## Attributes

Attributes describe properties of entities.

Example:

Student:

- ID
- Name
- Address


## Relationship

Shows association between entities.

Example:

Student "enrolls in" Course


ER Diagram Symbols:

Entity:
Rectangle

Attribute:
Ellipse

Relationship:
Diamond


---

# 2.4 Complex Attributes

Attributes can have different structures.

## 1. Simple Attribute

Cannot be divided further.

Example:

Age

Name


## 2. Composite Attribute

Can be divided into smaller attributes.

Example:

Name:

- First Name
- Middle Name
- Last Name


Address:

- City
- State
- Country


## 3. Single-Valued Attribute

Contains one value.

Example:

Student ID


## 4. Multi-Valued Attribute

Can contain multiple values.

Example:

Phone numbers


Represented by double ellipse.


## 5. Derived Attribute

Calculated from another attribute.

Example:

Age derived from Date of Birth


---

# 2.5 Mapping Cardinalities

Cardinality defines the number of entities that can participate in a relationship.


## 1. One-to-One (1:1)

One entity is related to one entity.

Example:

Person → Passport


One person has one passport.


---

## 2. One-to-Many (1:N)

One entity relates to many entities.

Example:

Teacher → Students


One teacher teaches many students.


---

## 3. Many-to-One (N:1)

Many entities relate to one entity.

Example:

Students → Department


Many students belong to one department.


---

## 4. Many-to-Many (M:N)

Many entities relate to many entities.

Example:

Students ↔ Courses


A student can take many courses and a course has many students.


---

# 2.6 Primary Key

A primary key is an attribute or set of attributes that uniquely identifies each record in a table.


## Properties:

- Unique
- Cannot contain NULL values
- Identifies each tuple


Example:

Student Table:

| Student_ID | Name |
|---|---|
| 101 | John |


Student_ID is the primary key.


## Types of Keys

### Candidate Key

Possible attributes that can uniquely identify records.


### Primary Key

Selected candidate key.


### Foreign Key

Attribute that references another table's primary key.


Example:

Student table:

Student_ID


Enrollment table:

Student_ID (Foreign Key)


---

# 2.7 Removing Redundant Attributes in Entity Sets

Redundant attributes are unnecessary attributes that increase data duplication.

Removing redundancy improves:

- Storage efficiency
- Data consistency


Example:

Student Entity:

Student_ID
Name
Department_Name
Department_Address


Problem:

Department details repeat for many students.


Solution:

Separate tables:

Student:

Student_ID
Name
Department_ID


Department:

Department_ID
Department_Name
Address


---

# 2.8 Reducing E-R Diagrams to Relational Schemas

ER diagrams are converted into relational tables.

Rules:


## Strong Entity

Create a table containing all attributes.

Example:

Student:

Student_ID
Name


---

## Weak Entity

Create table including:

- Its attributes
- Owner entity primary key


---

## Relationship Mapping

For 1:1 relationship:

Combine tables or add foreign key.


For 1:N relationship:

Add primary key of "1" side as foreign key in "many" side.


For M:N relationship:

Create separate relation.

Example:

Student_Course:

Student_ID
Course_ID


---

# 2.9 Extended E-R Features (EER Model)

Extended ER model adds advanced concepts.


## 1. Specialization

Dividing an entity into subclasses.

Example:

Employee

↓


Teacher

Student


---

## 2. Generalization

Combining lower-level entities into higher-level entity.


Example:

Car
Bike

↓

Vehicle


---

## 3. Inheritance

Subclasses inherit properties of parent entity.


Example:

Employee:

Name
Salary


Teacher inherits:

Name
Salary


---

## 4. Aggregation

Treating relationship as an entity.

Used when relationships have their own attributes.


---

# 2.10 Entity-Relationship Design Issues

During ER design, several problems must be considered.


## 1. Entity vs Attribute

Decide whether something should be an entity or attribute.

Example:

Address can be:
- Attribute
- Separate entity


## 2. Entity vs Relationship

Some objects may be represented differently depending on requirements.


## 3. Binary vs Ternary Relationships

Binary:

Between two entities.

Example:

Student - Course


Ternary:

Between three entities.

Example:

Supplier supplies Product to Company


## 4. Placement of Attributes

Attributes should be attached to the correct entity or relationship.


---

# 2.11 Alternative Notations for Modeling Data

Different notations are used to represent database designs.


## Chen Notation

Uses:

- Rectangles for entities
- Ellipses for attributes
- Diamonds for relationships


## Crow's Foot Notation

Uses symbols to represent cardinality.

Example:

One-to-many represented using crow foot.


## UML Notation

Uses object-oriented modeling concepts.

Common in software engineering.


---

# 2.12 Other Aspects of Database Design


## Normalization

Process of organizing data to reduce redundancy.

Goals:

- Remove duplicate data
- Avoid anomalies


Types:

### First Normal Form (1NF)

- Atomic values
- No repeating groups


### Second Normal Form (2NF)

- 1NF + no partial dependency


### Third Normal Form (3NF)

- 2NF + no transitive dependency


---

## Indexing

Improves search performance.

Example:

Searching student records using Student_ID index.


---

## Security Design

Controls access to data.

Methods:

- Authentication
- Authorization


---

# 2.13 Atomicity, Consistency, Isolation and Durability (ACID)

ACID properties ensure reliable database transactions.


## 1. Atomicity

A transaction must be completed fully or not executed at all.

Example:

Bank transfer:

Money deducted → Money added

If failure occurs, operation is cancelled.


---

## 2. Consistency

A transaction must move database from one valid state to another.

Example:

Total bank balance remains correct.


---

## 3. Isolation

Multiple transactions running together should not affect each other.

Example:

Two users transferring money simultaneously.


---

## 4. Durability

Once a transaction is committed, changes are permanently stored.

Even after system failure.


---

# Unit II Summary

Database design transforms real-world requirements into a structured database system. ER modeling helps identify entities, attributes, and relationships. Relational modeling converts designs into tables using keys and constraints. Good design removes redundancy, improves performance, and maintains data integrity through concepts like normalization and ACID properties.