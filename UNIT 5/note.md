# Unit V: Relational Database Design

## 5. Introduction to Relational Database Design

Relational database design is the process of organizing data into relations (tables) in a way that reduces redundancy and improves data consistency.

The main goals of relational design are:

- Reduce data duplication
- Avoid update anomalies
- Maintain data integrity
- Improve database efficiency
- Provide better data organization


A good relational design ensures that:
- Each table represents a single concept
- Relationships between tables are clear
- Data dependencies are properly managed


---

# 5.1 Features of Good Relational Designs

A good relational database design should have the following features:


## 1. Minimal Data Redundancy

Redundancy means unnecessary repetition of data.

Example:

Student Table:

|ID|Name|Department|Department Head|
|-|-|-|-|
|1|John|CS|David|
|2|Sam|CS|David|

Department Head is repeated.

Solution:
Create separate Department table.


Benefits:
- Saves storage
- Prevents inconsistency


---

## 2. Avoid Update Anomalies

Anomalies occur due to poor database design.


### Insert Anomaly

Difficulty adding new data.

Example:

Cannot add a new department unless a student exists.


---

### Update Anomaly

Changing one value requires multiple updates.

Example:

Changing department name in many rows.


---

### Delete Anomaly

Deleting one record accidentally removes useful information.


Example:

Deleting last student removes department information.


---

## 3. Lossless Decomposition

After splitting tables, combining them should produce the original information.

A decomposition should not lose data.


---

## 4. Dependency Preservation

Functional dependencies should remain enforceable after decomposition.


---

## 5. Data Integrity

Ensures data remains accurate and consistent.

Maintained using:

- Keys
- Constraints
- Normalization


---

# 5.2 Decomposition Using Functional Dependencies

Decomposition is the process of dividing a relation into smaller relations.

The purpose is to remove redundancy.


Example:

Student_Course

|Student_ID|Student_Name|Course|Instructor|
|-|-|-|-|
|1|John|DBMS|Alex|
|2|Sam|DBMS|Alex|


Problem:
Instructor information repeats.


Decompose into:


Student:

Student_ID
Student_Name


Course:

Course
Instructor


---

## Functional Dependency (FD)

A functional dependency describes a relationship between attributes.


Notation:

```
A → B
```


Meaning:

Attribute A determines attribute B.


Example:

Student_ID → Student_Name


Because one Student_ID identifies one Student_Name.


---

# 5.3 Normal Forms

Normalization is the process of organizing data to reduce redundancy.


Main normal forms:

- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)
- Boyce-Codd Normal Form (BCNF)
- Fourth Normal Form (4NF)
- Fifth Normal Form (5NF)


---

# First Normal Form (1NF)

A relation is in 1NF if:

- All attributes contain atomic values
- No repeating groups exist


Example:

Not in 1NF:

|Student|Phone|
|-|-|
|John|123,456|


Convert to 1NF:


|Student|Phone|
|-|-|
|John|123|
|John|456|


---

# Second Normal Form (2NF)

A relation is in 2NF if:

- It is already in 1NF
- No partial dependency exists


Partial Dependency:

When a non-key attribute depends on part of a composite key.


Example:

Student_Course

(Student_ID, Course_ID, Student_Name)


Student_Name depends only on Student_ID.

Solution:

Separate tables.


---

# Third Normal Form (3NF)

A relation is in 3NF if:

- It is in 2NF
- No transitive dependency exists


Transitive Dependency:

A non-key attribute depends on another non-key attribute.


Example:

Student:

Student_ID
Department_ID
Department_Name


Student_ID → Department_ID

Department_ID → Department_Name


Remove dependency by separating tables.


---

# Boyce-Codd Normal Form (BCNF)

BCNF is stronger than 3NF.

A relation is in BCNF if:

For every functional dependency:

```
X → Y
```

X must be a super key.


BCNF removes more redundancy than 3NF.


---

# 5.4 Functional-Dependency Theory

Functional dependency theory studies relationships between attributes.


## Types of Functional Dependencies


## Trivial Functional Dependency

Dependency where right side is already part of left side.


Example:

(A,B) → A


---

## Non-Trivial Dependency

Right side is not part of left side.


Example:

A → B


---

## Fully Functional Dependency

An attribute depends on the entire key.


Example:

(Student_ID, Course_ID) → Grade


---

## Partial Dependency

Depends on part of a composite key.


Example:

(Student_ID, Course_ID) → Student_Name


---

## Transitive Dependency

Indirect dependency.


Example:

A → B

B → C

Therefore:

A → C


---

# Closure of Functional Dependency

Closure is the complete set of attributes determined by a set of attributes.


Example:

If:

A → B

B → C


Then:

A+ = {A,B,C}


---

# 5.5 Algorithms for Decomposition Using Functional Dependencies


## 1. Lossless Join Decomposition

A decomposition is lossless if joining decomposed tables gives original relation.


Example:

R(A,B,C)

Split into:

R1(A,B)

R2(B,C)


If joining R1 and R2 returns R, decomposition is lossless.


---

## 2. Dependency Preservation

Ensures all dependencies can still be checked after decomposition.


---

## 3. Synthesis Algorithm

Steps:

1. Find minimal cover of functional dependencies.
2. Create relation for each dependency.
3. Combine relations when necessary.
4. Ensure a candidate key exists.


---

## 4. Decomposition Algorithm

Used to convert relation into BCNF.

Steps:

1. Find violating dependency.
2. Split relation.
3. Repeat until BCNF achieved.


---

# 5.6 Decomposition Using Multivalued Dependencies


## Multivalued Dependency (MVD)

A multivalued dependency occurs when one attribute determines multiple independent values.


Notation:

```
X →→ Y
```


Example:

Student:

Student_ID
Hobby
Language


A student can have:

Multiple hobbies
Multiple languages


Hobby and language are independent.


---

## Fourth Normal Form (4NF)

A relation is in 4NF if:

- It is in BCNF
- No non-trivial multivalued dependency exists


Example:

Student_Hobby_Language


Decompose into:


Student_Hobby

Student_Language


---

# 5.7 More Normal Forms


## Fourth Normal Form (4NF)

Handles multivalued dependencies.


Example:

A student having many hobbies and many skills.


---

## Fifth Normal Form (5NF)

Also called Project-Join Normal Form.

Deals with join dependencies.


A relation is in 5NF when:

- It is already in 4NF
- Cannot be decomposed further without losing information


Used for complex relationships.


---

# Domain-Key Normal Form (DKNF)

A relation is in DKNF when all constraints are consequences of:

- Domain constraints
- Key constraints


It represents ideal database design.


---

# 5.8 Atomic Domains and First Normal Form


## Atomic Domain

An attribute value is atomic if it cannot be divided further.


Example:

Atomic:

Name = "John"


Non-atomic:

Phone = "123,456,789"


---

## First Normal Form Rules

A table is in 1NF when:

- Every attribute contains single value
- No repeating groups
- Each row is unique


Example:


Not 1NF:

|ID|Courses|
|-|-|
|1|DBMS,OS|


1NF:

|ID|Course|
|-|-|
|1|DBMS|
|1|OS|


---

# 5.9 Database Design Process


The database design process includes:


## 1. Requirement Analysis

Collect requirements from users.


Questions:

- What data is needed?
- Who uses the system?


---

## 2. Conceptual Design

Create ER model.

Includes:

- Entities
- Attributes
- Relationships


---

## 3. Logical Design

Convert ER model into relational schema.


Includes:

- Tables
- Keys
- Constraints


---

## 4. Schema Refinement

Apply normalization.

Remove:

- Redundancy
- Dependencies


---

## 5. Physical Design

Decide:

- Storage structure
- Indexes
- File organization


---

## 6. Implementation

Create actual database using DBMS.


---

# 5.10 Modelling Temporal Data


Temporal data represents information that changes over time.


Examples:

- Employee salary history
- Student enrollment history
- Product prices


---

# Types of Temporal Data


## 1. Valid Time

Time when data is true in real world.


Example:

Employee salary from Jan 2025.


---

## 2. Transaction Time

Time when data is stored in database.


Example:

Salary record entered on Feb 2025.


---

## 3. Bitemporal Data

Uses both:

- Valid time
- Transaction time


---

# Temporal Database Example


Employee Salary:


|Employee|Salary|Start_Date|End_Date|
|-|-|-|-|
|John|50000|2024|2025|
|John|60000|2025|Present|


This stores salary changes over time.


---

# Unit V Summary

Relational database design focuses on creating efficient database structures. Functional dependencies help identify relationships between attributes. Normalization removes redundancy and anomalies using normal forms such as 1NF, 2NF, 3NF, BCNF, 4NF, and 5NF. Advanced concepts like multivalued dependencies and temporal databases improve the ability to design modern database systems.